# API Patterns — DRF Conventions

---

## ViewSet vs APIView

| Use | When |
|-----|------|
| `APIView` | Custom logic, non-standard actions, fine-grained control |
| `ModelViewSet` | Simple CRUD with minimal customisation needed |
| `ReadOnlyModelViewSet` | List + Retrieve only |

**This project defaults to `APIView`** for explicit control. Use `ModelViewSet` only for pure CRUD with no business logic.

---

## Serializer Patterns

### Request vs Response Serializers

Keep them separate — request serializers validate input, response serializers shape output:

```python
# apps/products/serializers/product_serializer.py

class ProductSerializer(serializers.ModelSerializer):
    """Response — read-only, all fields the client needs."""
    category_name = serializers.CharField(source="category.name", read_only=True)

    class Meta:
        model = Product
        fields = ["id", "name", "price", "category_name", "created_at"]
        read_only_fields = ["id", "created_at"]


class CreateProductSerializer(serializers.Serializer):
    """Request — validates POST body only. No model binding."""
    name = serializers.CharField(max_length=255)
    price = serializers.DecimalField(max_digits=10, decimal_places=2)
    category_id = serializers.IntegerField()

    def validate_name(self, value: str) -> str:
        if not value.strip():
            raise serializers.ValidationError("Name cannot be blank.")
        return value.strip()

    def validate_price(self, value: float) -> float:
        if value <= 0:
            raise serializers.ValidationError("Price must be positive.")
        return value

    def validate(self, attrs: dict) -> dict:
        # Cross-field validation
        return attrs
```

### Field-Level vs Object-Level Validation

```python
# Field-level — validate_<field>()
def validate_email(self, value: str) -> str:
    if not value.endswith("@company.com"):
        raise serializers.ValidationError("Must use company email.")
    return value

# Object-level — validate() — for cross-field rules
def validate(self, attrs: dict) -> dict:
    if attrs["end_date"] < attrs["start_date"]:
        raise serializers.ValidationError("end_date must be after start_date.")
    return attrs
```

---

## Response Shape

Use consistent response helpers from `apps/common/utilities/response.py`:

```python
# Success list
return success_response(data={"results": [...], "count": 42})

# Success single object
return success_response(data=ProductSerializer(product).data)

# Created
return created_response(data=ProductSerializer(product).data)

# No content (DELETE)
return no_content_response()

# Error — raised from service layer as APIError, caught by custom_exception_handler
raise APIError(message="Product not found", code="not_found", status_code=404)
```

**Error response shape** (from `custom_exception_handler`):
```json
{
  "error": "Product not found",
  "code": "not_found"
}
```

---

## Pagination

Always paginate list endpoints. Configure globally:

```python
# config/settings/base.py
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
}
```

Custom paginator for cursor-based (more efficient for large datasets):
```python
# apps/common/utilities/pagination.py
from rest_framework.pagination import CursorPagination


class StandardCursorPagination(CursorPagination):
    page_size = 20
    ordering = "-created_at"
    cursor_query_param = "cursor"
```

Use in a view:
```python
class ProductListView(APIView):
    pagination_class = StandardCursorPagination

    def get(self, request: Request) -> Response:
        service = ProductService()
        qs = service.query.get_all_active()
        paginator = self.pagination_class()
        page = paginator.paginate_queryset(qs, request)
        return paginator.get_paginated_response(ProductSerializer(page, many=True).data)
```

---

## Throttling

Set globally and override per view:

```python
# config/settings/base.py
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "100/hour",
        "user": "1000/hour",
        "login": "10/minute",   # custom scope
    },
}
```

Stricter throttle on auth endpoints:
```python
class LoginScopeThrottle(ScopedRateThrottle):
    scope = "login"


class LoginView(APIView):
    throttle_classes = [LoginScopeThrottle]
    permission_classes = [AllowAny]
```

---

## Authentication

### JWT (stateless, recommended for APIs)
```python
# requirements/base.txt
PyJWT==2.*

# In views:
import jwt
from apps.common.exceptions.api_exceptions import APIError

def get_user_from_token(request: Request) -> User:
    token = request.headers.get("Authorization", "").removeprefix("Bearer ")
    try:
        payload = jwt.decode(token, settings.SECRET_KEY, algorithms=["HS256"])
    except jwt.ExpiredSignatureError:
        raise APIError("Token expired", "token_expired", 401)
    except jwt.InvalidTokenError:
        raise APIError("Invalid token", "invalid_token", 401)
    return User.objects.get(pk=payload["user_id"])
```

### DRF Token Auth (simpler, session-like)
```python
INSTALLED_APPS += ["rest_framework.authtoken"]
REST_FRAMEWORK["DEFAULT_AUTHENTICATION_CLASSES"] = ["rest_framework.authentication.TokenAuthentication"]
```

---

## Filtering and Search

Use `django-filter` for structured filtering:

```python
# apps/products/filters.py
import django_filters
from apps.common.models.product import Product


class ProductFilter(django_filters.FilterSet):
    min_price = django_filters.NumberFilter(field_name="price", lookup_expr="gte")
    max_price = django_filters.NumberFilter(field_name="price", lookup_expr="lte")
    category = django_filters.NumberFilter(field_name="category_id")

    class Meta:
        model = Product
        fields = ["category", "is_active"]
```

```python
# In view:
from django_filters.rest_framework import DjangoFilterBackend
from rest_framework.filters import SearchFilter, OrderingFilter

class ProductListView(APIView):
    filter_backends = [DjangoFilterBackend, SearchFilter, OrderingFilter]
    filterset_class = ProductFilter
    search_fields = ["name", "description"]
    ordering_fields = ["price", "created_at"]
```

---

## Status Code Reference

| Action | Success Code | Notes |
|--------|-------------|-------|
| GET list | 200 | |
| GET detail | 200 | 404 if not found |
| POST create | **201** | Never 200 for creation |
| PUT/PATCH update | 200 | |
| DELETE | **204** | No body |
| Validation error | 400 | |
| Unauthorised | 401 | No/invalid auth token |
| Forbidden | 403 | Valid auth, insufficient permission |
| Not Found | 404 | |
| Rate limited | 429 | |
| Server error | 500 | Never expose to client in prod |
