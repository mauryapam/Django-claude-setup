# Django REST API — Claude Code Guidelines

> Copy this file into any Django/DRF project. Update the sections marked `<!-- PROJECT -->` with project-specific details.

---

## Quick Reference

| Your Task | Read This Guide |
|-----------|----------------|
| Building a new feature end-to-end | `claude/architecture.md` + `claude/api-patterns.md` |
| Adding a model or changing schema | `claude/migrations.md` |
| Writing or fixing tests | `claude/testing.md` |
| Configuring settings or environment | `claude/settings-guide.md` |
| Something feels wrong, unsure where code goes | `claude/common-mistakes.md` |
| About to deploy or ship | `claude/production-checklist.md` |
| Starting fresh on a new feature | `claude/START-HERE.md` |

---

## Architecture — The 3-Layer Rule

All code must fit into exactly one of these layers. Never mix them.

```
HTTP Request
    ↓
View Layer          apps/<app>/views/          — validate input, call service, return Response
    ↓
Service Layer       apps/common/services/      — business logic, orchestration, side effects
    ↓
Query Layer         apps/common/model_queries/ — raw ORM only, no decisions
    ↓
Database
```

**Non-negotiable rules:**
1. Views never touch the ORM directly — call a service or query class instead
2. Services never import from views or serializers
3. All migrations live in `apps/common/migrations/` — never inside feature app dirs
4. Every Python file must have type hints on all function signatures
5. Run `make format` (black + isort) before every commit

---

## Available Slash Commands

Run these in the Claude Code terminal:

| Command | What It Does |
|---------|-------------|
| `/django-init` | Scaffold a complete production-ready Django project from scratch |
| `/new-app <name>` | Add a new Django app with the full 3-layer folder structure |
| `/api-feature <description>` | Build a complete CRUD feature (model → service → view → test) |
| `/code-review` | Review changed files against DRF best practices |
| `/new-migration <name>` | Create a migration with SQL preview and safety checks |
| `/run-tests [path]` | Run pytest with coverage report |

---

## Available Skills

Invoke via the Skill tool or by describing the task:

| Skill | Trigger Phrase | What It Does |
|-------|---------------|-------------|
| `scaffold-feature` | "scaffold feature", "add feature" | Full 3-layer feature scaffolding with tests |
| `optimize-queryset` | "fix N+1", "optimize queries" | Detect and fix ORM performance issues |
| `write-tests` | "write tests", "add test coverage" | Generate comprehensive test suite for a module |
| `django-security-audit` | "security audit", "check security" | Audit code against OWASP + Django security checklist |

---

## <!-- PROJECT --> Project-Specific Notes

<!-- Add project-specific context here: -->
<!-- - Main apps and their responsibilities -->
<!-- - External services used (queues, caches, third-party APIs) -->
<!-- - Deployment environment -->
<!-- - Any deviations from the standard patterns above -->

---

## Naming Conventions

| What | Pattern | Example |
|------|---------|---------|
| Model class | `PascalCase` noun | `ProductVariant` |
| Query class | `<Domain>Query` | `ProductQuery` |
| Service class | `<Domain>Service` | `ProductService` |
| View class | `<Domain>View` | `ProductListView` |
| Serializer | `<Action><Domain>Serializer` | `CreateProductSerializer` |
| URL name | `snake_case` | `product_create` |
| Migration | Auto-generated, descriptive `--name` flag | `add_product_price_field` |
