# Django Claude Code Setup

A reusable Claude Code configuration for production-ready Python/Django DRF projects.

## What's Included

```
.claude/
  settings.json          — Allowed tools, permissions, post-edit hooks
  commands/              — Slash commands (/django-init, /new-app, /api-feature, etc.)
  skills/                — Reusable agent skills (scaffold-feature, optimize-queryset, etc.)
claude/
  START-HERE.md          — Task-to-guide decision table
  architecture.md        — 3-layer pattern (Query → Service → View)
  settings-guide.md      — Multi-environment settings management
  testing.md             — Test conventions and mocking rules
  migrations.md          — Migration safety workflow
  api-patterns.md        — DRF serializers, views, routers
  common-mistakes.md     — Anti-patterns and how to fix them
  production-checklist.md — Pre-deploy checklist
templates/
  settings/              — Multi-env settings templates
  app_structure/         — Layer-by-layer code templates
  Makefile.template      — Standard make commands
  pyproject.toml.template — black, isort, mypy, pytest config
  docker-compose.yml.template
  Dockerfile.template
  requirements/          — base / development / production split
```

---

## How to Use in a New Project

### Option A — Copy into an existing project

```bash
# From this directory, copy Claude config into your project
cp -r .claude/ claude/ /path/to/your-project/
cp CLAUDE.md /path/to/your-project/

# Edit CLAUDE.md — fill in the PROJECT-SPECIFIC NOTES section
```

### Option B — Scaffold a brand new project

```bash
# 1. Open Claude Code in the directory where you want the new project
cd /path/to/projects

# 2. Run the init command
/django-init

# Claude will ask for your project name and scaffold everything
```

---

## Prerequisites

- [Claude Code CLI](https://claude.ai/code) installed
- Python 3.11+
- Docker + Docker Compose (for local DB and Redis)
- `pre-commit` (`pip install pre-commit`)

---

## First-Time Setup (after copying into a project)

```bash
# Install dependencies
pip install -r requirements/development.txt

# Install git hooks
pre-commit install

# Copy and configure environment
cp .env.example .env
# Edit .env with your local DB credentials

# Start services
docker compose up -d db redis

# Apply migrations
make migrate

# Start development server
make run
```

---

## Template Usage

Templates in `templates/` are **reference files**, not auto-applied. When scaffolding
a new project with `/django-init`, Claude reads these templates and adapts them to
your project name and choices. You can also read them directly when setting up manually.

---

## Customising This Setup

- Add project-specific rules to `CLAUDE.md` in the `PROJECT-SPECIFIC NOTES` section
- Add new slash commands as `.md` files in `.claude/commands/`
- Add new skills as `.md` files in `.claude/skills/`
- Adjust `settings.json` permissions for your tool stack
