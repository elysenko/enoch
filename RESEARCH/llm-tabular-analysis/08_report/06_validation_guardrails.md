# Validation and Guardrails for LLM Outputs

## Why Guardrails Matter

LLM outputs for data analysis can fail in several ways:
1. **Hallucinated statistics**: Making up numbers not in the data
2. **Schema violations**: Returning wrong JSON structure
3. **Incorrect conclusions**: Drawing wrong inferences from patterns
4. **Prompt injection**: Malicious content in data affecting analysis

## Guardrails AI Integration

### Installation

```bash
pip install guardrails-ai
guardrails configure
guardrails hub install hub://guardrails/valid_json
guardrails hub install hub://guardrails/valid_range
```

### Basic Structured Output with Pydantic

```python
from pydantic import BaseModel, Field, validator
from typing import List, Optional
from guardrails import Guard

class ColumnAnalysis(BaseModel):
    """Schema for LLM column analysis output."""

    column_name: str = Field(description="Name of the analyzed column")
    data_type: str = Field(description="Inferred data type: numeric, categorical, datetime, text")
    is_target: bool = Field(description="Whether this column is likely a target variable")
    importance_score: float = Field(ge=0.0, le=1.0, description="Estimated importance 0-1")
    missing_pct: float = Field(ge=0.0, le=100.0, description="Percentage of missing values")
    recommendation: str = Field(description="How to use this column in analysis")

    @validator('data_type')
    def validate_data_type(cls, v):
        allowed = {'numeric', 'categorical', 'datetime', 'text', 'id'}
        if v not in allowed:
            raise ValueError(f"data_type must be one of {allowed}")
        return v

class TableAnalysis(BaseModel):
    """Complete table analysis schema."""

    summary: str = Field(description="1-2 sentence summary of the dataset")
    row_count: int = Field(ge=0)
    column_count: int = Field(ge=0)
    target_column: Optional[str] = Field(description="Identified target variable")
    columns: List[ColumnAnalysis]
    recommended_analysis: str = Field(description="Suggested analysis approach")

# Create guard
guard = Guard.for_pydantic(output_class=TableAnalysis)
```

### Validated LLM Call

```python
def analyze_table_with_guardrails(df, llm_client):
    """
    Analyze table with structured, validated output.
    """

    prompt = f"""
    Analyze this dataset and provide structured analysis.

    Schema: {list(df.columns)}
    Types: {df.dtypes.to_dict()}
    Sample: {df.head(5).to_markdown()}
    Shape: {df.shape}

    Respond with valid JSON matching the TableAnalysis schema.
    """

    raw_output, validated_output, *_ = guard(
        llm_api=llm_client.completions.create,
        prompt=prompt,
        model="gpt-4"
    )

    if validated_output is None:
        raise ValueError("LLM output failed validation")

    return validated_output
```

## Custom Validators

### Numeric Range Validator

```python
from guardrails.validators import Validator, register_validator

@register_validator(name="valid_stat_range", data_type="number")
class ValidStatRange(Validator):
    """Validate that statistics fall within plausible ranges."""

    def __init__(self, min_val: float, max_val: float, on_fail: str = "fix"):
        super().__init__(on_fail=on_fail)
        self.min_val = min_val
        self.max_val = max_val

    def validate(self, value, metadata):
        if value < self.min_val or value > self.max_val:
            return self.fix(
                f"Value {value} outside range [{self.min_val}, {self.max_val}]"
            )
        return value
```

### Data Consistency Validator

```python
def validate_analysis_consistency(llm_output: dict, actual_df) -> dict:
    """
    Cross-check LLM analysis against actual data.

    Returns dict of validation results.
    """

    issues = []

    # Check row count matches
    if llm_output.get('row_count') != len(actual_df):
        issues.append({
            'field': 'row_count',
            'expected': len(actual_df),
            'got': llm_output.get('row_count'),
            'severity': 'high'
        })

    # Check column names exist
    for col_analysis in llm_output.get('columns', []):
        if col_analysis['column_name'] not in actual_df.columns:
            issues.append({
                'field': 'column_name',
                'value': col_analysis['column_name'],
                'error': 'Column does not exist in dataframe',
                'severity': 'high'
            })

    # Check target column exists
    target = llm_output.get('target_column')
    if target and target not in actual_df.columns:
        issues.append({
            'field': 'target_column',
            'value': target,
            'error': 'Target column does not exist',
            'severity': 'high'
        })

    return {
        'valid': len([i for i in issues if i['severity'] == 'high']) == 0,
        'issues': issues
    }
```

## Hallucination Prevention

### Provenance Checking

```python
def verify_claim_against_data(claim: str, df, llm_client) -> dict:
    """
    Verify an LLM-generated claim against actual data.
    """

    verification_prompt = f"""
    Verify this claim against the provided data:

    CLAIM: {claim}

    DATA STATISTICS:
    {df.describe().to_markdown()}

    SAMPLE:
    {df.head(10).to_markdown()}

    Is this claim:
    A) SUPPORTED - The data directly supports this claim
    B) UNSUPPORTED - The data does not support this claim
    C) UNCERTAIN - Cannot determine from available data

    Respond with just the letter and a brief explanation.
    """

    response = llm_client.query(verification_prompt)

    return {
        'claim': claim,
        'verdict': response[0] if response else 'C',
        'explanation': response
    }
```

### Statistical Grounding

```python
def ground_llm_statistics(llm_stats: dict, actual_df) -> dict:
    """
    Replace LLM-generated statistics with computed values.

    Keeps LLM interpretations but uses actual numbers.
    """

    grounded = llm_stats.copy()

    # Override any numeric statistics with actual values
    numeric_cols = actual_df.select_dtypes(include='number').columns

    for col in numeric_cols:
        if col in grounded:
            actual_stats = {
                'mean': actual_df[col].mean(),
                'std': actual_df[col].std(),
                'min': actual_df[col].min(),
                'max': actual_df[col].max(),
                'median': actual_df[col].median()
            }
            grounded[col] = {**grounded.get(col, {}), **actual_stats}

    grounded['_grounded'] = True
    grounded['_grounded_fields'] = list(numeric_cols)

    return grounded
```

## Multi-LLM Validation

```python
async def validate_with_multiple_llms(prompt: str, providers: list) -> dict:
    """
    Get responses from multiple LLMs and check consistency.

    Flags disagreements for human review.
    """
    import asyncio

    responses = {}

    for provider in providers:
        try:
            response = await provider.aquery(prompt)
            responses[provider.name] = response
        except Exception as e:
            responses[provider.name] = f"ERROR: {e}"

    # Check for consensus
    valid_responses = [r for r in responses.values() if not r.startswith('ERROR')]

    if len(set(valid_responses)) == 1:
        consensus = 'unanimous'
    elif len(set(valid_responses)) == len(valid_responses):
        consensus = 'no_agreement'
    else:
        consensus = 'partial'

    return {
        'responses': responses,
        'consensus': consensus,
        'recommended': valid_responses[0] if valid_responses else None,
        'needs_review': consensus == 'no_agreement'
    }
```

## Complete Validation Pipeline

```python
class AnalysisValidator:
    """
    Complete validation pipeline for LLM-generated analysis.
    """

    def __init__(self, llm_client):
        self.llm = llm_client
        self.guard = Guard.for_pydantic(output_class=TableAnalysis)

    def validate(self, analysis: dict, df) -> dict:
        """
        Run all validation checks.
        """

        results = {
            'schema_valid': True,
            'data_consistent': True,
            'statistics_grounded': False,
            'issues': []
        }

        # 1. Schema validation (via Guardrails)
        try:
            TableAnalysis(**analysis)
        except Exception as e:
            results['schema_valid'] = False
            results['issues'].append({
                'type': 'schema',
                'error': str(e)
            })

        # 2. Data consistency check
        consistency = validate_analysis_consistency(analysis, df)
        results['data_consistent'] = consistency['valid']
        results['issues'].extend(consistency['issues'])

        # 3. Ground statistics
        grounded = ground_llm_statistics(analysis, df)
        results['grounded_analysis'] = grounded
        results['statistics_grounded'] = True

        # 4. Overall verdict
        results['passed'] = (
            results['schema_valid'] and
            results['data_consistent']
        )

        return results
```

## Sources
- [Guardrails AI - Generate Structured Data](https://www.guardrailsai.com/docs/how_to_guides/generate_structured_data)
- [Guardrails AI GitHub](https://github.com/guardrails-ai/guardrails)
- [Datadog - LLM Guardrails Best Practices](https://www.datadoghq.com/blog/llm-guardrails-best-practices/)
- [Guardrails AI - Provenance](https://guardrailsai.com/docs/examples/provenance)
