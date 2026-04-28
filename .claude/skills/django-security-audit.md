---
name: django-security-audit
description: Audit a Django/DRF project against OWASP top 10 and Django security best practices, producing a prioritised findings report
type: prompt
triggers:
  - security audit
  - check security
  - audit security
  - security review
  - OWASP check
  - find vulnerabilities
---

# Skill: Django Security Audit

Audit the codebase against Django security best practices and OWASP Top 10.

## How to Invoke

Say any of:
- "security audit"
- "check security of the orders app"
- "run OWASP audit before we deploy"

## What This Skill Does

### Check 1 — Settings Security

Read `config/settings/production.py` and verify:

| Setting | Required Value | Risk if Missing |
|---------|---------------|----------------|
| `DEBUG` | `False` | Exposes stack traces to users |
| `SECRET_KEY` | From env, not hardcoded | Key compromise |
| `ALLOWED_HOSTS` | Specific domains, not `["*"]` | Host header injection |
| `SECURE_SSL_REDIRECT` | `True` | Plaintext traffic |
| `SECURE_HSTS_SECONDS` | `>= 31536000` | HTTPS downgrade |
| `SESSION_COOKIE_SECURE` | `True` | Session hijack over HTTP |
| `CSRF_COOKIE_SECURE` | `True` | CSRF over HTTP |
| `X_FRAME_OPTIONS` | `"DENY"` | Clickjacking |
| `SECURE_CONTENT_TYPE_NOSNIFF` | `True` | MIME sniffing |

---

### Check 2 — Authentication & Authorisation

Scan view files for:
- [ ] Views with no `permission_classes` set — may be accidentally public
- [ ] `AllowAny` used on non-public endpoints
- [ ] Missing CSRF protection on session-authenticated views
- [ ] JWT `exp` claim validated (`PyJWT` raises `ExpiredSignatureError`)
- [ ] Password stored as plaintext (search for `password =` assignments without `make_password`)

---

### Check 3 — Injection Vulnerabilities

**SQL Injection:**
```python
# BAD — raw SQL with string interpolation
cursor.execute(f"SELECT * FROM orders WHERE id = {user_input}")

# GOOD — parameterised query
cursor.execute("SELECT * FROM orders WHERE id = %s", [user_input])
```

Scan for: `cursor.execute(f"`, `cursor.execute("...%` (non-parameterised), `.raw(f"`.

**Command Injection:**
Scan for: `os.system(`, `subprocess.call(`, `subprocess.run(` with user-controlled input.

---

### Check 4 — Sensitive Data Exposure

- [ ] Any `print()` logging passwords, tokens, or PII
- [ ] Serializers returning password fields, raw tokens, or internal IDs that shouldn't be public
- [ ] `SECRET_KEY`, AWS keys, or DB passwords in `.env` committed to git (check `.gitignore`)
- [ ] Exception responses leaking stack traces in production

---

### Check 5 — Rate Limiting

- [ ] Auth endpoints (`/login`, `/register`, `/reset-password`) have throttle classes
- [ ] Global `DEFAULT_THROTTLE_RATES` set in `REST_FRAMEWORK` settings
- [ ] No endpoint has `throttle_classes = []` unless intentional

---

### Check 6 — CORS

- [ ] `CORS_ALLOW_ALL_ORIGINS = True` not set in production settings
- [ ] `CORS_ALLOWED_ORIGINS` is a specific whitelist
- [ ] `CORS_ALLOW_CREDENTIALS = True` only if needed and origin is whitelisted

---

### Check 7 — File Upload (if applicable)

If the project handles file uploads:
- [ ] File type validated (not just extension)
- [ ] File size limited (`DATA_UPLOAD_MAX_MEMORY_SIZE`)
- [ ] Files stored outside web root or in object storage (not served directly)
- [ ] No executable file types accepted

---

### Check 8 — Dependencies

```bash
pip list --outdated
safety check  # if safety package is installed
```

Flag packages with known CVEs or that are more than 2 major versions behind.

---

### Check 9 — Secrets in Code

```bash
git log --all --oneline --no-walk | head -20
grep -r "password\s*=\s*['\"]" apps/
grep -r "SECRET\s*=\s*['\"]" apps/
grep -r "API_KEY\s*=\s*['\"]" apps/
```

---

## Output Format

```
## Security Audit Report
Date: <today>
Scope: <files/apps reviewed>

### CRITICAL (fix before deploy)
1. DEBUG=True in production settings
   File: config/settings/production.py
   Risk: Stack traces expose internal code to users
   Fix: Set DEBUG = False

2. CORS_ALLOW_ALL_ORIGINS = True in production
   File: config/settings/production.py
   Risk: Any origin can make authenticated requests
   Fix: Use CORS_ALLOWED_ORIGINS = ["https://yourapp.com"]

### HIGH
3. OrderView has no permission_classes
   File: apps/orders/views/order_view.py:12
   Risk: Endpoint is publicly accessible
   Fix: Add permission_classes = [IsAuthenticated]

### MEDIUM
4. Missing SECURE_HSTS_SECONDS
   Fix: Add SECURE_HSTS_SECONDS = 31536000

### LOW / INFORMATIONAL
5. pip packages outdated: Django 4.2.1 → 4.2.15 (security patches)

### Passed Checks
- SECRET_KEY loaded from environment ✓
- SESSION_COOKIE_SECURE = True ✓
- No SQL injection patterns found ✓
- ALLOWED_HOSTS restricted ✓

### Summary
2 CRITICAL, 1 HIGH, 1 MEDIUM, 1 LOW
Resolve CRITICAL and HIGH before any production deployment.
```

After the report, ask: "Would you like me to fix the CRITICAL and HIGH issues automatically?"
