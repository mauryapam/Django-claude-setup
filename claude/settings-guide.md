# Settings Guide — Multi-Environment Configuration

---

## Settings File Layout

```
config/settings/
├── __init__.py          # Entry point — imports base then local or production
├── base.py              # INSTALLED_APPS, MIDDLEWARE, REST_FRAMEWORK config
├── django_settings.py   # DATABASES, CACHES, STATIC, MEDIA, LOGGING
├── local.py             # Dev overrides: DEBUG=True, CORS open, verbose logging
├── production.py        # Prod overrides: strict security, secrets from env
└── env_vars.py          # Typed env var loader
```

---

## What Goes Where

| Setting | File | Reason |
|---------|------|--------|
| `INSTALLED_APPS`, `MIDDLEWARE` | `base.py` | Same across all environments |
| `REST_FRAMEWORK`, `CORS` default config | `base.py` | Same structure, values may override |
| `DATABASES`, `CACHES` | `django_settings.py` | Connection details vary by env |
| `STATIC_ROOT`, `MEDIA_ROOT` | `django_settings.py` | Path varies by deploy target |
| `LOGGING` | `django_settings.py` + override in local/prod | Different formats per env |
| `DEBUG = True`, `ALLOWED_HOSTS = ["*"]` | `local.py` ONLY | Never in prod |
| Security headers, HTTPS settings | `production.py` ONLY | Not needed locally |
| `SECRET_KEY`, DB passwords | `env_vars.py` (read from env) | Never hardcoded |

---

## env_vars.py Pattern

Use typed loaders so missing required variables fail at startup, not at runtime:

```python
# config/settings/env_vars.py
import os
from typing import Optional


def get_env(key: str, default: Optional[str] = None, required: bool = False) -> str:
    value = os.environ.get(key, default)
    if required and value is None:
        raise EnvironmentError(f"Required env var '{key}' is not set.")
    return value  # type: ignore[return-value]


def get_bool_env(key: str, default: bool = False) -> bool:
    return get_env(key, str(default)).lower() in ("true", "1", "yes")


def get_int_env(key: str, default: int = 0) -> int:
    return int(get_env(key, str(default)))


def get_list_env(key: str, default: str = "") -> list[str]:
    return [v.strip() for v in get_env(key, default).split(",") if v.strip()]
```

Usage in settings:
```python
SECRET_KEY = get_env("SECRET_KEY", required=True)
DEBUG = get_bool_env("DEBUG", default=False)
DB_PORT = get_int_env("DB_PORT", default=5432)
ALLOWED_HOSTS = get_list_env("ALLOWED_HOSTS")
```

---

## Required Environment Variables

Copy this to your `.env.example`:

```bash
# Django core
DJANGO_ENV=local            # local | production
SECRET_KEY=change-me        # min 50 random chars
DEBUG=True                  # True for local, False for prod

# Database (PostgreSQL)
DB_NAME=myproject
DB_USER=myproject
DB_PASSWORD=secret
DB_HOST=127.0.0.1
DB_PORT=5432
DB_CONN_MAX_AGE=60          # persistent connections (seconds)

# Database (MySQL alternative — comment out Postgres above)
# DB_PORT=3306

# Redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379

# CORS & Hosts
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:3000

# Logging
LOG_LEVEL=DEBUG             # DEBUG for local, INFO for prod
```

---

## Secrets in Production

Never commit secrets. Use one of these approaches:

### Option A — Environment Variables (simplest)
Set vars in your deployment platform (Heroku, Railway, EC2 user-data, k8s secrets).

### Option B — AWS Secrets Manager
```python
# config/settings/secrets.py
import json
import boto3


def load_secrets(secret_name: str, region: str) -> dict:
    client = boto3.client("secretsmanager", region_name=region)
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response["SecretString"])
```

Call at the top of `production.py`:
```python
from config.settings.secrets import load_secrets
secrets = load_secrets(
    secret_name=get_env("SECRET_NAME", required=True),
    region=get_env("SECRET_REGION", required=True),
)
SECRET_KEY = secrets["SECRET_KEY"]
```

### Option C — GCP Secret Manager / HashiCorp Vault
Same pattern, different client library.

---

## Adding a New App to Settings

1. Add to `LOCAL_APPS` in `base.py`:
```python
LOCAL_APPS = [
    "apps.common",
    "apps.products",   # ← add here
]
```

2. Add URL prefix in `config/urls.py`:
```python
path("api/products/", include("apps.products.urls")),
```

Never add app-specific settings directly to `base.py`. If an app needs its own settings, create a dedicated section clearly labelled with a comment.

---

## Logging Configuration

**Local** (verbose, readable):
```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "root": {"handlers": ["console"], "level": "DEBUG"},
}
```

**Production** (JSON, for log aggregators like Datadog/CloudWatch):
```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "json": {
            "()": "pythonjsonlogger.jsonlogger.JsonFormatter",
            "format": "%(asctime)s %(levelname)s %(name)s %(message)s %(request_id)s",
        }
    },
    "handlers": {"console": {"class": "logging.StreamHandler", "formatter": "json"}},
    "root": {"handlers": ["console"], "level": "INFO"},
    "loggers": {
        "django.db.backends": {"level": "WARNING"},  # silence SQL in prod
    },
}
```

Use the logger in code:
```python
import logging
logger = logging.getLogger(__name__)

logger.info("Product created", extra={"product_id": product.id})
logger.error("Payment failed", extra={"order_id": order_id, "error": str(e)})
```
