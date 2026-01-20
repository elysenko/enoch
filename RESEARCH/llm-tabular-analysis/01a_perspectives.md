# Research Perspectives

## Related Domains
1. **Data Engineering** - ETL pipelines, data quality, schema inference
2. **ML Engineering** - Model training, feature engineering, interpretability
3. **Prompt Engineering** - LLM optimization, structured outputs, few-shot learning
4. **Data Visualization** - Chart selection, accessibility, storytelling
5. **Developer Experience** - API design, CLI usability, error handling

## Perspectives

### 1. Data Engineer (Practical)
**Primary Concern**: Data quality, parsing reliability, edge case handling
**Key Questions**:
- How do you handle malformed CSVs with mixed delimiters?
- What's the best approach for detecting and handling encoding issues?
- How do you validate inferred data types?

### 2. ML Engineer (Technical)
**Primary Concern**: Model accuracy, feature selection, reproducibility
**Key Questions**:
- What preprocessing is needed before regression analysis?
- How do you handle categorical variables in feature importance?
- What metrics best evaluate automated feature selection?

### 3. Prompt Engineer (LLM Specialist)
**Primary Concern**: Prompt reliability, token efficiency, response quality
**Key Questions**:
- What table representation format works best for LLMs?
- How do you handle tables that exceed context limits?
- What prompt patterns yield consistent structured outputs?

### 4. Visualization Designer (Practical)
**Primary Concern**: Chart clarity, appropriate chart selection, accessibility
**Key Questions**:
- How do you auto-select appropriate chart types for data?
- What are accessibility requirements for generated charts?
- How do you handle outliers in visualizations?

### 5. Skeptic/Critic (Adversarial)
**Primary Concern**: Failure modes, hallucinations, overconfidence
**Key Questions**:
- When does LLM-based analysis fail or mislead?
- What guardrails prevent incorrect statistical conclusions?
- How do you validate LLM-generated insights?

### 6. End-User Developer (Implementer)
**Primary Concern**: Integration complexity, maintenance burden, debugging
**Key Questions**:
- What's the simplest architecture that meets requirements?
- How do you handle multi-provider LLM failover?
- What logging/debugging is needed for production use?

## Consolidated Subquestions

1. **Table Parsing & Quality**: Best practices for CSV/Excel parsing including encoding detection, delimiter inference, and malformed data handling
2. **LLM Table Representation**: Optimal formats for representing tabular data to LLMs (markdown, JSON, schema-first) and handling large tables
3. **Transpose Detection**: Approaches for detecting when data orientation is incorrect using LLMs and/or heuristics
4. **Column Relevance Mapping**: How LLMs can identify key columns, dependent variables, and relationships
5. **Statistical Analysis Pipeline**: Preprocessing requirements, regression implementation, and feature importance extraction
6. **Chart Generation Strategy**: Automated chart type selection, library comparison, and accessibility considerations
7. **Validation & Guardrails**: Techniques for validating LLM outputs and preventing incorrect conclusions
