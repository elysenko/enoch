---
name: llm-tabular-analysis
status: in-progress
created: 2026-01-20T00:00:00Z
updated: 2026-01-20T00:00:00Z
---

# Research Contract: LLM-Powered Tabular Data Analysis Tool

## Core Question
What are the best practices and optimal libraries for building an automated tabular data analysis tool that uses LLMs for context detection, column relevance mapping, and transpose decisions, combined with statistical analysis and chart generation?

## Decision/Use-Case
Inform architecture decisions for a Python CLI prototype that:
- Accepts CSV/Excel files
- Uses LLMs to understand table structure and context
- Performs statistical analysis (regression, feature importance)
- Generates visualizations

## Audience
Developer building the tool (technical depth required)

## Scope
### Inclusions
- LLM prompting strategies for table structure analysis
- Pandas vs Polars comparison for tabular manipulation
- Chart library comparison (matplotlib, seaborn, plotly)
- Scikit-learn regression approaches (linear, random forest)
- CSV/Excel parsing edge cases and solutions

### Exclusions
- Cloud-specific solutions (AWS, GCP, Azure services)
- Paid tools and enterprise data platforms
- Pre-2023 tutorials and outdated practices

### Geography
Global (library recommendations are geography-agnostic)

### Timeframe
Current best practices (2024-2025)

## Constraints
### Required Sources
- Technical documentation (official library docs)
- GitHub repositories (real implementations)
- Data science blogs (practical insights)

### Avoided Sources
- Marketing content
- Outdated tutorials (pre-2023)

## Output Format
Bullet summary with:
- Library recommendations with rationale
- Code patterns and examples
- Architecture decision guidance

## Definition of Done
Clear recommendations for:
1. LLM prompt design for table understanding
2. Transpose detection approach
3. Regression tooling selection
4. Chart generation strategy
5. File parsing approach

## Intensity
Standard tier: 3-5 agents, max depth 3, stop score > 8
