# File Parsing: Edge Cases and Solutions

## CSV Encoding Detection

### The Problem
CSV files may use various encodings (UTF-8, ISO-8859-1, CP1252, etc.) without explicit declaration. Incorrect detection causes garbled text or parse failures.

### Solution: Fallback Chain with chardet

```python
import chardet
from pathlib import Path

def detect_encoding(filepath: str, sample_size: int = 10000) -> dict:
    """
    Detect file encoding using chardet.

    Returns dict with:
    - encoding: detected encoding name
    - confidence: 0.0-1.0 confidence score
    - fallback: whether fallback was used
    """

    with open(filepath, 'rb') as f:
        raw_data = f.read(sample_size)

    result = chardet.detect(raw_data)

    return {
        'encoding': result['encoding'],
        'confidence': result['confidence'],
        'fallback': False
    }

def read_csv_robust(filepath: str) -> 'polars.DataFrame':
    """
    Read CSV with robust encoding detection and fallback chain.
    """
    import polars as pl

    # Try common encodings first (faster than chardet)
    common_encodings = ['utf-8', 'utf-8-sig', 'iso-8859-1', 'cp1252']

    for encoding in common_encodings:
        try:
            return pl.read_csv(filepath, encoding=encoding)
        except Exception:
            continue

    # Fall back to chardet detection
    detected = detect_encoding(filepath)

    if detected['confidence'] > 0.7:
        try:
            return pl.read_csv(filepath, encoding=detected['encoding'])
        except Exception:
            pass

    # Last resort: read with errors='replace'
    import pandas as pd
    with open(filepath, 'r', encoding='utf-8', errors='replace') as f:
        pdf = pd.read_csv(f)
    return pl.from_pandas(pdf)
```

### Handling BOM (Byte Order Mark)

```python
def handle_bom(filepath: str) -> str:
    """Detect and handle UTF-8 BOM."""

    with open(filepath, 'rb') as f:
        first_bytes = f.read(3)

    if first_bytes == b'\xef\xbb\xbf':
        return 'utf-8-sig'  # UTF-8 with BOM
    return 'utf-8'
```

## Delimiter Detection

```python
import csv
from collections import Counter

def detect_delimiter(filepath: str, sample_lines: int = 20) -> str:
    """
    Auto-detect CSV delimiter.

    Checks: comma, semicolon, tab, pipe
    """

    delimiters = [',', ';', '\t', '|']

    with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
        sample = ''.join([f.readline() for _ in range(sample_lines)])

    # Use csv.Sniffer
    try:
        dialect = csv.Sniffer().sniff(sample, delimiters=delimiters)
        return dialect.delimiter
    except csv.Error:
        pass

    # Fallback: count occurrences
    counts = {d: sample.count(d) for d in delimiters}
    return max(counts, key=counts.get)
```

## Excel Parsing

### Library Selection

| Format | Library | Notes |
|--------|---------|-------|
| .xlsx (modern) | openpyxl | Full read/write, slower |
| .xls (legacy) | xlrd | Read-only, deprecated for xlsx |
| Large .xlsx | openpyxl read_only | Memory efficient |

### Implementation

```python
import polars as pl
import pandas as pd

def read_excel_robust(filepath: str, sheet_name: str = None) -> pl.DataFrame:
    """
    Read Excel file with appropriate engine.

    Handles both .xlsx and .xls formats.
    """

    suffix = Path(filepath).suffix.lower()

    if suffix == '.xlsx':
        # Modern format
        pdf = pd.read_excel(
            filepath,
            sheet_name=sheet_name or 0,
            engine='openpyxl'
        )
    elif suffix == '.xls':
        # Legacy format
        pdf = pd.read_excel(
            filepath,
            sheet_name=sheet_name or 0,
            engine='xlrd'
        )
    else:
        raise ValueError(f"Unsupported Excel format: {suffix}")

    return pl.from_pandas(pdf)

def read_excel_large(filepath: str, sheet_name: str = None) -> pl.DataFrame:
    """
    Read large Excel file in read-only mode (memory efficient).
    """
    from openpyxl import load_workbook

    wb = load_workbook(filepath, read_only=True, data_only=True)
    ws = wb[sheet_name] if sheet_name else wb.active

    # Stream rows
    data = []
    headers = None

    for i, row in enumerate(ws.iter_rows(values_only=True)):
        if i == 0:
            headers = list(row)
        else:
            data.append(row)

    wb.close()

    return pl.DataFrame(data, schema=headers)
```

## Common Edge Cases

### 1. Mixed Data Types in Columns

```python
def infer_types_safely(df: pl.DataFrame) -> pl.DataFrame:
    """
    Safely infer column types, handling mixed types.
    """

    for col in df.columns:
        # Try numeric conversion
        try:
            df = df.with_columns(pl.col(col).cast(pl.Float64))
        except Exception:
            # Keep as string if mixed types
            df = df.with_columns(pl.col(col).cast(pl.Utf8))

    return df
```

### 2. Headers in Wrong Row

```python
def detect_header_row(filepath: str, max_rows: int = 10) -> int:
    """
    Detect which row contains headers.

    Returns row index (0-based).
    """
    import polars as pl

    # Read first N rows without header
    df = pl.read_csv(filepath, has_header=False, n_rows=max_rows)

    # Check each row for header characteristics
    for i in range(min(max_rows, len(df))):
        row = df.row(i)

        # Headers are typically: all strings, no nulls, unique values
        if all(isinstance(v, str) for v in row if v is not None):
            if len(set(row)) == len(row):  # All unique
                return i

    return 0  # Default to first row
```

### 3. Malformed Rows (Inconsistent Column Count)

```python
def read_csv_lenient(filepath: str) -> pl.DataFrame:
    """
    Read CSV tolerating malformed rows.
    """
    import polars as pl

    try:
        # Try strict parsing first
        return pl.read_csv(filepath)
    except Exception:
        pass

    # Fall back to pandas with error handling
    import pandas as pd
    pdf = pd.read_csv(
        filepath,
        on_bad_lines='warn',  # or 'skip'
        engine='python'  # More flexible parser
    )

    return pl.from_pandas(pdf)
```

### 4. Date/Time Parsing

```python
def parse_dates_flexible(df: pl.DataFrame, date_cols: list) -> pl.DataFrame:
    """
    Parse date columns with multiple format detection.
    """
    import polars as pl

    date_formats = [
        "%Y-%m-%d",
        "%d/%m/%Y",
        "%m/%d/%Y",
        "%Y/%m/%d",
        "%d-%m-%Y",
        "%Y-%m-%d %H:%M:%S",
    ]

    for col in date_cols:
        for fmt in date_formats:
            try:
                df = df.with_columns(
                    pl.col(col).str.strptime(pl.Datetime, fmt)
                )
                break
            except Exception:
                continue

    return df
```

## Complete Robust Loader

```python
class RobustDataLoader:
    """
    Production-ready data loader with comprehensive error handling.
    """

    def load(self, filepath: str) -> pl.DataFrame:
        """Load file with automatic format detection and error handling."""

        path = Path(filepath)

        if path.suffix.lower() == '.csv':
            return self._load_csv(filepath)
        elif path.suffix.lower() in ['.xlsx', '.xls']:
            return self._load_excel(filepath)
        else:
            raise ValueError(f"Unsupported file format: {path.suffix}")

    def _load_csv(self, filepath: str) -> pl.DataFrame:
        """Load CSV with encoding and delimiter detection."""

        # Detect encoding
        encoding = handle_bom(filepath)
        if encoding == 'utf-8':
            detected = detect_encoding(filepath)
            if detected['confidence'] > 0.7:
                encoding = detected['encoding']

        # Detect delimiter
        delimiter = detect_delimiter(filepath)

        # Detect header row
        header_row = detect_header_row(filepath)

        # Read with detected parameters
        return pl.read_csv(
            filepath,
            encoding=encoding,
            separator=delimiter,
            skip_rows=header_row,
            infer_schema_length=10000
        )

    def _load_excel(self, filepath: str) -> pl.DataFrame:
        """Load Excel with appropriate engine."""
        return read_excel_robust(filepath)
```

## Sources
- [GeeksforGeeks - Encoding Detection](https://www.geeksforgeeks.org/python/detect-encoding-of-csv-file-in-python/)
- [chardet Documentation](https://github.com/chardet/chardet)
- [openpyxl Performance](https://openpyxl.readthedocs.io/en/stable/performance.html)
- [xlrd GitHub](https://github.com/python-excel/xlrd)
