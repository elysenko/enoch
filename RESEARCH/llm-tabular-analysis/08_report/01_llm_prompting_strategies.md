# LLM Prompting Strategies for Table Understanding

## Serialization Format Selection

### Benchmark Results (Microsoft Research)
| Format | Relative Performance |
|--------|---------------------|
| HTML | **Best** (baseline) |
| Markdown | -2-3% |
| JSON | -3-5% (structure-dependent) |
| CSV/TSV | **-6.76%** |

**Recommendation**: Use Markdown as default (good balance of performance and token efficiency). Reserve HTML for complex nested tables.

## Optimal Prompt Structure

### Template Pattern
```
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
{specific_task_instruction}

## Output Format
{structured_output_schema}
```

### Key Elements

1. **Structural Metadata First**: Include row/column counts, column names, data types before data
2. **Sample Data**: Include first 5-10 rows in Markdown table format
3. **Descriptive Statistics**: Provide mean, std, min, max for numeric columns
4. **Explicit Output Schema**: Use Pydantic models with Guardrails AI for validation

## Column Relevance Detection Prompt

```python
COLUMN_ANALYSIS_PROMPT = '''
Analyze the following dataset schema and sample data.

## Schema
Columns: {columns}
Types: {dtypes}

## Sample (5 rows)
{sample_markdown}

## Task
Identify:
1. The most likely TARGET variable (dependent variable for prediction)
2. KEY FEATURES (independent variables most relevant for analysis)
3. ID/INDEX columns (should be excluded from analysis)
4. CATEGORICAL vs NUMERIC classification

## Output (JSON)
{
  "target_column": "column_name or null",
  "target_confidence": 0.0-1.0,
  "key_features": ["col1", "col2"],
  "id_columns": ["col1"],
  "column_types": {"col1": "categorical", "col2": "numeric"}
}
'''
```

## Transpose Detection Approach

### Hybrid Strategy (Recommended)

LLMs perform poorly (~50%) when asked directly "should this table be transposed?" but excel at header detection (94-97%).

**Implementation**:
```python
def detect_orientation(df, llm):
    # Step 1: LLM header analysis
    prompt = f"""
    Examine this data:

    First row: {df.iloc[0].tolist()}
    First column: {df.iloc[:, 0].tolist()[:10]}

    Which appears to contain column headers?
    A) First row contains headers (data is row-oriented)
    B) First column contains headers (data is column-oriented/transposed)

    Answer A or B with brief reasoning.
    """
    llm_response = llm.query(prompt)

    # Step 2: Heuristic validation
    first_row_types = df.iloc[0].apply(type).nunique()
    first_col_types = df.iloc[:, 0].apply(type).nunique()

    # Headers typically have consistent types (all strings)
    row_is_header = first_row_types == 1 and isinstance(df.iloc[0, 0], str)
    col_is_header = first_col_types == 1 and isinstance(df.iloc[0, 0], str)

    # Step 3: Combine signals
    return combine_signals(llm_response, row_is_header, col_is_header)
```

## Handling Large Tables

### Context Length Management

```python
def prepare_table_for_llm(df, max_tokens=4000):
    """Prepare table representation within token budget."""

    # Always include schema
    schema = {
        "n_rows": len(df),
        "n_cols": len(df.columns),
        "columns": list(df.columns),
        "dtypes": df.dtypes.astype(str).to_dict()
    }

    # Adaptive sampling
    if len(df) > 100:
        # Sample: head + random + tail
        sample = pd.concat([
            df.head(5),
            df.sample(min(10, len(df))),
            df.tail(5)
        ]).drop_duplicates()
    else:
        sample = df.head(20)

    # Include statistics for numeric columns
    numeric_cols = df.select_dtypes(include='number').columns
    stats = df[numeric_cols].describe().to_markdown()

    return format_prompt(schema, sample, stats)
```

## Self-Augmented Prompting

Microsoft Research recommends "self-augmented prompting" where the LLM generates intermediate structural insights:

```python
SELF_AUGMENTED_TEMPLATE = '''
Step 1: Examine this table and identify its structural characteristics.
{table_data}

Step 2: Based on the structure, what are the key patterns you observe?

Step 3: Now answer: {actual_question}
'''
```

This technique improved accuracy by 3-5% in benchmarks by forcing the model to reason about structure first.

## Sources
- [Microsoft Research - LLM Structured Data](https://www.microsoft.com/en-us/research/blog/improving-llm-understanding-of-structured-data-and-exploring-advanced-prompting-methods/)
- [arxiv - LLMs on Tabular Data Survey](https://arxiv.org/html/2402.17944v2)
- [Intel Tech - Table Prompting](https://medium.com/intel-tech/tabular-data-rag-llms-improve-results-through-data-table-prompting-bcb42678914b)
