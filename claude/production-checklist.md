# Production Checklist

Run through this before every production deployment.

---

## Security Settings

- [ ] `DEBUG = False`
- [ ] `SECRET_KEY` loaded from environment (not committed to git)
- [ ] `ALLOWED_HOSTS` set to specific domains, not `["*"]`
- [ ] `CORS_ALLOWED_ORIGINS` is a whitelist of known frontends
- [ ] `CORS_ALLOW_ALL_ORIGINS = False` (not set to True)
- [ ] `SECURE_SSL_REDIRECT = True`
- [ ] `SECURE_HSTS_SECONDS >= 31536000`
- [ ] `SECURE_HSTS_INCLUDE_SUBDOMAINS = True`
- [ ] `SESSION_COOKIE_SECURE = True`
- [ ] `CSRF_COOKIE_SECURE = True`
- [ ] `X_FRAME_OPTIONS = "DENY"`
- [ ] `SECURE_CONTENT_TYPE_NOSNIFF = True`

**Quick check:**
```bash
python manage.py check --deploy
```
This command reports all failing security checks.

---

## Database

- [ ] `CONN_MAX_AGE` set (prevents a new connection per request)
- [ ] DB user has minimal permissions (not root/superuser)
- [ ] DB password is a long random string (not human-memorable)
- [ ] Read replica configured if read-heavy workload
- [ ] Daily backup scheduled and tested (restore tested, not just backup)
- [ ] Migrations applied to staging first and verified
- [ ] `python manage.py migrate --check` returns exit 0

---

## API & Views

- [ ] All views have explicit `permission_classes`
- [ ] No `AllowAny` on non-public endpoints
- [ ] Throttle rates set for auth endpoints (login, register, password reset)
- [ ] List endpoints use pagination — no unbounded queries
- [ ] `/api/health/` endpoint returns 200 with no auth required (for load balancer)

---

## Secrets & Environment

- [ ] No secrets in git history (`git log -S "password"` returns nothing)
- [ ] `.env` is in `.gitignore`
- [ ] Production env vars set in deployment platform / secrets manager
- [ ] `.env.example` is up to date with all required variables

---

## Code Quality

- [ ] `black --check apps/` passes
- [ ] `isort --check-only apps/` passes
- [ ] `pylint apps/` passes (or known exceptions documented)
- [ ] `mypy apps/` passes (or known stubs missing)
- [ ] All tests pass: `pytest tests/ -v`
- [ ] Coverage >= 80%: `pytest tests/ --cov=apps --cov-fail-under=80`

---

## Logging & Observability

- [ ] Logging set to JSON format in production
- [ ] Log level set to `INFO` (not `DEBUG`) in production
- [ ] No `print()` statements in production code path
- [ ] Error tracking configured (Sentry, Datadog, CloudWatch Logs, etc.)
- [ ] Health check endpoint returns 200 (used by load balancer and uptime monitors)
- [ ] Request ID propagated in logs (via `RequestIdMiddleware`)

---

## Dependencies

- [ ] `requirements/production.txt` pinned to exact versions (`==`)
- [ ] No dev-only packages in production requirements (pytest, black, etc.)
- [ ] No packages with known CVEs (`safety check` or `pip-audit`)
- [ ] All packages installed in a clean virtualenv (no leftover dev packages)

---

## Deployment Process

- [ ] Docker image built from a clean state (no local file mounts in prod)
- [ ] Multi-stage Dockerfile — build stage separate from runtime stage
- [ ] Non-root user in Docker container
- [ ] Static files collected: `python manage.py collectstatic --noinput`
- [ ] Migrations run as a separate step before traffic is routed to new containers
- [ ] Zero-downtime deploy: health check passes before old containers are killed
- [ ] Rollback plan documented: which migration to revert, which image to roll back to

---

## After Deployment

- [ ] `/api/health/` returns 200
- [ ] Key user flows tested manually (login, main feature, etc.)
- [ ] Error rate in monitoring is baseline (not elevated)
- [ ] Response times baseline (no new slow endpoints)
- [ ] No unexpected errors in logs in first 10 minutes
