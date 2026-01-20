# DataFrame Library Comparison: Pandas vs Polars

## Performance Benchmarks

### Speed Comparison (2024 Benchmarks)
| Operation | Polars Advantage |
|-----------|------------------|
| CSV Loading | **5-11x faster** |
| Filtering | **4.6x faster** |
| Sorting | **3.09x faster** |
| Group-by | **2.6-3x faster** |

### Memory Usage
| Library | RAM vs Data Size |
|---------|------------------|
| Polars | 2-4x data size |
| Pandas | 5-10x data size |

**Example**: 1GB CSV file
- Polars: ~179MB RAM
- Pandas: ~1.4GB RAM

### Energy Efficiency
Polars consumes approximately **8x less energy** than Pandas for large dataframe operations (Polars benchmark).

## Key Architectural Differences

| Feature | Polars | Pandas |
|---------|--------|--------|
| Backend | Rust + Apache Arrow | NumPy |
| Execution | Lazy (optimized) + Eager | Eager only |
| Parallelism | Multi-threaded (all cores) | Single-threaded |
| Streaming | Native support | Not available |
| Memory model | Columnar Arrow | Row-based NumPy |

## scikit-learn Integration

### Polars Output Support (sklearn 1.4+)

```python
import polars as pl
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer

# Create Polars DataFrame
df = pl.DataFrame({
    "height": [120, 140, 150, 110, 100],
    "weight": [30, 45, 50, 25, 20],
    "pet": ["dog", "cat", "dog", "cat", "cat"]
})

# Configure transformer to output Polars
preprocessor = ColumnTransformer([
    ("numerical", StandardScaler(), ["height", "weight"]),
    ("categorical", OneHotEncoder(sparse_output=False), ["pet"]),
], verbose_feature_names_out=False)

preprocessor.set_output(transform="polars")
df_transformed = preprocessor.fit_transform(df)
# Returns Polars DataFrame!
```

### Categorical Support
```python
from sklearn.ensemble import HistGradientBoostingClassifier

# Polars categorical dtype recognized automatically
clf = HistGradientBoostingClassifier(categorical_features="from_dtype")
clf.fit(X_polars, y)
```

## Recommendation: Hybrid Approach

```python
import polars as pl
import pandas as pd

class DataLoader:
    """Use Polars for loading, Pandas for compatibility."""

    def load_csv(self, path: str, **kwargs) -> pl.DataFrame:
        """Load CSV with Polars (5-11x faster)."""
        return pl.read_csv(path, **kwargs)

    def load_excel(self, path: str) -> pl.DataFrame:
        """Load Excel via Pandas, convert to Polars."""
        # openpyxl integration is better with pandas
        pdf = pd.read_excel(path, engine='openpyxl')
        return pl.from_pandas(pdf)

    def to_pandas(self, df: pl.DataFrame) -> pd.DataFrame:
        """Convert when needed for legacy APIs."""
        return df.to_pandas()

    def prepare_for_sklearn(self, df: pl.DataFrame):
        """Modern sklearn accepts Polars directly."""
        return df  # No conversion needed for transformers!
```

## When to Use Each

### Use Polars When:
- Loading large CSV files (>100MB)
- Performing heavy transformations (filter, group, join)
- Memory is constrained
- Processing datasets that don't fit in RAM (streaming)
- Using sklearn 1.4+ transformers

### Use Pandas When:
- Working with Excel files (openpyxl integration)
- Using visualization libraries (matplotlib, seaborn)
- Libraries require Pandas explicitly
- Small datasets (<10MB) where performance doesn't matter
- Accessing pandas-specific functionality (e.g., `.plot()`)

## Code Pattern for CLI Tool

```python
import polars as pl

def analyze_file(filepath: str) -> pl.DataFrame:
    """Load and preprocess data file."""

    # Detect file type
    if filepath.endswith('.csv'):
        df = pl.read_csv(filepath, infer_schema_length=10000)
    elif filepath.endswith(('.xlsx', '.xls')):
        import pandas as pd
        df = pl.from_pandas(pd.read_excel(filepath))
    else:
        raise ValueError(f"Unsupported file type: {filepath}")

    # Quick stats (Polars is fast for this)
    print(f"Loaded {len(df):,} rows, {len(df.columns)} columns")
    print(df.describe())

    return df
```

## Sources
- [Real Python - Polars vs Pandas](https://realpython.com/polars-vs-pandas/)
- [JetBrains - Polars vs Pandas](https://blog.jetbrains.com/pycharm/2024/07/polars-vs-pandas/)
- [Polars Ecosystem Docs](https://docs.pola.rs/user-guide/ecosystem/)
- [scikit-learn v1.4 Release Notes](https://scikit-learn.org/stable/whats_new/v1.4.html)
