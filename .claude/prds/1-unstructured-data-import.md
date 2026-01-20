---
name: unstructured-data-import
description: Import unstructured data and convert to structured format
status: backlog
priority: high
created: 2026-01-20T22:08:33Z
updated: 2026-01-20T22:08:33Z
---

# Unstructured Data Import

## Overview

Enable users to import unstructured data (text, documents, raw content) and automatically convert it into structured, queryable data formats compatible with the existing PostgreSQL schema.

## Problem Statement

Users need to import data from various unstructured sources (plain text, markdown, CSV, JSON fragments, raw documents) and have the system automatically parse, extract, and structure this data into the application's data model.

## Goals

1. Accept multiple unstructured input formats (text, markdown, CSV, JSON)
2. Parse and extract meaningful data elements using pattern recognition
3. Convert extracted data to structured output matching existing schema
4. Validate and normalize extracted data before storage
5. Provide feedback on import success/failures

## Non-Goals

- Real-time streaming data import
- Binary file format support (PDF, Word, images)
- Machine learning-based entity extraction (use pattern-based for v1)

## Technical Approach

### Architecture

Following existing patterns in the codebase:
- FastAPI endpoint for data ingestion (similar to `webhook_handler.py`)
- Async processing using aiohttp patterns (similar to `config_aggregator.py`)
- Pydantic models for validation
- JSONB storage for flexible intermediate data
- Background task processing for large imports

### Components

1. **Import API Endpoint** (`/api/import`)
   - POST endpoint accepting multipart/form-data or JSON
   - Content-type detection
   - Request validation

2. **Parser Registry**
   - Pluggable parsers for different formats
   - Format auto-detection
   - Fallback chain (like scenario-loader.sh pattern)

3. **Data Extractor**
   - Pattern-based field extraction
   - Key-value pair detection
   - List/table parsing

4. **Schema Mapper**
   - Map extracted fields to target schema
   - Type coercion and validation
   - Relationship inference

5. **Import Processor**
   - Async batch processing
   - Progress tracking
   - Error aggregation

### Data Flow

```
Input → Format Detection → Parser → Extractor → Mapper → Validator → Storage
```

## API Design

### Import Endpoint

```python
POST /api/import
Content-Type: multipart/form-data | application/json

Request:
{
  "data": "<raw unstructured content>",
  "format": "auto" | "text" | "markdown" | "csv" | "json",
  "target_schema": "features" | "journeys" | "conversations",
  "options": {
    "strict": false,
    "dry_run": false
  }
}

Response:
{
  "import_id": "uuid",
  "status": "completed" | "partial" | "failed",
  "records_processed": 10,
  "records_imported": 8,
  "errors": [...]
}
```

## File Structure

```
.claude/services/ccpm-infra/src/
├── import/
│   ├── __init__.py
│   ├── api.py              # FastAPI router
│   ├── parsers/
│   │   ├── __init__.py
│   │   ├── base.py         # Abstract parser
│   │   ├── text_parser.py
│   │   ├── markdown_parser.py
│   │   ├── csv_parser.py
│   │   └── json_parser.py
│   ├── extractor.py        # Data extraction logic
│   ├── mapper.py           # Schema mapping
│   ├── validator.py        # Pydantic validation
│   └── processor.py        # Async import processor
```

## Acceptance Criteria

1. [ ] API endpoint accepts text, markdown, CSV, and JSON formats
2. [ ] Auto-detection correctly identifies input format
3. [ ] Parser extracts key-value pairs from unstructured text
4. [ ] Extracted data validates against target Pydantic models
5. [ ] Import results include success/failure counts
6. [ ] Errors are aggregated with line numbers/positions
7. [ ] Async processing handles imports >1000 records
8. [ ] Unit tests cover all parsers
9. [ ] Integration test validates full import flow

## Dependencies

- Existing FastAPI setup in webhook_handler.py
- Pydantic models for validation
- PostgreSQL with JSONB support
- aiohttp for async operations

## Risks

1. **Format ambiguity**: Some inputs may be ambiguous between formats
   - Mitigation: Allow explicit format specification, provide confidence scores

2. **Performance**: Large imports may timeout
   - Mitigation: Background processing with progress callbacks

## Timeline

- Phase 1: Core parser infrastructure and text/JSON support
- Phase 2: Markdown and CSV parsers
- Phase 3: Advanced extraction patterns and relationship inference
