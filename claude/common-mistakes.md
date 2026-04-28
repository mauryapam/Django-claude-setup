# Common Mistakes — Anti-Patterns and Fixes

A decision guide for the most frequent mistakes in Django/DRF projects.

---

## 1. ORM Calls in Views

**Wrong:**
```python
class OrderListView(APIView):
    def get(self, request: Request) -> Response:
        orders = Order.objects.filter(user=request.user).order_by("-created_at")  # ← ORM in view
        return success_response(data=OrderSerializer(orders, many=True).data)
```

**Right:**
```python
# In OrderQuery:
@staticmethod
def get_by_user(user_id: int) -> QuerySet:
    return Order.objects.filter(user_id=user_id).order_by("-created_at")

# In view:
class OrderListView(APIView):
    def get(self, request: Request) -> Response:
        service = OrderService()
        orders = service.query.get_by_user(request.user.id)
        return success_response(data=OrderSerializer(orders, many=True).data)
```

---

## 2. Business Logic in Serializers

**Wrong:**
```python
class OrderSerializer(serializers.ModelSerializer):
    def create(self, validated_data: dict) -> Order:
        # Business logic in serializer
        if validated_data["total"] > 10000:
            send_high_value_alert_email(validated_data)  # ← side effect in serializer
        order = Order.objects.create(**validated_data)
        return order
```

**Right:**
Serializers validate shape. Services handle business logic and side effects.
```python
# Serializer — validation only
class CreateOrderSerializer(serializers.Serializer):
    total = serializers.DecimalField(max_digits=10, decimal_places=2)
    # ...

# Service — business logic
class OrderService:
    def place_order(self, validated_data: dict) -> Order:
        order = self.query.create(**validated_data)
        if order.total > 10000:
            send_high_value_alert_email(order)
        return order
```

---

## 3. Wrong HTTP Status Codes

**Wrong:**
```python
# POST returns 200 — wrong
def post(self, request: Request) -> Response:
    ...
    return Response({"data": ...}, status=200)  # ← should be 201

# DELETE returns 200 with body — wrong
def delete(self, request: Request, pk: int) -> Response:
    ...
    return Response({"message": "deleted"})  # ← should be 204 with no body
```

**Right:**
```python
def post(self, request: Request) -> Response:
    ...
    return created_response(data=serializer.data)  # 201

def delete(self, request: Request, pk: int) -> Response:
    ...
    return no_content_response()  # 204
```

---

## 4. N+1 Queries

**Wrong:**
```python
class OrderQuery:
    @staticmethod
    def get_all() -> QuerySet:
        return Order.objects.all()  # ← no prefetch

# In serializer:
class OrderSerializer(serializers.ModelSerializer):
    customer_name = serializers.CharField(source="customer.name")  # ← extra query per row
```

**Right:**
```python
class OrderQuery:
    @staticmethod
    def get_all() -> QuerySet:
        return Order.objects.select_related("customer").prefetch_related("items").all()
```

**How to detect N+1:** Install `django-debug-toolbar` locally. If a list endpoint fires more than `PAGE_SIZE + 5` queries, you have an N+1.

---

## 5. Catching Exception Too Broadly

**Wrong:**
```python
try:
    result = external_api.call()
except Exception:  # ← hides bugs
    return success_response(data=None)
```

**Right:**
```python
import logging
logger = logging.getLogger(__name__)

try:
    result = external_api.call()
except requests.Timeout:
    raise APIError("External service timed out", "service_timeout", 503)
except requests.HTTPError as e:
    logger.error("External API error", extra={"status": e.response.status_code})
    raise APIError("External service error", "service_error", 502)
```

---

## 6. Hardcoded Values in Code

**Wrong:**
```python
PAYMENT_GATEWAY_URL = "https://api.payment.com/v2"  # ← hardcoded
MAX_RETRIES = 3  # ← magic number
```

**Right:**
```python
# In env_vars.py:
PAYMENT_GATEWAY_URL = get_env("PAYMENT_GATEWAY_URL", required=True)
MAX_RETRIES = get_int_env("PAYMENT_MAX_RETRIES", default=3)
```

---

## 7. All Migrations in Feature App Directories

**Wrong:**
```
apps/
  products/
    migrations/    ← wrong — each app managing its own migrations
      0001_initial.py
  orders/
    migrations/    ← wrong
      0001_initial.py
```

**Right:**
```
apps/
  common/
    migrations/    ← all migrations here, one history
      0001_initial.py
      0002_add_product.py
      0003_add_order.py
  products/       ← no migrations/ dir
  orders/         ← no migrations/ dir
```

---

## 8. Missing Type Hints

**Wrong:**
```python
def create_product(name, price, category_id):
    return ProductQuery.create(name=name, price=price, category_id=category_id)
```

**Right:**
```python
def create_product(self, name: str, price: float, category_id: int) -> Product:
    return self.query.create(name=name, price=price, category_id=category_id)
```

Run `mypy apps/` to catch violations.

---

## 9. Serializer `is_valid()` Without `raise_exception=True`

**Wrong:**
```python
serializer = CreateProductSerializer(data=request.data)
serializer.is_valid()  # ← errors silently ignored!
service.create(**serializer.validated_data)
```

**Right:**
```python
serializer = CreateProductSerializer(data=request.data)
serializer.is_valid(raise_exception=True)  # ← returns 400 automatically
service.create(**serializer.validated_data)
```

---

## 10. No Permission Classes on Views

**Wrong:**
```python
class ProductListView(APIView):
    # No permission_classes — relies on global default, which may change
    def get(self, request: Request) -> Response: ...
```

**Right:**
```python
class ProductListView(APIView):
    permission_classes = [IsAuthenticated]  # ← always explicit
    def get(self, request: Request) -> Response: ...

# Public endpoint:
class HealthCheckView(APIView):
    permission_classes = [AllowAny]  # ← intentionally explicit
    def get(self, request: Request) -> Response: ...
```

---

## Decision Tree: Where Does This Code Go?

```
New code to write?
  │
  ├─ Reads/writes DB → Query layer (model_queries/)
  │
  ├─ Business rule / calculation / orchestration → Service layer (services/)
  │
  ├─ HTTP input validation → Serializer (serializers/)
  │
  ├─ HTTP response shaping → Serializer (serializers/) or response helper
  │
  ├─ URL routing → urls.py
  │
  └─ HTTP request/response → View layer (views/)
       (calls serializer + service, nothing else)
```
