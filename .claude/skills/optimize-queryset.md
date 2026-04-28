---
name: optimize-queryset
description: Detect and fix N+1 ORM query problems, missing indexes, and inefficient queryset usage in Django code
type: prompt
triggers:
  - fix N+1
  - optimize queries
  - slow queries
  - queryset performance
  - database performance
  - optimize ORM
---

# Skill: Optimize Queryset

Detect and fix ORM performance issues in Django/DRF code.

## How to Invoke

Say any of:
- "fix N+1 queries in order views"
- "optimize queryset in ProductService"
- "there are slow queries in the API, help fix them"

## What This Skill Does

### 1. Detect N+1 Patterns

Scans the specified file or directory for:

```python
# BAD — N+1: queries DB once per item in loop
for order in orders:
    print(order.user.email)  # extra query each iteration

# FIX — prefetch in advance
orders = Order.objects.select_related("user").all()
```

Common patterns to flag:
- Accessing a ForeignKey attribute inside a loop without `select_related`
- Accessing a ManyToMany/reverse FK in a loop without `prefetch_related`
- Calling `.count()` inside a loop when it could be annotated
- Serializer `SerializerMethodField` that fires a query per instance

### 2. Fix Each Occurrence

Replace with the correct `select_related` / `prefetch_related` call in the query layer:

```python
# In <Domain>Query:
@staticmethod
def get_orders_with_user() -> QuerySet:
    return Order.objects.select_related("user").prefetch_related("items").all()
```

Then update the service to call the optimised query method.

### 3. Check for Missing Indexes

For each ForeignKey and any field used in `.filter()` or `.order_by()`:
- Confirm `db_index=True` or that it is a primary/unique key
- If missing, suggest adding in a migration:

```python
# models.py
user = models.ForeignKey(User, on_delete=models.CASCADE, db_index=True)
# OR for existing column:
# python manage.py makemigrations --name add_index_order_user
```

### 4. Check Queryset Evaluation

Flag unnecessary `.all()` calls on already-evaluated querysets, and `.len()` vs `.count()`:

```python
# BAD
orders = Order.objects.all()
count = len(orders)  # evaluates queryset then counts in Python

# GOOD
count = Order.objects.count()  # single COUNT(*) SQL query
```

### 5. Bulk Operations

Flag single-object create/update inside a loop that could be batched:

```python
# BAD
for item in items:
    OrderItem.objects.create(**item)

# GOOD
OrderItem.objects.bulk_create([OrderItem(**item) for item in items])
```

## Output Format

```
## Queryset Optimisation Report

### File: apps/orders/views/order_view.py
Line 34: N+1 detected — accessing order.user inside loop
  Fix: Use select_related("user") in query layer

### File: apps/common/model_queries/order_query.py
Line 12: Missing select_related — added select_related("user", "items")

### Changes Applied
  apps/common/model_queries/order_query.py — added select_related
  apps/orders/views/order_view.py — uses optimised query method

### Remaining Manual Review
  Check if OrderItem model needs db_index on order_id FK
```
