# /new-app — Scaffold a New Django App

Add a new Django application with the full 3-layer folder structure.

## Usage

```
/new-app <app-name>
```

Example: `/new-app orders`

---

## Instructions for Claude

### Step 1 — Confirm App Name

If no `<app-name>` is given, ask for it. Validate:
- lowercase, underscore-separated (e.g. `order_items`, not `OrderItems`)
- not already in `INSTALLED_APPS`

### Step 2 — Create App Directory

Create `apps/<app-name>/` with this structure:

```
apps/<app-name>/
├── __init__.py
├── apps.py
├── admin.py
├── urls.py
├── views/
│   └── __init__.py
└── serializers/
    ├── __init__.py
    └── request/
        └── __init__.py
```

#### `apps/<app-name>/apps.py`
```python
from django.apps import AppConfig


class <AppNamePascal>Config(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.<app_name>"
```

#### `apps/<app-name>/urls.py`
```python
from django.urls import path

# Import views here as you build them
# from apps.<app_name>.views.<feature>_view import <Feature>View

urlpatterns: list = []
```

#### `apps/<app-name>/admin.py`
```python
from django.contrib import admin

# Register your models here
```

### Step 3 — Add Model Query and Service Stubs in common/

Create placeholder files:
- `apps/common/model_queries/<app_name>_query.py`
- `apps/common/services/<app_name>_service.py`

#### `apps/common/model_queries/<app_name>_query.py`
```python
# Query layer — ORM operations only, no business logic


class <AppNamePascal>Query:
    pass
```

#### `apps/common/services/<app_name>_service.py`
```python
# Service layer — business logic and orchestration
from apps.common.model_queries.<app_name>_query import <AppNamePascal>Query


class <AppNamePascal>Service:
    def __init__(self) -> None:
        self.query = <AppNamePascal>Query()
```

### Step 4 — Register in Settings

Add `"apps.<app_name>"` to `LOCAL_APPS` in `config/settings/base.py`.

### Step 5 — Wire URLs

Add to `config/urls.py`:
```python
path("api/<app-name>/", include("apps.<app_name>.urls")),
```

### Step 6 — Create Stub Test File

Create `tests/<app_name>/` directory with:
- `tests/<app_name>/__init__.py`
- `tests/<app_name>/test_views.py` with a placeholder test class

```python
import pytest


@pytest.mark.django_db
class Test<AppNamePascal>Views:
    def test_placeholder(self) -> None:
        # Add your tests here
        pass
```

### Step 7 — Report

Print a summary:
```
✓ Created apps/<app-name>/
✓ Registered in INSTALLED_APPS
✓ URLs wired at /api/<app-name>/
✓ Stub query + service created in apps/common/
✓ Test file created at tests/<app_name>/

Next steps:
  1. Add models in apps/common/models/<app_name>.py
  2. Run: make mm  (to create migration)
  3. Add views in apps/<app-name>/views/
  4. Use /api-feature to build your first endpoint
```
