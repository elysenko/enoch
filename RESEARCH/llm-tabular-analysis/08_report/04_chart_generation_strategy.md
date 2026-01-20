# Chart Generation Strategy

## Library Comparison

| Library | Best For | Interactivity | Learning Curve | Output Formats |
|---------|----------|---------------|----------------|----------------|
| **Matplotlib** | Publication-quality static | None | Steep | PNG, PDF, SVG |
| **Seaborn** | Statistical plots, quick styling | None | Easy | PNG, PDF, SVG |
| **Plotly** | Interactive dashboards | Full | Easy | HTML, PNG, JSON |
| **Plotly Express** | Quick interactive plots | Full | Very Easy | HTML, PNG |

## Recommendation for CLI Tool

### Primary: Seaborn + Matplotlib
- Best for static report generation
- Beautiful defaults for statistical plots
- Widely supported, no browser dependencies
- PDF/PNG export for reports

### Optional: Plotly Express
- Add `--interactive` flag for HTML output
- User can open in browser for exploration
- Better for large datasets (zoom/pan)

## Automated Chart Type Selection

### Decision Matrix

```python
def select_chart_type(x_col, y_col, df):
    """Select appropriate chart type based on data characteristics."""

    x_type = classify_column(df[x_col])
    y_type = classify_column(df[y_col])

    # Decision tree
    if x_type == 'numeric' and y_type == 'numeric':
        if len(df) > 1000:
            return 'scatter_with_density'  # hexbin or 2D histogram
        return 'scatter'

    elif x_type == 'categorical' and y_type == 'numeric':
        n_categories = df[x_col].nunique()
        if n_categories <= 5:
            return 'boxplot'  # Show distribution
        elif n_categories <= 20:
            return 'bar'  # Mean + error bars
        else:
            return 'violin'  # Compact for many categories

    elif x_type == 'datetime' and y_type == 'numeric':
        return 'line'

    elif x_type == 'numeric' and y_type is None:
        return 'histogram'

    elif x_type == 'categorical' and y_type is None:
        return 'countplot'

    return 'scatter'  # Default fallback

def classify_column(series):
    """Classify column as numeric, categorical, or datetime."""
    if pd.api.types.is_numeric_dtype(series):
        if series.nunique() < 10:
            return 'categorical'  # Treat as categorical if few unique
        return 'numeric'
    elif pd.api.types.is_datetime64_any_dtype(series):
        return 'datetime'
    else:
        return 'categorical'
```

## Min/Max Visualization Implementation

```python
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

def visualize_min_max(df, numeric_columns: list, output_path: str = None):
    """
    Create visualization highlighting min/max values.

    Generates:
    1. Boxplots showing distribution with outliers marked
    2. Scatter plots with min/max annotations
    """

    fig, axes = plt.subplots(
        len(numeric_columns), 1,
        figsize=(10, 3 * len(numeric_columns))
    )

    if len(numeric_columns) == 1:
        axes = [axes]

    for ax, col in zip(axes, numeric_columns):
        data = df[col].dropna()

        # Boxplot with outliers
        sns.boxplot(x=data, ax=ax, color='steelblue')

        # Calculate IQR bounds
        Q1, Q3 = data.quantile([0.25, 0.75])
        IQR = Q3 - Q1
        lower_bound = Q1 - 1.5 * IQR
        upper_bound = Q3 + 1.5 * IQR

        # Mark min/max
        min_val, max_val = data.min(), data.max()
        ax.axvline(min_val, color='red', linestyle='--', alpha=0.7, label=f'Min: {min_val:.2f}')
        ax.axvline(max_val, color='green', linestyle='--', alpha=0.7, label=f'Max: {max_val:.2f}')

        # Annotate outliers count
        outliers = data[(data < lower_bound) | (data > upper_bound)]
        ax.set_title(f'{col} (n={len(data)}, outliers={len(outliers)})')
        ax.legend(loc='upper right')

    plt.tight_layout()

    if output_path:
        plt.savefig(output_path, dpi=150, bbox_inches='tight')
    return fig

def scatter_with_minmax(df, x_col: str, y_col: str, output_path: str = None):
    """Scatter plot with min/max points highlighted."""

    fig, ax = plt.subplots(figsize=(10, 6))

    # Main scatter
    sns.scatterplot(data=df, x=x_col, y=y_col, alpha=0.6, ax=ax)

    # Highlight extremes
    y_min_idx = df[y_col].idxmin()
    y_max_idx = df[y_col].idxmax()

    ax.scatter(df.loc[y_min_idx, x_col], df.loc[y_min_idx, y_col],
               color='red', s=200, marker='v', label=f'Min {y_col}', zorder=5)
    ax.scatter(df.loc[y_max_idx, x_col], df.loc[y_max_idx, y_col],
               color='green', s=200, marker='^', label=f'Max {y_col}', zorder=5)

    ax.legend()
    ax.set_title(f'{y_col} vs {x_col} with Min/Max Highlighted')

    if output_path:
        plt.savefig(output_path, dpi=150, bbox_inches='tight')
    return fig
```

## Feature Importance Visualization

```python
def plot_feature_importance(importance_df, top_n: int = 10, output_path: str = None):
    """
    Create horizontal bar chart of feature importance.

    importance_df should have columns: feature, importance_perm, importance_std
    """

    # Select top N features
    top_features = importance_df.nlargest(top_n, 'importance_perm')

    fig, ax = plt.subplots(figsize=(10, 6))

    # Horizontal bar with error bars
    y_pos = np.arange(len(top_features))
    ax.barh(y_pos, top_features['importance_perm'],
            xerr=top_features['importance_std'],
            color='steelblue', alpha=0.8)

    ax.set_yticks(y_pos)
    ax.set_yticklabels(top_features['feature'])
    ax.invert_yaxis()  # Highest at top
    ax.set_xlabel('Permutation Importance')
    ax.set_title(f'Top {top_n} Features by Importance')

    # Add value labels
    for i, (imp, std) in enumerate(zip(top_features['importance_perm'],
                                        top_features['importance_std'])):
        ax.text(imp + std + 0.01, i, f'{imp:.3f}', va='center', fontsize=9)

    plt.tight_layout()

    if output_path:
        plt.savefig(output_path, dpi=150, bbox_inches='tight')
    return fig
```

## Interactive Alternative (Plotly)

```python
import plotly.express as px

def interactive_scatter_minmax(df, x_col: str, y_col: str):
    """Interactive scatter plot with hover details."""

    fig = px.scatter(
        df, x=x_col, y=y_col,
        hover_data=df.columns.tolist(),
        title=f'{y_col} vs {x_col}'
    )

    # Add min/max annotations
    y_min_idx = df[y_col].idxmin()
    y_max_idx = df[y_col].idxmax()

    fig.add_annotation(
        x=df.loc[y_min_idx, x_col],
        y=df.loc[y_min_idx, y_col],
        text="MIN",
        showarrow=True,
        arrowhead=2,
        arrowcolor="red"
    )

    fig.add_annotation(
        x=df.loc[y_max_idx, x_col],
        y=df.loc[y_max_idx, y_col],
        text="MAX",
        showarrow=True,
        arrowhead=2,
        arrowcolor="green"
    )

    return fig

def interactive_importance(importance_df, top_n: int = 10):
    """Interactive feature importance bar chart."""

    top_features = importance_df.nlargest(top_n, 'importance_perm')

    fig = px.bar(
        top_features,
        x='importance_perm',
        y='feature',
        error_x='importance_std',
        orientation='h',
        title=f'Top {top_n} Features by Importance',
        labels={'importance_perm': 'Permutation Importance'}
    )

    fig.update_layout(yaxis={'categoryorder': 'total ascending'})

    return fig
```

## AutoViz for Quick Exploration

```python
from autoviz import AutoViz_Class

def quick_eda(filepath: str, target: str = None, chart_format: str = 'png'):
    """
    Use AutoViz for automated EDA.

    chart_format options: 'png', 'svg', 'bokeh', 'html'
    """

    AV = AutoViz_Class()

    dft = AV.AutoViz(
        filename=filepath,
        depVar=target,
        dfte=None,  # Use filename
        header=0,
        verbose=1,
        lowess=False,
        chart_format=chart_format,
        max_rows_analyzed=150000,
        max_cols_analyzed=30
    )

    return dft
```

## Sources
- [Fabi.ai - Plotly vs Matplotlib](https://www.fabi.ai/blog/plotly-vs-matplotlib-a-quick-comparison-with-visual-guides)
- [AutoViz GitHub](https://github.com/AutoViML/AutoViz)
- [Seaborn vs Plotly](https://medium.com/@amit25173/seaborn-vs-plotly-ed96457e59e9)
