# /api-feature — Add a Complete CRUD Feature

Build a full feature end-to-end: model → query → service → serializer → view → url → test.

## Usage

```
/api-feature <feature-description>
```

Example: `/api-feature product catalog with CRUD`

---

## Instructions for Claude

### Step 1 — Gather Requirements

Ask these questions before writing any code:

1. **Domain name** — What is the main entity? (e.g. `Product`, `Order`, `Invoice`)
2. **App** — Which app does this belong to? (existing app or create new?)
3. **Fields** — List model fields with types (e.g. `name: str`, `price: Decimal`, `is_active: bool`)
4. **Endpoints needed** — LIST / RETRIEVE / CREATE / UPDATE / DELETE?
5. **Authentication** — Is auth required? (default: yes)
6. **Any relations** — ForeignKey to another model?

Wait for answers before proceeding.

---

### Step 2 — Create the Model

File: `apps/common/models/<domain>.py`

```python
from django.db import models


class <Domain>(models.Model):
    # Fields from user input
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        db_table = "<domain_snake>"
        ordering = ["-created_at"]

    def __str__(self) -> str:
        return f"<Domain> {self.pk}"
```

Export from `apps/common/models/__init__.py`.

---

### Step 3 — Create the Query Class

File: `apps/common/model_queries/<domain>_query.py`

```python
from typing import Optional
from apps.common.models.<domain> import <Domain>


class <Domain>Query:
    @staticmethod
    def get_by_id(pk: int) -> Optional[<Domain>]:
        return <Domain>.objects.filter(pk=pk).first()

    @staticmethod
    def get_all_active() -> models.QuerySet:
        return <Domain>.objects.filter(is_active=True).order_by("-created_at")

    @staticmethod
    def create(**kwargs: object) -> <Domain>:
        return <Domain>.objects.create(**kwargs)

    @staticmethod
    def update(instance: <Domain>, **kwargs: object) -> <Domain>:
        for key, value in kwargs.items():
            setattr(instance, key, value)
        instance.save(update_fields=list(kwargs.keys()) + ["updated_at"])
        return instance
```

---

### Step 4 — Create the Service Class

File: `apps/common/services/<domain>_service.py`

```python
from typing import Optional
from apps.common.model_queries.<domain>_query import <Domain>Query
from apps.common.exceptions.api_exceptions import APIError


class <Domain>Service:
    def __init__(self) -> None:
        self.query = <Domain>Query()

    def get_or_404(self, pk: int) -> object:
        instance = self.query.get_by_id(pk)
        if not instance:
            raise APIError(message="<Domain> not found", code="not_found", status_code=404)
        return instance

    def list_all(self) -> object:
        return self.query.get_all_active()

    def create(self, validated_data: dict) -> object:
        return self.query.create(**validated_data)

    def update(self, pk: int, validated_data: dict) -> object:
        instance = self.get_or_404(pk)
        return self.query.update(instance, **validated_data)

    def delete(self, pk: int) -> None:
        instance = self.get_or_404(pk)
        instance.delete()
```

---

### Step 5 — Create Serializers

File: `apps/<app>/serializers/<domain>_serializer.py`

```python
from rest_framework import serializers
from apps.common.models.<domain> import <Domain>


class <Domain>Serializer(serializers.ModelSerializer):
    class Meta:
        model = <Domain>
        fields = ["id", "created_at", "updated_at", ...]  # fill in fields
        read_only_fields = ["id", "created_at", "updated_at"]


class Create<Domain>Serializer(serializers.Serializer):
    # Request body validation
    name = serializers.CharField(max_length=255)
    # Add other fields

    def validate_name(self, value: str) -> str:
        if not value.strip():
            raise serializers.ValidationError("Name cannot be blank.")
        return value.strip()
```

---

### Step 6 — Create Views

File: `apps/<app>/views/<domain>_view.py`

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework.request import Request
from apps.common.services.<domain>_service import <Domain>Service
from apps.<app>.serializers.<domain>_serializer import <Domain>Serializer, Create<Domain>Serializer
from apps.common.utilities.response import success_response, created_response, no_content_response


class <Domain>ListView(APIView):
    def get(self, request: Request) -> Response:
        service = <Domain>Service()
        items = service.list_all()
        return success_response(data=<Domain>Serializer(items, many=True).data)

    def post(self, request: Request) -> Response:
        serializer = Create<Domain>Serializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        service = <Domain>Service()
        instance = service.create(serializer.validated_data)
        return created_response(data=<Domain>Serializer(instance).data)


class <Domain>DetailView(APIView):
    def get(self, request: Request, pk: int) -> Response:
        service = <Domain>Service()
        instance = service.get_or_404(pk)
        return success_response(data=<Domain>Serializer(instance).data)

    def put(self, request: Request, pk: int) -> Response:
        serializer = Create<Domain>Serializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        service = <Domain>Service()
        instance = service.update(pk, serializer.validated_data)
        return success_response(data=<Domain>Serializer(instance).data)

    def delete(self, request: Request, pk: int) -> Response:
        service = <Domain>Service()
        service.delete(pk)
        return no_content_response()
```

---

### Step 7 — Register URLs

Add to `apps/<app>/urls.py`:
```python
from apps.<app>.views.<domain>_view import <Domain>ListView, <Domain>DetailView

urlpatterns += [
    path("<domain-plural>/", <Domain>ListView.as_view(), name="<domain>_list"),
    path("<domain-plural>/<int:pk>/", <Domain>DetailView.as_view(), name="<domain>_detail"),
]
```

---

### Step 8 — Create Migration

```bash
make mm APP=common
```

Review the generated migration file before confirming.

---

### Step 9 — Create Tests

File: `tests/<app>/test_<domain>_views.py`

```python
import pytest
from django.urls import reverse
from rest_framework.test import APIClient


@pytest.mark.django_db
class Test<Domain>Views:
    def setup_method(self) -> None:
        self.client = APIClient()

    def test_list_returns_200(self) -> None:
        response = self.client.get(reverse("<domain>_list"))
        assert response.status_code == 200

    def test_create_returns_201(self) -> None:
        payload = {...}  # fill in valid payload
        response = self.client.post(reverse("<domain>_list"), payload, format="json")
        assert response.status_code == 201

    def test_get_nonexistent_returns_404(self) -> None:
        response = self.client.get(reverse("<domain>_detail", kwargs={"pk": 99999}))
        assert response.status_code == 404
```

---

### Step 10 — Report

Print a summary of every file created/modified and the API endpoints available.
