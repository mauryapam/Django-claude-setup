# Migrations Guide

---

## Golden Rules

1. **All migrations live in `apps/common/migrations/`** — never inside feature app directories
2. **Never edit an applied migration** — create a new one instead
3. **Always review the SQL** with `sqlmigrate` before applying to production
4. **Test on staging first** — migrations are irreversible once applied to prod data

---

## Creating a Migration

```bash
# Always target apps.common (centralized)
python manage.py makemigrations apps.common --name <descriptive_name>

# Or via Makefile
make mm                         # all pending model changes
make mm APP=common              # explicitly target common app
```

Use descriptive names — the migration filename is permanent:
```bash
# Good
make mm NAME=add_price_field_to_product
make mm NAME=create_order_items_table
make mm NAME=add_index_on_user_email

# Bad
make mm NAME=update1
make mm NAME=fix
```

---

## Reviewing Before Applying

### View the raw SQL
```bash
python manage.py sqlmigrate common 0042
# or
make sqlmig N=0042
```

### What to check in the SQL:
- `ALTER TABLE` on a table with millions of rows → may lock the table (see zero-downtime section)
- `DROP COLUMN` → irreversible, confirm no code references the column
- `NOT NULL` column with no default → will fail if existing rows exist
- Missing `INDEX` on a ForeignKey → slow joins

---

## Safe vs Risky Operations

### Always Safe (run any time)
- Adding a nullable column (`null=True`)
- Adding a new table
- Adding an index (though it may be slow on large tables)
- Adding a new choice to a CharField

### Risky — Need Care
| Operation | Risk | Mitigation |
|-----------|------|-----------|
| `NOT NULL` column without default | Fails if existing rows | Add with `null=True` first, backfill, then set `null=False` |
| Removing a column | Data loss | Deploy code that ignores column first, then drop in next deploy |
| Renaming a column | Breaks old code | Use expand-contract pattern (add new, copy, remove old) |
| Large `ALTER TABLE` | Table lock | Use `pt-online-schema-change` or `gh-ost` for MySQL; `pg_repack` for Postgres |

---

## Zero-Downtime Pattern (Expand-Contract)

For renaming a column without downtime:

**Step 1 — Add new column (expand)**
```python
# Migration 0041
operations = [
    migrations.AddField(model_name="product", name="display_name", field=models.CharField(max_length=255, null=True)),
]
```

**Step 2 — Deploy code that writes to both columns**
```python
# In ProductQuery.update():
instance.name = value
instance.display_name = value  # write to both during transition
instance.save()
```

**Step 3 — Backfill the new column**
```python
# Management command or data migration
Product.objects.filter(display_name__isnull=True).update(display_name=F("name"))
```

**Step 4 — Drop old column (contract)**
```python
# Migration 0043 — only after confirming no code reads the old column
operations = [
    migrations.RemoveField(model_name="product", name="name"),
]
```

---

## Data Migrations

For transforming existing data:

```python
# Migration 0043_backfill_product_slug.py
from django.db import migrations
from django.utils.text import slugify


def populate_slug(apps: object, schema_editor: object) -> None:
    Product = apps.get_model("common", "Product")
    for product in Product.objects.filter(slug="").iterator(chunk_size=1000):
        product.slug = slugify(product.name)
        product.save(update_fields=["slug"])


def reverse_populate_slug(apps: object, schema_editor: object) -> None:
    Product = apps.get_model("common", "Product")
    Product.objects.update(slug="")


class Migration(migrations.Migration):
    dependencies = [("common", "0042_add_product_slug")]
    operations = [migrations.RunPython(populate_slug, reverse_populate_slug)]
```

**Note:** Use `.iterator(chunk_size=1000)` to avoid loading all rows into memory.

---

## Migration Checklist (before applying to production)

- [ ] `sqlmigrate` output reviewed — no unexpected operations
- [ ] `NOT NULL` columns have a default or existing rows are backfilled
- [ ] No column drops without confirming code is already updated
- [ ] Applied successfully to staging database
- [ ] Application behaves correctly on staging with new schema
- [ ] Data migration (if any) verified — row counts match expectations
- [ ] Rollback plan documented if migration fails mid-way

---

## Squashing Migrations

After many migrations accumulate, squash them:
```bash
python manage.py squashmigrations common 0001 0050
```

Only do this if all team members are on the same migration baseline (e.g., after a release freeze).
