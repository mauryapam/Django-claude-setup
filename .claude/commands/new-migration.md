# /new-migration — Safe Migration Workflow

Create a Django migration with SQL preview and safety checks.

## Usage

```
/new-migration <description>
```

Example: `/new-migration add_price_field_to_product`

---

## Instructions for Claude

### Step 1 — Check Pending Changes

```bash
python manage.py showmigrations
python manage.py migrate --check
```

Show the user which apps have unapplied migrations.

---

### Step 2 — Identify Change Type

Ask if not obvious from context:
- **Additive** — adding new column (with default), new table, new index → SAFE
- **Altering** — changing column type, renaming column → RISK: requires table lock
- **Removing** — dropping column or table → RISK: data loss, must verify no code uses it
- **Data migration** — transforming existing data → RISK: slow on large tables

If ALTER or DROP: warn the user explicitly before continuing.

---

### Step 3 — Create the Migration

```bash
python manage.py makemigrations apps.common --name <description>
```

Always target `apps.common` (centralized migrations).

If the user is on a separate app structure, use `python manage.py makemigrations --name <description>`.

---

### Step 4 — Review the Migration File

Read and display the generated migration. Check:
- [ ] `dependencies` point to the correct previous migration
- [ ] `operations` match the intended change
- [ ] No accidental extra operations (dropped fields, etc.)
- [ ] For new columns with `null=False`: a `default` is provided

---

### Step 5 — Preview SQL

```bash
python manage.py sqlmigrate common <migration-number>
```

Display the raw SQL so the user can confirm what will run against the database.

Flag if the SQL contains:
- `ALTER TABLE` on a likely large table → suggest running with pt-online-schema-change
- `DROP COLUMN` → irreversible, double-confirm
- Missing index on a ForeignKey → suggest adding `db_index=True`

---

### Step 6 — Stage the Migration

```bash
git add apps/common/migrations/<new-migration-file>.py
```

Print the migration filename and remind the user to test on staging before running on production:

```
✓ Migration created: 0042_add_price_field_to_product.py
✓ SQL preview shown above

Before applying to production:
  1. Apply to staging: make migrate
  2. Verify app behaviour on staging
  3. Then apply to production during a maintenance window (if schema change)
```
