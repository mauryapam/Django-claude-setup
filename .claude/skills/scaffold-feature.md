---
name: scaffold-feature
description: Scaffold a complete 3-layer Django feature (model, query, service, view, serializer, url, test) following the project's architectural conventions
type: prompt
triggers:
  - scaffold feature
  - add feature
  - build feature
  - create feature
  - new feature
---

# Skill: Scaffold Feature

When invoked, guide the user through building a complete Django/DRF feature following the 3-layer architecture.

## How to Invoke

Say any of:
- "scaffold feature for products"
- "add feature: user address management"
- "build feature to handle orders"

Or run the slash command: `/api-feature`

## What This Skill Does

This skill follows the instructions in `.claude/commands/api-feature.md` and additionally:

1. **Reads the existing codebase** to understand naming conventions already in use
2. **Checks for similar existing code** to avoid duplication (e.g., if `ProductQuery` already exists, it extends it rather than creating a duplicate)
3. **Validates the 3-layer separation** at every step before writing code
4. **Generates production-quality code** — not just stubs:
   - Full type hints on every signature
   - Docstrings only where the business rule is non-obvious
   - `select_related`/`prefetch_related` where ForeignKeys are involved
   - Proper status codes (201 for POST, 204 for DELETE)
5. **Writes tests** covering the happy path + the most important error case (404, validation failure)

## Rules This Skill Enforces

- Views: only HTTP logic — no ORM, no business logic
- Services: only business logic — no HTTP imports, raises `APIError` for domain errors
- Queries: only ORM — returns model instances or QuerySets, never dicts
- All new models go in `apps/common/models/`
- Migrations always in `apps/common/migrations/`
- New feature files get a stub test in `tests/`

## Output

After scaffolding, print:
```
Feature scaffolded: <feature-name>

Files created:
  apps/common/models/<domain>.py
  apps/common/model_queries/<domain>_query.py
  apps/common/services/<domain>_service.py
  apps/<app>/serializers/<domain>_serializer.py
  apps/<app>/views/<domain>_view.py
  tests/<app>/test_<domain>_views.py

Endpoints:
  GET    /api/<app>/<domain-plural>/
  POST   /api/<app>/<domain-plural>/
  GET    /api/<app>/<domain-plural>/<id>/
  PUT    /api/<app>/<domain-plural>/<id>/
  DELETE /api/<app>/<domain-plural>/<id>/

Next:
  make mm        — create migration
  make migrate   — apply migration
  make test      — run tests
```
