# Architecture — 3-Layer Pattern

All code in this project follows a strict 3-layer separation. Every line of code belongs in exactly one layer. Never mix concerns across layers.

---

## The Three Layers

### Layer 1 — Query / Repository
**Location:** `apps/common/model_queries/`
**Responsibility:** Raw ORM operations only

```python
# apps/common/model_queries/product_query.py
from typing import Optional
from django.db.models import QuerySet
from apps.common.models.product import Product


class ProductQuery:
    @staticmethod
    def get_by_id(pk: int) -> Optional[Product]:
        return Product.objects.filter(pk=pk, is_active=True).first()

    @staticmethod
    def get_all_active() -> QuerySet:
        return Product.objects.filter(is_active=True).select_related("category").order_by("-created_at")

    @staticmethod
    def create(name: str, price: float, category_id: int) -> Product:
        return Product.objects.create(name=name, price=price, category_id=category_id)

    @staticmethod
    def update(instance: Product, **kwargs: object) -> Product:
        for key, value in kwargs.items():
            setattr(instance, key, value)
        instance.save(update_fields=list(kwargs.keys()) + ["updated_at"])
        return instance
```

**Rules:**
- Returns: QuerySet, model instance, or Python primitive (str, int, bool)
- No `if/else` business decisions
- No imports from views or services
- Always use `select_related`/`prefetch_related` when traversing relations

---

### Layer 2 — Service / Business Logic
**Location:** `apps/common/services/`
**Responsibility:** Business rules, orchestration, side effects

```python
# apps/common/services/product_service.py
from typing import Any
from apps.common.model_queries.product_query import ProductQuery
from apps.common.exceptions.api_exceptions import APIError


class ProductService:
    def __init__(self) -> None:
        self.query = ProductQuery()

    def get_or_404(self, pk: int) -> Any:
        product = self.query.get_by_id(pk)
        if not product:
            raise APIError(message="Product not found", code="not_found", status_code=404)
        return product

    def create_product(self, name: str, price: float, category_id: int) -> Any:
        if price <= 0:
            raise APIError(message="Price must be positive", code="invalid_price", status_code=400)
        return self.query.create(name=name, price=price, category_id=category_id)

    def deactivate_product(self, pk: int) -> None:
        product = self.get_or_404(pk)
        self.query.update(product, is_active=False)
        # could also fire a Kafka event, invalidate cache, send email here
```

**Rules:**
- No `from rest_framework import ...` imports
- No `request`, `Response`, or HTTP status codes
- Raises `APIError` (never `Http404`, `ValidationError`, or raw `Exception`)
- Can call: query layer, cache, external APIs, message queues
- One class per domain entity

---

### Layer 3 — View / Presentation
**Location:** `apps/<app>/views/`
**Responsibility:** HTTP request/response handling only

```python
# apps/products/views/product_view.py
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework.request import Request
from rest_framework.permissions import IsAuthenticated

from apps.common.services.product_service import ProductService
from apps.products.serializers.product_serializer import ProductSerializer, CreateProductSerializer
from apps.common.utilities.response import success_response, created_response, no_content_response


class ProductListView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request: Request) -> Response:
        service = ProductService()
        products = service.query.get_all_active()
        return success_response(data=ProductSerializer(products, many=True).data)

    def post(self, request: Request) -> Response:
        serializer = CreateProductSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        service = ProductService()
        product = service.create_product(**serializer.validated_data)
        return created_response(data=ProductSerializer(product).data)


class ProductDetailView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request: Request, pk: int) -> Response:
        service = ProductService()
        product = service.get_or_404(pk)
        return success_response(data=ProductSerializer(product).data)

    def delete(self, request: Request, pk: int) -> Response:
        service = ProductService()
        service.deactivate_product(pk)
        return no_content_response()
```

**Rules:**
- No ORM calls (`Model.objects.*`)
- No business logic (no `if price > 0` type conditions)
- Always call `serializer.is_valid(raise_exception=True)` — never just `is_valid()`
- Always declare `permission_classes` explicitly on every view
- Use `success_response()`, `created_response()`, `no_content_response()` helpers

---

## Where Does This Code Go? — Decision Tree

```
Is it reading or writing to the database?
  YES → Query layer  (apps/common/model_queries/)

Is it a business rule (validation, calculation, orchestration)?
  YES → Service layer  (apps/common/services/)

Is it handling an HTTP request or returning a Response?
  YES → View layer  (apps/<app>/views/)

Is it validating the shape/type of request input?
  YES → Serializer  (apps/<app>/serializers/)

Is it shared across multiple apps?
  YES → apps/common/

Is it a reusable HTTP middleware concern (request ID, auth headers)?
  YES → apps/common/middleware/
```

---

## Models and Migrations

- Models live in `apps/common/models/<domain>.py` — always in `common`, never in feature apps
- All migrations in `apps/common/migrations/` — one centralized migration history
- Feature apps (`apps/orders/`, `apps/products/`) never have their own `migrations/` directory

---

## File Naming Conventions

| Layer | File | Class |
|-------|------|-------|
| Model | `apps/common/models/product.py` | `Product` |
| Query | `apps/common/model_queries/product_query.py` | `ProductQuery` |
| Service | `apps/common/services/product_service.py` | `ProductService` |
| Serializer | `apps/products/serializers/product_serializer.py` | `ProductSerializer`, `CreateProductSerializer` |
| View | `apps/products/views/product_view.py` | `ProductListView`, `ProductDetailView` |
| URL | `apps/products/urls.py` | — |
| Test | `tests/products/test_product_views.py` | `TestProductListView` |
