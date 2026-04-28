---
name: write-tests
description: Generate a comprehensive pytest test suite for a Django/DRF module, covering views, services, and query layer with proper mocking at layer boundaries
type: prompt
triggers:
  - write tests
  - add tests
  - add test coverage
  - generate tests
  - create test suite
  - test this
---

# Skill: Write Tests

Generate a comprehensive test suite for an existing Django/DRF module.

## How to Invoke

Say any of:
- "write tests for ProductService"
- "add test coverage for the orders app"
- "generate tests for apps/orders/views/order_view.py"

## What This Skill Does

### 1. Read the Module

Before writing tests, Claude reads the target file(s) to understand:
- All public methods/functions
- Their parameters and return types
- Side effects (DB writes, cache calls, external API calls)
- Which exceptions are raised and when

### 2. Test Each Layer Independently

#### View Tests (integration-style, mock the service)
```python
import pytest
from unittest.mock import patch, MagicMock
from django.urls import reverse
from rest_framework.test import APIClient


@pytest.mark.django_db
class TestProductListView:
    def setup_method(self) -> None:
        self.client = APIClient()

    @patch("apps.products.views.product_view.ProductService")
    def test_list_returns_200_with_data(self, mock_service_class: MagicMock) -> None:
        mock_service = mock_service_class.return_value
        mock_service.list_all.return_value = []
        response = self.client.get(reverse("product_list"))
        assert response.status_code == 200
        assert response.data["data"] == []

    @patch("apps.products.views.product_view.ProductService")
    def test_create_returns_201(self, mock_service_class: MagicMock) -> None:
        mock_service = mock_service_class.return_value
        mock_service.create.return_value = MagicMock(id=1, name="Test")
        payload = {"name": "Test Product"}
        response = self.client.post(reverse("product_list"), payload, format="json")
        assert response.status_code == 201

    def test_create_with_invalid_data_returns_400(self) -> None:
        response = self.client.post(reverse("product_list"), {}, format="json")
        assert response.status_code == 400
```

#### Service Tests (unit, mock the query layer)
```python
import pytest
from unittest.mock import patch, MagicMock
from apps.common.services.product_service import ProductService
from apps.common.exceptions.api_exceptions import APIError


class TestProductService:
    @patch("apps.common.services.product_service.ProductQuery")
    def test_get_or_404_raises_when_not_found(self, mock_query_class: MagicMock) -> None:
        mock_query = mock_query_class.return_value
        mock_query.get_by_id.return_value = None
        service = ProductService()
        with pytest.raises(APIError) as exc:
            service.get_or_404(pk=999)
        assert exc.value.status_code == 404

    @patch("apps.common.services.product_service.ProductQuery")
    def test_create_calls_query_layer(self, mock_query_class: MagicMock) -> None:
        mock_query = mock_query_class.return_value
        mock_query.create.return_value = MagicMock(id=1)
        service = ProductService()
        result = service.create({"name": "Widget"})
        mock_query.create.assert_called_once_with(name="Widget")
```

#### Query Tests (real DB, use pytest-django fixtures)
```python
import pytest
from apps.common.models.product import Product
from apps.common.model_queries.product_query import ProductQuery


@pytest.mark.django_db
class TestProductQuery:
    def test_get_by_id_returns_instance(self) -> None:
        product = Product.objects.create(name="Widget")
        result = ProductQuery.get_by_id(pk=product.pk)
        assert result == product

    def test_get_by_id_returns_none_for_missing(self) -> None:
        result = ProductQuery.get_by_id(pk=99999)
        assert result is None

    def test_get_all_active_excludes_inactive(self) -> None:
        Product.objects.create(name="Active", is_active=True)
        Product.objects.create(name="Inactive", is_active=False)
        results = ProductQuery.get_all_active()
        assert results.count() == 1
        assert results.first().name == "Active"
```

### 3. Mocking Rules This Skill Enforces

| Testing | Mock at | Reason |
|---------|---------|--------|
| Views | Service layer | Test HTTP handling, not business logic |
| Services | Query layer | Test business logic, not ORM |
| Queries | Real DB (django_db) | Test actual SQL behaviour |

Never mock the ORM in query tests — use `@pytest.mark.django_db`.

### 4. Coverage Cases Per Method

For each public method, generate:
1. **Happy path** — correct input → expected output
2. **Edge case** — empty list, zero, None input
3. **Error case** — invalid input → exception raised
4. **Auth case** (for views) — unauthenticated → 401/403

### 5. conftest.py Fixtures

If the project has no `conftest.py`, create one with common fixtures:

```python
import pytest
from rest_framework.test import APIClient


@pytest.fixture
def api_client() -> APIClient:
    return APIClient()


@pytest.fixture
def authenticated_client(api_client: APIClient, django_user_model) -> APIClient:  # type: ignore[no-untyped-def]
    user = django_user_model.objects.create_user(username="testuser", password="testpass")
    api_client.force_authenticate(user=user)
    return api_client
```

## Output

After generating tests, run them:
```bash
pytest <test-file> -v
```

Report results and coverage. If any tests fail, fix them before reporting done.
