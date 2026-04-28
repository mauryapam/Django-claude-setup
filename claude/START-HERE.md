# START HERE — Task to Guide Decision Table

Before writing any code, find your task below and read the linked guide.

---

## What Are You Doing?

### Starting a brand-new project
→ Run `/django-init` in the Claude Code terminal.
→ Read `claude/settings-guide.md` after scaffolding.

### Adding a brand-new feature (model + API + tests)
→ Run `/api-feature <description>` or invoke the `scaffold-feature` skill.
→ Read `claude/architecture.md` first if this is your first feature.

### Adding a new Django app to an existing project
→ Run `/new-app <app-name>`.

### Changing the database schema (adding/altering/dropping columns)
→ Read `claude/migrations.md` BEFORE touching any model.
→ Run `/new-migration <description>` to create the migration safely.

### Writing or fixing tests
→ Read `claude/testing.md`.
→ Invoke the `write-tests` skill or run `/run-tests`.

### Fixing a bug in an existing feature
→ Read `claude/common-mistakes.md` → check if it is a known anti-pattern.
→ Read `claude/architecture.md` → confirm the fix goes in the right layer.

### Reviewing code before a PR or deploy
→ Run `/code-review`.
→ Run through `claude/production-checklist.md`.

### Something is slow (database queries)
→ Invoke the `optimize-queryset` skill.
→ Read `claude/api-patterns.md` → Pagination and queryset optimisation sections.

### Security concern or pre-deploy audit
→ Invoke the `django-security-audit` skill.
→ Read `claude/production-checklist.md`.

### Unsure where a piece of logic belongs
→ Read `claude/architecture.md` → "Where does this go?" decision tree.
→ Read `claude/common-mistakes.md` → anti-patterns list.

---

## Quick Architecture Reminder

```
View        — HTTP only. Validate input → call service → return Response.
Service     — Business logic only. Calls query layer. Raises APIError.
Query       — ORM only. Returns model instances or QuerySets.
```

If your code doesn't fit cleanly into one of those three, read `claude/architecture.md`.

---

## Command Cheatsheet

```bash
make run              # Start dev server
make migrate          # Apply migrations
make mm               # Make migrations (add APP=<name> to target an app)
make shell            # Django shell_plus
make test             # Run all tests with coverage
make format           # black + isort
make lint             # pylint
make typecheck        # mypy
make docker-up        # Start DB + Redis via Docker
```
