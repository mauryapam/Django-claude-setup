# /code-review — DRF Best-Practice Code Review

Review changed files against Django/DRF coding standards before committing.

## Usage

```
/code-review
```

Optionally: `/code-review <file-or-directory>` to review specific files.

---

## Instructions for Claude

### Step 1 — Find Changed Files

```bash
git diff --name-only HEAD
git diff --name-only --cached
```

If a specific path was given, review only that path.

---

### Step 2 — Run Each Check

For each changed `.py` file, check the following. Report findings as a table.

---

#### A. Architecture Layer Violations

**In view files** (`views/*.py`):
- [ ] No direct ORM calls (`Model.objects.*`, `.filter()`, `.get()`, `.save()`)
- [ ] No business logic (conditional branching beyond serializer validation)
- [ ] All responses use `success_response()`, `created_response()`, or `no_content_response()`
- [ ] Serializer `.is_valid(raise_exception=True)` — never `is_valid()` alone

**In service files** (`services/*.py`):
- [ ] No HTTP imports (`Request`, `Response`, `status`)
- [ ] No serializer imports
- [ ] Raises `APIError` (not `Http404` or `ValidationError`)

**In query files** (`model_queries/*.py`):
- [ ] No business logic — only `.filter()`, `.get()`, `.create()`, `.update()`, `.select_related()`, `.prefetch_related()`
- [ ] Returns QuerySet, model instance, or Python primitive — not dict

---

#### B. Performance

- [ ] Any queryset used in a loop without `select_related`/`prefetch_related`? → N+1 risk
- [ ] List views: is pagination applied?
- [ ] `count()` used instead of `len()` on querysets?

---

#### C. Type Hints

- [ ] All function signatures have type hints (args + return type)
- [ ] No bare `Any` return types where the actual type is known

---

#### D. REST Conventions

- [ ] POST → returns 201, not 200
- [ ] DELETE → returns 204
- [ ] PUT/PATCH → returns 200
- [ ] Error responses follow `{"error": "...", "code": "..."}` shape
- [ ] List endpoints have pagination

---

#### E. Security

- [ ] No hardcoded secrets, API keys, or passwords in code
- [ ] Auth/permission classes set on views (not relying solely on global default)
- [ ] No raw SQL strings in queries (`cursor.execute` with user input must use params)
- [ ] Sensitive fields excluded from serializers (passwords, tokens)

---

#### F. Code Quality

- [ ] No bare `except Exception` — catch specific exceptions
- [ ] No `print()` statements — use `logging.getLogger(__name__)`
- [ ] No commented-out code blocks
- [ ] No TODO/FIXME left in code that was supposed to be resolved

---

### Step 3 — Run Automated Checks

```bash
black --check apps/
isort --check-only apps/
pylint apps/ --output-format=text
mypy apps/ --ignore-missing-imports
```

Report any failures.

---

### Step 4 — Output Format

Produce a review report:

```
## Code Review Report

### Files Reviewed
- apps/orders/views/order_view.py
- apps/common/services/order_service.py

### Issues Found

| File | Line | Severity | Issue | Fix |
|------|------|----------|-------|-----|
| order_view.py | 24 | HIGH | Direct ORM call in view | Move to query layer |
| order_view.py | 41 | MED | POST returns 200 | Change to 201 |
| order_service.py | 15 | LOW | Missing return type hint | Add -> OrderModel |

### Passed Checks
- No hardcoded secrets ✓
- Serializer validation correct ✓
- Black formatting ✓

### Summary
3 issues found (1 HIGH, 1 MED, 1 LOW). Fix HIGH issues before merging.
```

---

### Step 5 — Offer to Fix

After the report, ask:
> "Would you like me to fix the HIGH and MED severity issues automatically?"

If yes, fix them one file at a time and re-run the checks to confirm.
