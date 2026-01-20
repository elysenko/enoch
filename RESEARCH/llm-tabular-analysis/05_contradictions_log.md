# Contradictions and Resolutions

## 1. Pandas vs Polars: When to Use Which

**Tension**: Sources recommend Polars for performance but acknowledge Pandas has better ecosystem integration.

**Resolution**: Use BOTH strategically:
- Polars for data loading and heavy transformations (5-10x faster)
- Convert to Pandas for sklearn (automatic copy anyway) or visualization libraries
- As of sklearn 1.4+, Polars output is natively supported for transformers

**Recommendation**: Start with Polars, convert to Pandas only when required by downstream library.

## 2. LLM Table Serialization Format

**Tension**: HTML performs best (MS Research) but uses more tokens. CSV is more token-efficient but underperforms.

**Resolution**: Use task-appropriate format:
- HTML/Markdown for structure-heavy tasks (header detection, relationships)
- JSON for schema-first approaches with strict output
- Consider token budget: HTML may 2-3x token cost

**Recommendation**: Default to Markdown (good balance), use HTML for complex tables, JSON for structured output extraction.

## 3. Feature Importance: MDI vs Permutation

**Tension**: Tree-based MDI is fast but biased toward high-cardinality features. Permutation is unbiased but slower.

**Resolution**: Both have valid use cases:
- MDI: Quick exploration, tree-based models
- Permutation: Production/reporting, any model type, more reliable

**Recommendation**: Use permutation importance for final reporting; MDI acceptable for quick iteration.

## 4. Chart Library Selection

**Tension**: Plotly is most capable but has browser dependencies. Matplotlib is universal but verbose.

**Resolution**: Match to use case:
- CLI tool with static output → matplotlib/seaborn
- Interactive analysis → Plotly
- Auto-selection → AutoViz or custom logic

**Recommendation**: For CLI prototype, matplotlib/seaborn with optional Plotly for interactive mode.

## 5. LLM Transpose Detection Reliability

**Tension**: Research shows LLMs perform poorly (~50%) on direct transpose tasks, but well (94-97%) on header detection.

**Resolution**: Don't ask LLM to transpose directly. Instead:
1. Use LLM to identify headers (high accuracy)
2. Apply heuristics based on header analysis
3. Validate with data type consistency checks

**Recommendation**: Hybrid approach - LLM for semantic understanding, heuristics for structural decisions.
