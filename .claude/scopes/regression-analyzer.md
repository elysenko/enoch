---
name: regression-analyzer
status: active
work_dir: /home/ubuntu/repos/regression-analyzer

deploy:
  enabled: true
  namespace: regression-analyzer
  registry: ubuntu.desmana-truck.ts.net:30500
  manifests: k8s/
  secrets_from: .env
  images:
    - name: regression-analyzer
      dockerfile: Dockerfile
      context: .
---

# Regression Analyzer

LLM-powered tabular data analysis tool with FastAPI web API.

## Components

- **API**: FastAPI REST endpoints for file upload and analysis
- **Pipeline**: Async analysis pipeline with stats and charts

## Endpoints

- `POST /api/v1/upload` - Upload CSV/Excel files
- `POST /api/v1/analyze` - Run analysis on uploaded file
- `GET /api/v1/jobs/{id}` - Get job status and results
- `GET /api/v1/health` - Health check

## Environment Variables

- `OPENAI_API_KEY` - OpenAI API key for LLM analysis
- `ANTHROPIC_API_KEY` - Anthropic API key (alternative)
