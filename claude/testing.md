# Testing Guide

---

## Directory Structure

Mirror the app structure under `tests/`:

```
tests/
├── conftest.py               # Shared fixtures (APIClient, authenticated user, etc.)
├── products/
│   ├── __init__.py
│   ├── test_product_views.py
│   ├── test_product_service.py
│   └── test_product_query.py
└── orders/
    ├── __init__.py
    └── test_order_views.py
```

---

## Configuration (pyproject.toml)

```toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings"
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = "--strict-markers -v"

[tool.coverage.run]
source = ["apps"]
omit = ["*/migrations/*", "*/tests/*", "*/admin.py"]

[tool.coverage.report]
fail_under = 80
```

---

## Mocking Rules — Critical

| Test Target | What to Mock | What to Use Real |
|-------------|-------------|-----------------|
| View | Service class | DRF test client, URL routing |
| Service | Query class | Business logic, exception raising |
| Query | Nothing | Real DB (`@pytest.mark.django_db`) |

**Never** mock the ORM (`Model.objects`) in query tests — those tests exist to verify the SQL works.

---

## View Tests

```python
# tests/products/test_product_views.py
import pytest
from unittest.mock import patch, MagicMock
from django.urls import reverse
from rest_framework.test import APIClient
from rest_framework import status


@pytest.mark.django_db
class TestProductListView:
    def setup_method(self) -> None:
        self.client = APIClient()

    @patch("apps.products.views.product_view.ProductService")
    def test_list_returns_200(self, mock_svc: MagicMock) -> None:
        mock_svc.return_value.query.get_all_active.return_value = []
        response = self.client.get(reverse("product_list"))
        assert response.status_code == status.HTTP_200_OK
        assert response.data["data"] == []

    @patch("apps.products.views.product_view.ProductService")
    def test_create_returns_201(self, mock_svc: MagicMock) -> None:
        mock_svc.return_value.create_product.return_value = MagicMock(id=1, name="Widget")
        payload = {"name": "Widget", "price": "9.99", "category_id": 1}
        response = self.client.post(reverse("product_list"), payload, format="json")
        assert response.status_code == status.HTTP_201_CREATED

    def test_create_with_empty_body_returns_400(self) -> None:
        response = self.client.post(reverse("product_list"), {}, format="json")
        assert response.status_code == status.HTTP_400_BAD_REQUEST

    def test_unauthenticated_returns_401(self) -> None:
        # Remove any forced auth
        self.client.force_authenticate(user=None)
        response = self.client.get(reverse("product_list"))
        assert response.status_code == status.HTTP_401_UNAUTHORIZED
```

---

## Service Tests

```python
# tests/products/test_product_service.py
import pytest
from unittest.mock import patch, MagicMock
from apps.common.services.product_service import ProductService
from apps.common.exceptions.api_exceptions import APIError


class TestProductService:
    @patch("apps.common.services.product_service.ProductQuery")
    def test_get_or_404_raises_when_not_found(self, mock_query_cls: MagicMock) -> None:
        mock_query_cls.return_value.get_by_id.return_value = None
        service = ProductService()
        with pytest.raises(APIError) as exc_info:
            service.get_or_404(pk=999)
        assert exc_info.value.status_code == 404
        assert exc_info.value.code == "not_found"

    @patch("apps.common.services.product_service.ProductQuery")
    def test_create_raises_on_invalid_price(self, mock_query_cls: MagicMock) -> None:
        service = ProductService()
        with pytest.raises(APIError) as exc_info:
            service.create_product(name="Widget", price=-1.0, category_id=1)
        assert exc_info.value.status_code == 400

    @patch("apps.common.services.product_service.ProductQuery")
    def test_create_calls_query_with_correct_args(self, mock_query_cls: MagicMock) -> None:
        mock_query = mock_query_cls.return_value
        mock_query.create.return_value = MagicMock(id=1)
        service = ProductService()
        service.create_product(name="Widget", price=9.99, category_id=1)
        mock_query.create.assert_called_once_with(name="Widget", price=9.99, category_id=1)
```

---

## Query Tests

```python
# tests/products/test_product_query.py
import pytest
from apps.common.models.product import Product
from apps.common.model_queries.product_query import ProductQuery


@pytest.mark.django_db
class TestProductQuery:
    def test_get_by_id_returns_correct_instance(self) -> None:
        product = Product.objects.create(name="Widget", price=9.99)
        result = ProductQuery.get_by_id(pk=product.pk)
        assert result is not None
        assert result.pk == product.pk

    def test_get_by_id_returns_none_for_missing(self) -> None:
        result = ProductQuery.get_by_id(pk=999999)
        assert result is None

    def test_get_all_active_excludes_inactive(self) -> None:
        Product.objects.create(name="Active", price=1.0, is_active=True)
        Product.objects.create(name="Inactive", price=1.0, is_active=False)
        qs = ProductQuery.get_all_active()
        names = list(qs.values_list("name", flat=True))
        assert "Active" in names
        assert "Inactive" not in names
```

---

## conftest.py — Shared Fixtures

```python
# tests/conftest.py
import pytest
from rest_framework.test import APIClient
from django.contrib.auth import get_user_model

User = get_user_model()


@pytest.fixture
def api_client() -> APIClient:
    return APIClient()


@pytest.fixture
def user(db):  # type: ignore[no-untyped-def]
    return User.objects.create_user(username="testuser", password="testpass123", email="test@example.com")


@pytest.fixture
def authenticated_client(api_client: APIClient, user: User) -> APIClient:
    api_client.force_authenticate(user=user)
    return api_client
```

---

## Running Tests

```bash
# All tests
make test

# Specific app
pytest tests/products/ -v

# Single file
pytest tests/products/test_product_views.py -v

# With coverage HTML report
pytest tests/ --cov=apps --cov-report=html
open htmlcov/index.html

# Stop on first failure
pytest tests/ -x
```

---

## Coverage Target

- **Minimum:** 80% overall
- **Views:** 90%+ (most edge cases are at this layer)
- **Services:** 90%+ (business logic should be fully tested)
- **Queries:** 70%+ (real DB tests are slower, test the critical paths)
- **Migrations:** Exclude from coverage (no logic)
