---
name: 1-unstructured-data-import
status: backlog
created: 2026-01-20T22:10:41Z
progress: 0%
prd: .claude/prds/1-unstructured-data-import.md
github: [Will be updated when synced to GitHub]
---

# Epic: 1-unstructured-data-import

## Overview

Implement an unstructured data import system that accepts text, markdown, CSV, and JSON inputs, parses them into structured data, and stores them in the existing PostgreSQL schema. The implementation follows existing FastAPI patterns from `webhook_handler.py` and async patterns from `config_aggregator.py`.

## Architecture Decisions

- **FastAPI router**: Add new `/api/import` endpoint following existing webhook_handler.py patterns
- **Parser registry pattern**: Pluggable parsers with format auto-detection and fallback chain
- **Pydantic validation**: Use Pydantic models for input/output validation
- **Async processing**: Use FastAPI BackgroundTasks for large imports (existing pattern)
- **JSONB storage**: Store intermediate/raw data in JSONB columns for flexibility

## Technical Approach

### Backend Services

1. **Import API Router** (`import/api.py`)
   - POST `/api/import` endpoint
   - Format auto-detection via content analysis
   - Multipart and JSON body support

2. **Parser Module** (`import/parsers/`)
   - Base parser abstract class
   - Text parser (key-value extraction, line parsing)
   - JSON parser (direct structure mapping)
   - CSV parser (header-based field mapping)
   - Markdown parser (frontmatter + content extraction)

3. **Data Processor** (`import/processor.py`)
   - Schema mapping logic
   - Type coercion and validation
   - Error aggregation with positions

### Infrastructure

- Integrates with existing FastAPI app in webhook_handler.py
- Uses existing Pydantic/aiohttp dependencies
- No new infrastructure required

## Implementation Strategy

1. Create parser base class and registry
2. Implement JSON and text parsers first (simplest)
3. Add CSV and markdown parsers
4. Create import API endpoint
5. Add schema mapping and validation
6. Write tests

## Task Breakdown Preview

- [ ] Task 1: Create import module structure with base parser class
- [ ] Task 2: Implement JSON and text parsers with format detection
- [ ] Task 3: Implement CSV and markdown parsers
- [ ] Task 4: Create import API endpoint with request/response models
- [ ] Task 5: Implement schema mapper and validation
- [ ] Task 6: Add async processor for batch imports
- [ ] Task 7: Write unit and integration tests

## Dependencies

- Existing FastAPI setup (webhook_handler.py)
- Existing Pydantic models
- Python stdlib csv, json modules
- PyYAML (already in requirements)

## Success Criteria (Technical)

- All 4 format parsers working with >90% accuracy on well-formed input
- API returns structured import results with error details
- Async processing handles 1000+ record imports without timeout
- Unit test coverage for all parsers
- Integration test for full import flow

## Estimated Effort

- 7 tasks total
- Core implementation: Tasks 1-6
- Testing: Task 7
- Critical path: Base parser → Format parsers → API endpoint → Tests

## Tasks Created

- [ ] 001.md - Create import module structure with base parser class (parallel: true)
- [ ] 002.md - Implement JSON and text parsers with format detection (parallel: false)
- [ ] 003.md - Implement CSV and markdown parsers (parallel: true)
- [ ] 004.md - Create import API endpoint with request/response models (parallel: false)
- [ ] 005.md - Implement schema mapper and validation (parallel: false)
- [ ] 006.md - Add async processor for batch imports (parallel: false)
- [ ] 007.md - Write unit and integration tests (parallel: false)

Total tasks: 7
Parallel tasks: 2
Sequential tasks: 5
Estimated total effort: 28 hours
