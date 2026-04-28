# /django-init — Scaffold a Production-Ready Django Project

Scaffold a complete, production-ready Django REST API project from scratch.

## Instructions for Claude

When the user runs `/django-init`, follow these steps exactly. Ask for the project name first if not provided.

---

### Step 1 — Gather Requirements

Ask the user:
1. **Project name** (used for directory and Python module name, e.g. `myservice`)
2. **Database** — MySQL or PostgreSQL? (default: PostgreSQL)
3. **Auth** — JWT, Session, or Token auth? (default: JWT via PyJWT)
4. **Python version** — (default: 3.11)

---

### Step 2 — Create Directory Structure

```
<project-name>/
├── config/
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── django_settings.py
│   │   ├── local.py
│   │   ├── production.py
│   │   └── env_vars.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── apps/
│   ├── __init__.py
│   └── common/
│       ├── __init__.py
│       ├── apps.py
│       ├── admin.py
│       ├── models/
│       │   └── __init__.py
│       ├── model_queries/
│       │   └── __init__.py
│       ├── services/
│       │   └── __init__.py
│       ├── exceptions/
│       │   ├── __init__.py
│       │   └── api_exceptions.py
│       ├── middleware/
│       │   ├── __init__.py
│       │   └── request_id_middleware.py
│       ├── utilities/
│       │   ├── __init__.py
│       │   └── response.py
│       ├── enums/
│       │   └── __init__.py
│       └── migrations/
│           └── __init__.py
├── tests/
│   ├── __init__.py
│   └── conftest.py
├── requirements/
│   ├── base.txt
│   ├── development.txt
│   └── production.txt
├── manage.py
├── Makefile
├── pyproject.toml
├── .pylintrc
├── .pre-commit-config.yaml
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── .gitignore
└── CLAUDE.md
```

---

### Step 3 — Write Each File

#### `config/settings/__init__.py`
```python
from config.settings.base import *  # noqa: F401, F403

import os
env = os.getenv("DJANGO_ENV", "local")
if env == "production":
    from config.settings.production import *  # noqa: F401, F403
else:
    from config.settings.local import *  # noqa: F401, F403
```

#### `config/settings/env_vars.py`
```python
import os
from typing import Optional


def get_env(key: str, default: Optional[str] = None, required: bool = False) -> str:
    value = os.environ.get(key, default)
    if required and value is None:
        raise EnvironmentError(f"Required environment variable '{key}' is not set.")
    return value  # type: ignore[return-value]


def get_bool_env(key: str, default: bool = False) -> bool:
    return get_env(key, str(default)).lower() in ("true", "1", "yes")


def get_int_env(key: str, default: int = 0) -> int:
    return int(get_env(key, str(default)))
```

#### `config/settings/base.py`
```python
from pathlib import Path
from config.settings.env_vars import get_env, get_bool_env, get_int_env

BASE_DIR = Path(__file__).resolve().parent.parent.parent

SECRET_KEY = get_env("SECRET_KEY", required=True)
DEBUG = get_bool_env("DEBUG", default=False)
ALLOWED_HOSTS = get_env("ALLOWED_HOSTS", default="").split(",")

DJANGO_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]

THIRD_PARTY_APPS = [
    "rest_framework",
    "corsheaders",
    "django_filters",
]

LOCAL_APPS = [
    "apps.common",
]

INSTALLED_APPS = DJANGO_APPS + THIRD_PARTY_APPS + LOCAL_APPS

MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
    "apps.common.middleware.request_id_middleware.RequestIdMiddleware",
]

ROOT_URLCONF = "config.urls"
WSGI_APPLICATION = "config.wsgi.application"
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "100/hour",
        "user": "1000/hour",
    },
    "EXCEPTION_HANDLER": "apps.common.exceptions.api_exceptions.custom_exception_handler",
}
```

#### `config/settings/django_settings.py`
```python
# Database, Cache, Static, Media, Logging — imported by base.py or local/production
from config.settings.env_vars import get_env, get_int_env

# --- Database ---
# MySQL option (uncomment and install mysqlclient):
# DATABASES = {
#     "default": {
#         "ENGINE": "django.db.backends.mysql",
#         "NAME": get_env("DB_NAME"),
#         "USER": get_env("DB_USER"),
#         "PASSWORD": get_env("DB_PASSWORD"),
#         "HOST": get_env("DB_HOST", "127.0.0.1"),
#         "PORT": get_env("DB_PORT", "3306"),
#         "OPTIONS": {"charset": "utf8mb4"},
#     }
# }

# PostgreSQL (default):
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": get_env("DB_NAME"),
        "USER": get_env("DB_USER"),
        "PASSWORD": get_env("DB_PASSWORD"),
        "HOST": get_env("DB_HOST", "127.0.0.1"),
        "PORT": get_env("DB_PORT", "5432"),
        "CONN_MAX_AGE": get_int_env("DB_CONN_MAX_AGE", 60),
    }
}

# --- Cache ---
REDIS_HOST = get_env("REDIS_HOST", "127.0.0.1")
REDIS_PORT = get_env("REDIS_PORT", "6379")

CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": f"redis://{REDIS_HOST}:{REDIS_PORT}/1",
        "OPTIONS": {"CLIENT_CLASS": "django_redis.client.DefaultClient"},
    }
}

# --- Static & Media ---
STATIC_URL = "/static/"
STATIC_ROOT = "staticfiles/"
MEDIA_URL = "/media/"
MEDIA_ROOT = "mediafiles/"

# --- Internationalisation ---
LANGUAGE_CODE = "en-us"
TIME_ZONE = "Asia/Kolkata"
USE_I18N = True
USE_TZ = True
```

#### `config/settings/local.py`
```python
from config.settings.django_settings import *  # noqa: F401, F403

DEBUG = True
ALLOWED_HOSTS = ["*"]

CORS_ALLOW_ALL_ORIGINS = True

# Show SQL queries in shell
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "root": {"handlers": ["console"], "level": "DEBUG"},
    "loggers": {
        "django.db.backends": {"handlers": ["console"], "level": "DEBUG", "propagate": False},
    },
}
```

#### `config/settings/production.py`
```python
from config.settings.django_settings import *  # noqa: F401, F403
from config.settings.env_vars import get_env

DEBUG = False
ALLOWED_HOSTS = get_env("ALLOWED_HOSTS", required=True).split(",")

# Security headers
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
X_FRAME_OPTIONS = "DENY"

# CORS — whitelist only
CORS_ALLOWED_ORIGINS = get_env("CORS_ALLOWED_ORIGINS", default="").split(",")

# Logging — JSON format for log aggregators
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "json": {
            "()": "pythonjsonlogger.jsonlogger.JsonFormatter",
            "format": "%(asctime)s %(levelname)s %(name)s %(message)s",
        }
    },
    "handlers": {
        "console": {"class": "logging.StreamHandler", "formatter": "json"},
    },
    "root": {"handlers": ["console"], "level": "INFO"},
}
```

#### `apps/common/exceptions/api_exceptions.py`
```python
from typing import Any
from rest_framework.views import exception_handler
from rest_framework.response import Response
from rest_framework import status


class APIError(Exception):
    def __init__(self, message: str, code: str = "error", status_code: int = 400) -> None:
        self.message = message
        self.code = code
        self.status_code = status_code
        super().__init__(message)


def custom_exception_handler(exc: Any, context: Any) -> Response | None:
    response = exception_handler(exc, context)
    if response is not None:
        response.data = {"error": response.data, "code": exc.__class__.__name__.lower()}
    if isinstance(exc, APIError):
        return Response(
            {"error": exc.message, "code": exc.code},
            status=exc.status_code,
        )
    return response
```

#### `apps/common/middleware/request_id_middleware.py`
```python
import uuid
from django.http import HttpRequest, HttpResponse


class RequestIdMiddleware:
    def __init__(self, get_response):  # type: ignore[no-untyped-def]
        self.get_response = get_response

    def __call__(self, request: HttpRequest) -> HttpResponse:
        request.request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))  # type: ignore[attr-defined]
        response = self.get_response(request)
        response["X-Request-ID"] = request.request_id  # type: ignore[attr-defined]
        return response
```

#### `apps/common/utilities/response.py`
```python
from typing import Any
from rest_framework.response import Response


def success_response(data: Any = None, message: str = "Success", status: int = 200) -> Response:
    return Response({"message": message, "data": data}, status=status)


def created_response(data: Any = None, message: str = "Created") -> Response:
    return success_response(data=data, message=message, status=201)


def no_content_response() -> Response:
    return Response(status=204)
```

#### `config/urls.py`
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/health/", include("apps.common.urls")),
]
```

#### `apps/common/urls.py` (health check)
```python
from django.urls import path
from django.http import JsonResponse


def health_check(request):  # type: ignore[no-untyped-def]
    return JsonResponse({"status": "ok"})


urlpatterns = [path("", health_check, name="health_check")]
```

---

### Step 4 — Write Supporting Files

Use `templates/Makefile.template`, `templates/pyproject.toml.template`,
`templates/docker-compose.yml.template`, and `templates/requirements/` as the source.
Adapt them to the chosen database (PostgreSQL driver: `psycopg2-binary`, MySQL: `mysqlclient`).

Write `.env.example`:
```
DJANGO_ENV=local
SECRET_KEY=change-me-in-production
DEBUG=True

DB_NAME=myproject
DB_USER=myproject
DB_PASSWORD=secret
DB_HOST=127.0.0.1
DB_PORT=5432

REDIS_HOST=127.0.0.1
REDIS_PORT=6379

ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:3000
```

---

### Step 5 — Finish Setup

Run these commands to complete initialisation:
```bash
pip install -r requirements/development.txt
pre-commit install
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

Tell the user what was created and print the URL: `http://127.0.0.1:8000/api/health/`

---

### Notes

- Do NOT include Celery — keep initial scaffold minimal
- Do NOT create a superuser automatically — user will run `createsuperuser` manually
- All migrations go in `apps/common/migrations/` — never in feature app dirs
- Copy the project CLAUDE.md from this setup's CLAUDE.md and fill in project name
