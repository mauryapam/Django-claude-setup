# /run-tests — Run Tests with Coverage Report

Run the test suite and display a coverage report.

## Usage

```
/run-tests [path]
```

Examples:
- `/run-tests` — run all tests
- `/run-tests tests/orders/` — run tests for a specific app
- `/run-tests tests/orders/test_order_views.py` — run a single file

---

## Instructions for Claude

### Step 1 — Run Tests

If a path is provided:
```bash
pytest <path> --cov=apps --cov-report=term-missing -v
```

If no path:
```bash
pytest tests/ --cov=apps --cov-report=term-missing -v
```

---

### Step 2 — Parse Results

Report a summary:
```
## Test Results

Total:   42 tests
Passed:  40 ✓
Failed:  2 ✗
Skipped: 0

Coverage: 78% (target: 80%)

### Failures

1. tests/orders/test_order_views.py::TestOrderViews::test_create_returns_201
   AssertionError: assert 200 == 201
   → View returns 200 but should return 201 for POST

2. tests/common/test_product_service.py::TestProductService::test_get_or_404
   APIError not raised when product missing
```

---

### Step 3 — Coverage Gaps

If coverage is below 80%, identify the lowest-coverage files:
```
Low coverage files:
  apps/orders/views/order_view.py     42%  (missing lines 45-67)
  apps/common/services/order_service.py  55%  (missing lines 23-31)
```

---

### Step 4 — Offer to Fix

If there are failures, ask:
> "Would you like me to investigate and fix the failing tests?"

If coverage is low, ask:
> "Would you like me to add tests for the uncovered lines?"
