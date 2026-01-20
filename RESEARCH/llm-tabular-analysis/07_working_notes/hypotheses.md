# Research Hypotheses

## H1: LLM Table Understanding
**Hypothesis**: Structured prompting with explicit table schema (column names, sample rows, data types) yields better context detection than sending raw CSV text.
**Prior Probability**: High (70-90%)
**Test**: Compare prompting strategies in literature and GitHub implementations

## H2: Polars vs Pandas
**Hypothesis**: Polars offers significant performance advantages for analysis workloads, but Pandas has better ecosystem integration with ML libraries.
**Prior Probability**: Medium (40-70%)
**Test**: Review benchmarks and compatibility documentation

## H3: Transpose Detection
**Hypothesis**: LLMs can reliably detect when data should be transposed by analyzing header patterns and data type consistency across rows vs columns.
**Prior Probability**: Medium (40-70%)
**Test**: Look for implementations and research on structural analysis

## H4: Feature Importance Approach
**Hypothesis**: Random Forest feature importance is more interpretable for non-technical users than SHAP/LIME explanations when combined with LLM narration.
**Prior Probability**: Medium (40-70%)
**Test**: Compare approaches in automated analysis tools

## H5: Chart Library Selection
**Hypothesis**: Plotly is optimal for interactive charts but matplotlib/seaborn are better for static report generation due to simpler integration.
**Prior Probability**: High (70-90%)
**Test**: Review use cases and integration patterns in data analysis tools
