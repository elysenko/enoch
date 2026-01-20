# LLM-Powered Tabular Data Analysis Tool: Research Report

## Executive Summary

This report provides architecture guidance for building a Python CLI tool that uses LLMs for automated tabular data analysis. Key recommendations are based on 2024-2025 best practices from 20+ sources including Microsoft Research, arxiv surveys, and official library documentation.

---

## Recommended Library Stack

| Component | Primary | Alternative | Rationale |
|-----------|---------|-------------|-----------|
| **DataFrame** | Polars | Pandas (interop) | 5-10x faster, 2-4x memory efficient |
| **LLM Integration** | LangChain + Guardrails AI | Direct API calls | Pandas agent + structured output validation |
| **Statistics** | scikit-learn | statsmodels | Permutation importance, regression pipelines |
| **Charts** | Seaborn | Plotly Express | Best quality/simplicity balance for CLI |
| **CSV Parsing** | Polars + chardet | Pandas | Fast loading + encoding detection |
| **Excel Parsing** | openpyxl | xlrd (legacy .xls) | Full .xlsx support |

---

## 1. LLM Prompting Strategies

### Key Finding
**HTML/Markdown serialization outperforms CSV by ~7%** for LLM table understanding (Microsoft Research benchmark).

### Recommended Prompt Structure

```python
ANALYSIS_PROMPT = '''
You are a data analyst examining a tabular dataset.

## Table Schema
- Rows: {n_rows}
- Columns: {n_cols}
- Column names: {column_list}
- Data types: {dtype_dict}

## Sample Data (first 5 rows)
{markdown_table}

## Descriptive Statistics
{stats_summary}

## Task
{specific_task}

## Output Format (JSON)
{pydantic_schema}
'''
```

### Best Practices
1. **Schema first**: Include row/column counts, column names, and types before data
2. **Sample strategically**: Head + random sample + tail for large datasets
3. **Include statistics**: Provide descriptive stats for numeric columns
4. **Use Pydantic schemas**: Define output structure explicitly with Guardrails AI

### Sources
- [Microsoft Research - LLM Structured Data](https://www.microsoft.com/en-us/research/blog/improving-llm-understanding-of-structured-data-and-exploring-advanced-prompting-methods/)
- [arxiv - LLMs on Tabular Data Survey](https://arxiv.org/html/2402.17944v2)

---

## 2. Transpose Detection Approach

### Key Finding
LLMs perform poorly on direct transpose tasks (~50% accuracy) but excel at header detection (94-97%).

### Recommended Hybrid Approach

```python
def detect_orientation(df, llm):
    # Step 1: LLM identifies header location (94-97% accuracy)
    header_prompt = f"""
    First row: {df.iloc[0].tolist()}
    First column: {df.iloc[:, 0].tolist()[:10]}

    Which contains headers? Answer A (first row) or B (first column).
    """
    llm_response = llm.query(header_prompt)

    # Step 2: Heuristic validation
    first_row_all_strings = all(isinstance(v, str) for v in df.iloc[0])
    first_col_all_strings = all(isinstance(v, str) for v in df.iloc[:, 0])

    # Step 3: Combine signals
    needs_transpose = (
        'B' in llm_response and
        first_col_all_strings and
        not first_row_all_strings
    )

    return needs_transpose
```

### Sources
- [arxiv - LLMs on Tabular Data Survey](https://arxiv.org/html/2402.17944v2)

---

## 3. DataFrame Library: Polars vs Pandas

### Performance Summary

| Operation | Polars Advantage |
|-----------|------------------|
| CSV Loading | **5-11x faster** |
| Filtering | **4.6x faster** |
| Memory Usage | **2-4x** (vs Pandas 5-10x) |

### Integration Pattern

```python
import polars as pl
from sklearn.preprocessing import StandardScaler
from sklearn.compose import ColumnTransformer

# Load with Polars (fast)
df = pl.read_csv("data.csv")

# sklearn 1.4+ supports Polars output
preprocessor = ColumnTransformer([
    ("num", StandardScaler(), ["col1", "col2"]),
])
preprocessor.set_output(transform="polars")
df_transformed = preprocessor.fit_transform(df)  # Returns Polars!
```

### When to Convert to Pandas
- Visualization with matplotlib/seaborn
- Libraries that require Pandas explicitly
- Excel file loading (openpyxl integration)

### Sources
- [Real Python - Polars vs Pandas](https://realpython.com/polars-vs-pandas/)
- [scikit-learn v1.4 Release Notes](https://scikit-learn.org/stable/whats_new/v1.4.html)

---

## 4. Statistical Analysis: Regression and Feature Importance

### Recommended Approach: Permutation Importance

**Why not tree-based MDI?** MDI is biased toward high-cardinality features. Permutation importance is model-agnostic and more reliable.

```python
from sklearn.ensemble import RandomForestRegressor
from sklearn.inspection import permutation_importance

# Train model
rf = RandomForestRegressor(n_estimators=100, random_state=42)
rf.fit(X_train, y_train)

# Compute permutation importance (more reliable than .feature_importances_)
perm_importance = permutation_importance(
    rf, X_test, y_test,
    n_repeats=30,
    random_state=42,
    n_jobs=-1
)

# Get ranked features
importance_df = pd.DataFrame({
    'feature': feature_names,
    'importance': perm_importance.importances_mean,
    'std': perm_importance.importances_std
}).sort_values('importance', ascending=False)
```

### Linear Regression Pipeline

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge

pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('regressor', Ridge(alpha=1.0))
])

pipeline.fit(X_train, y_train)
```

### Sources
- [scikit-learn - Permutation Importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
- [scikit-learn - Forest Feature Importances](https://scikit-learn.org/stable/auto_examples/ensemble/plot_forest_importances.html)

---

## 5. Chart Generation Strategy

### Library Selection

| Use Case | Recommended Library |
|----------|---------------------|
| Static reports (PDF/PNG) | **Seaborn** |
| Interactive exploration | **Plotly Express** |
| Automated EDA | **AutoViz** |

### Min/Max Visualization Pattern

```python
import seaborn as sns
import matplotlib.pyplot as plt

def plot_with_minmax(df, x_col, y_col, output_path=None):
    fig, ax = plt.subplots(figsize=(10, 6))

    # Main scatter
    sns.scatterplot(data=df, x=x_col, y=y_col, alpha=0.6, ax=ax)

    # Highlight min/max
    y_min_idx = df[y_col].idxmin()
    y_max_idx = df[y_col].idxmax()

    ax.scatter(df.loc[y_min_idx, x_col], df.loc[y_min_idx, y_col],
               color='red', s=200, marker='v', label='Min', zorder=5)
    ax.scatter(df.loc[y_max_idx, x_col], df.loc[y_max_idx, y_col],
               color='green', s=200, marker='^', label='Max', zorder=5)

    ax.legend()
    if output_path:
        plt.savefig(output_path, dpi=150, bbox_inches='tight')
    return fig
```

### Automatic Chart Type Selection

```python
def select_chart_type(x_dtype, y_dtype, n_categories=None):
    if x_dtype == 'numeric' and y_dtype == 'numeric':
        return 'scatter'
    elif x_dtype == 'categorical' and y_dtype == 'numeric':
        return 'boxplot' if n_categories <= 5 else 'bar'
    elif x_dtype == 'datetime' and y_dtype == 'numeric':
        return 'line'
    elif y_dtype is None:
        return 'histogram' if x_dtype == 'numeric' else 'countplot'
    return 'scatter'
```

### Sources
- [Fabi.ai - Plotly vs Matplotlib](https://www.fabi.ai/blog/plotly-vs-matplotlib-a-quick-comparison-with-visual-guides)
- [AutoViz GitHub](https://github.com/AutoViML/AutoViz)

---

## 6. File Parsing Edge Cases

### CSV Encoding Detection

```python
import chardet
import polars as pl

def read_csv_robust(filepath):
    # Try common encodings first (faster)
    for enc in ['utf-8', 'utf-8-sig', 'iso-8859-1', 'cp1252']:
        try:
            return pl.read_csv(filepath, encoding=enc)
        except:
            continue

    # Fall back to chardet
    with open(filepath, 'rb') as f:
        detected = chardet.detect(f.read(10000))

    return pl.read_csv(filepath, encoding=detected['encoding'])
```

### Excel Handling

```python
import polars as pl
import pandas as pd

def read_excel(filepath):
    # Use pandas for Excel (better openpyxl integration)
    pdf = pd.read_excel(filepath, engine='openpyxl')
    return pl.from_pandas(pdf)
```

### Sources
- [chardet Documentation](https://github.com/chardet/chardet)
- [openpyxl Documentation](https://openpyxl.readthedocs.io/)

---

## 7. Validation and Guardrails

### Pydantic Schema with Guardrails AI

```python
from pydantic import BaseModel, Field
from typing import List, Optional
from guardrails import Guard

class TableAnalysis(BaseModel):
    summary: str
    target_column: Optional[str]
    key_features: List[str]
    recommended_analysis: str

guard = Guard.for_pydantic(output_class=TableAnalysis)

# Validated LLM call
raw, validated, *_ = guard(
    llm_api=client.completions.create,
    prompt=analysis_prompt,
    model="gpt-4"
)
```

### Post-Generation Validation

```python
def validate_llm_output(analysis, actual_df):
    """Cross-check LLM claims against actual data."""
    issues = []

    # Verify mentioned columns exist
    for col in analysis.get('key_features', []):
        if col not in actual_df.columns:
            issues.append(f"Column '{col}' does not exist")

    # Verify target column
    target = analysis.get('target_column')
    if target and target not in actual_df.columns:
        issues.append(f"Target '{target}' does not exist")

    return {'valid': len(issues) == 0, 'issues': issues}
```

### Sources
- [Guardrails AI - Structured Data](https://www.guardrailsai.com/docs/how_to_guides/generate_structured_data)
- [Guardrails AI GitHub](https://github.com/guardrails-ai/guardrails)

---

## Architecture Recommendation

```
┌─────────────────────────────────────────────────────────────┐
│                      CLI Interface                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   File Parsing Layer                        │
│  • Polars (CSV) + chardet encoding detection                │
│  • Pandas + openpyxl (Excel)                                │
│  • Automatic delimiter/header detection                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   LLM Analysis Layer                        │
│  • LLMRunner (multi-provider)                               │
│  • Guardrails AI (structured output validation)             │
│  • Prompts: Schema → Sample → Stats → Task                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Statistical Analysis Layer                  │
│  • scikit-learn pipelines                                   │
│  • Permutation feature importance                           │
│  • Linear/Ridge regression                                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  Visualization Layer                        │
│  • Seaborn (default, static)                                │
│  • Plotly Express (--interactive flag)                      │
│  • AutoViz (--auto-eda flag)                                │
└─────────────────────────────────────────────────────────────┘
```

---

## Dependencies (requirements.txt)

```
# DataFrame
polars>=0.20.0
pandas>=2.0.0

# LLM Integration
langchain>=0.1.0
langchain-experimental>=0.0.50
guardrails-ai>=0.4.0

# Statistics
scikit-learn>=1.4.0
numpy>=1.24.0

# Visualization
matplotlib>=3.8.0
seaborn>=0.13.0
plotly>=5.18.0

# File Parsing
chardet>=5.0.0
openpyxl>=3.1.0
xlrd>=2.0.0  # For legacy .xls files

# Optional: AutoViz for automated EDA
autoviz>=0.1.0
```

---

## Key Takeaways

1. **Use Polars** for data loading and transformation (5-10x faster than Pandas)
2. **Use Markdown tables** in prompts (outperforms CSV by ~7%)
3. **Hybrid transpose detection**: LLM for semantics + heuristics for structure
4. **Permutation importance** over MDI for reliable feature ranking
5. **Guardrails AI** for validated, structured LLM outputs
6. **Seaborn** for static charts; Plotly for interactive exploration

---

## Full Research Documentation

Complete research artifacts available at:
`./RESEARCH/llm-tabular-analysis/`

- `00_research_contract.md` - Scope definition
- `01_research_plan.md` - Query strategy
- `03_source_catalog.csv` - All sources with quality grades
- `04_evidence_ledger.csv` - Claim verification
- `05_contradictions_log.md` - Resolved conflicts
- `08_report/` - Detailed topic reports
- `09_qa/` - Quality assurance documentation
