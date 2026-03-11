# Entity Templates

Code templates for each component when adding a new business entity. Replace `{Entity}` with the entity name (e.g., `User`), `{entity}` with lowercase (e.g., `user`), and `{entities}` with plural lowercase (e.g., `users`).

## Table of Contents

1. [Domain Entity](#1-domain-entity)
2. [Driven Port (Repository)](#2-driven-port-repository)
3. [Driving Ports (API + Service)](#3-driving-ports)
4. [Service](#4-service)
5. [API Adapter](#5-api-adapter)
6. [API Mapper](#6-api-mapper)
7. [Request/Response DTOs](#7-requestresponse-dtos)
8. [DB Adapter (Repository)](#8-db-adapter)
9. [DB Mapper](#9-db-mapper)
10. [Django ORM Model (DBO)](#10-django-orm-model-dbo)
11. [Django Admin](#11-django-admin)
12. [DI Registration](#12-di-registration)
13. [FastAPI Router Registration](#13-fastapi-router-registration)
14. [Django App Registration](#14-django-app-registration)

---

## 1. Domain Entity

**File:** `domain/entities/{entity}/{entity}.py`

```python
from pydantic import BaseModel
from typing import Optional


class {Entity}(BaseModel):
    """Domain entity representing a {entity}."""
    id: Optional[int] = None
    name: str
    # Add business attributes here

    # Add business methods here if needed
```

Also create `domain/entities/{entity}/__init__.py`.

---

## 2. Driven Port (Repository)

**File:** `application/ports/driven/db/{entity}/repository_port.py`

```python
from abc import ABC, abstractmethod
from typing import List, Optional

from domain.entities.{entity}.{entity} import {Entity}


class {Entity}DBRepositoryPort(ABC):

    @abstractmethod
    async def get_{entity}(self, uid: str) -> {Entity}:
        pass

    @abstractmethod
    async def list_{entities}(self) -> List[{Entity}]:
        pass

    @abstractmethod
    async def create_{entity}(self, {entity}: {Entity}) -> {Entity}:
        pass

    @abstractmethod
    async def update_{entity}(self, {entity}: {Entity}) -> {Entity}:
        pass

    @abstractmethod
    async def delete_{entity}(self, uid: str) -> None:
        pass
```

Also create `__init__.py` files for the port directory chain.

---

## 3. Driving Ports

**File:** `application/ports/driving/{entity}/api_port.py`

```python
from abc import ABC, abstractmethod
from typing import List

from commons_package.commons.request import Request

from application.ports.driving.{entity}.service_port import {Entity}ServicePort
from driving.api.{entity}.models.responses import {Entity}Response


class {Entity}APIPort(ABC):

    @abstractmethod
    async def get_{entity}(self, request: Request, uid: str,
                           service: {Entity}ServicePort) -> {Entity}Response:
        pass

    @abstractmethod
    async def list_{entities}(self, request: Request,
                              service: {Entity}ServicePort) -> List[{Entity}Response]:
        pass
```

**File:** `application/ports/driving/{entity}/service_port.py`

```python
from abc import ABC, abstractmethod
from typing import List

from domain.entities.{entity}.{entity} import {Entity}


class {Entity}ServicePort(ABC):

    @abstractmethod
    async def get_{entity}(self, uid: str) -> {Entity}:
        pass

    @abstractmethod
    async def list_{entities}(self) -> List[{Entity}]:
        pass

    @abstractmethod
    async def create_{entity}(self, {entity}: {Entity}) -> {Entity}:
        pass

    @abstractmethod
    async def update_{entity}(self, {entity}: {Entity}) -> {Entity}:
        pass

    @abstractmethod
    async def delete_{entity}(self, uid: str) -> None:
        pass
```

---

## 4. Service

**File:** `application/services/{entity}/service.py`

```python
from typing import List

from application.ports.driving.{entity}.service_port import {Entity}ServicePort
from application.ports.driven.db.{entity}.repository_port import {Entity}DBRepositoryPort
from domain.entities.{entity}.{entity} import {Entity}


class {Entity}Service({Entity}ServicePort):
    def __init__(self, db_repository: {Entity}DBRepositoryPort):
        self.db_repository = db_repository

    async def get_{entity}(self, uid: str) -> {Entity}:
        return await self.db_repository.get_{entity}(uid)

    async def list_{entities}(self) -> List[{Entity}]:
        return await self.db_repository.list_{entities}()

    async def create_{entity}(self, {entity}: {Entity}) -> {Entity}:
        return await self.db_repository.create_{entity}({entity})

    async def update_{entity}(self, {entity}: {Entity}) -> {Entity}:
        return await self.db_repository.update_{entity}({entity})

    async def delete_{entity}(self, uid: str) -> None:
        return await self.db_repository.delete_{entity}(uid)
```

Also create `application/services/{entity}/__init__.py`.

---

## 5. API Adapter

**File:** `driving/api/{entity}/adapter.py`

```python
from typing import List

from fastapi import APIRouter, Depends

from commons_package.commons.request import Request
from commons_package.commons.decorators import exception_handler, is_authenticated__ms
from commons_package.commons.fastapi_utils import get, post, put, delete, register_routes

from application.ports.driving.{entity}.api_port import {Entity}APIPort
from application.ports.driving.{entity}.service_port import {Entity}ServicePort
from application.di.dependencies import get_{entity}_service
from driving.api.{entity}.mapper import {Entity}APIMapper
from driving.api.{entity}.models.requests import Create{Entity}Request, Update{Entity}Request
from driving.api.{entity}.models.responses import {Entity}Response


class {Entity}APIAdapter({Entity}APIPort):
    def __init__(self):
        self.router = APIRouter(prefix="/{entities}", tags=["{entities}"])
        self.mapper = {Entity}APIMapper()
        register_routes(self)

    @get(
        "/{{uid}}",
        response_model={Entity}Response,
        openapi_extra={{"x-readme": {{"code-samples": [{{"language": "python", "name": "Get {Entity}"}}]}}}},
    )
    @exception_handler
    @is_authenticated__ms
    async def get_{entity}(
        self,
        request: Request,
        uid: str,
        service: {Entity}ServicePort = Depends(get_{entity}_service),
    ) -> {Entity}Response:
        entity = await service.get_{entity}(uid)
        return self.mapper.entity_to_response(entity)

    @get(
        "/",
        response_model=List[{Entity}Response],
        openapi_extra={{"x-readme": {{"code-samples": [{{"language": "python", "name": "List {Entity}"}}]}}}},
    )
    @exception_handler
    @is_authenticated__ms
    async def list_{entities}(
        self,
        request: Request,
        service: {Entity}ServicePort = Depends(get_{entity}_service),
    ) -> List[{Entity}Response]:
        entities = await service.list_{entities}()
        return [self.mapper.entity_to_response(e) for e in entities]

    @post(
        "/",
        response_model={Entity}Response,
        status_code=201,
    )
    @exception_handler
    @is_authenticated__ms
    async def create_{entity}(
        self,
        request: Request,
        data: Create{Entity}Request,
        service: {Entity}ServicePort = Depends(get_{entity}_service),
    ) -> {Entity}Response:
        entity = await service.create_{entity}(self.mapper.request_to_entity(data))
        return self.mapper.entity_to_response(entity)
```

Also create `driving/api/{entity}/__init__.py` and `driving/api/{entity}/models/__init__.py`.

---

## 6. API Mapper

**File:** `driving/api/{entity}/mapper.py`

```python
from domain.entities.{entity}.{entity} import {Entity}
from driving.api.{entity}.models.requests import Create{Entity}Request
from driving.api.{entity}.models.responses import {Entity}Response


class {Entity}APIMapper:
    @staticmethod
    def entity_to_response(entity: {Entity}) -> {Entity}Response:
        return {Entity}Response(
            uid=entity.uid,
            name=entity.name,
            # Map remaining fields
        )

    @staticmethod
    def request_to_entity(request: Create{Entity}Request) -> {Entity}:
        return {Entity}(
            name=request.name,
            # Map remaining fields
        )
```

---

## 7. Request/Response DTOs

**File:** `driving/api/{entity}/models/requests.py`

```python
from pydantic import BaseModel
from typing import Optional


class Create{Entity}Request(BaseModel):
    name: str
    # Add input fields


class Update{Entity}Request(BaseModel):
    name: Optional[str] = None
    # Add optional fields for partial update
```

**File:** `driving/api/{entity}/models/responses.py`

```python
from commons_package.commons.mappers import ToDictMixin
from typing import Optional


class {Entity}Response(ToDictMixin):
    uid: str
    name: str
    # Add output fields
```

---

## 8. DB Adapter

**File:** `driven/db/{entity}/adapter.py`

```python
from typing import List

from django.core.exceptions import ObjectDoesNotExist

from application.ports.driven.db.{entity}.repository_port import {Entity}DBRepositoryPort
from domain.entities.{entity}.{entity} import {Entity}
from driven.db.{entity}.mapper import {Entity}DBMapper
from driven.db.{entity}.models import {Entity}DBO


class {Entity}DBRepositoryAdapter({Entity}DBRepositoryPort):

    async def get_{entity}(self, uid: str) -> {Entity}:
        qs = {Entity}DBO.objects.filter(uid=uid, active=True)
        if not await qs.aexists():
            raise ObjectDoesNotExist(f"{Entity} with uid {{uid}} does not exist.")
        dbo = await qs.afirst()
        return {Entity}DBMapper.from_model_to_entity(dbo)

    async def list_{entities}(self) -> List[{Entity}]:
        entities = []
        async for dbo in {Entity}DBO.objects.filter(active=True):
            entities.append({Entity}DBMapper.from_model_to_entity(dbo))
        return entities

    async def create_{entity}(self, {entity}: {Entity}) -> {Entity}:
        dbo = {Entity}DBMapper.from_entity_to_model({entity})
        await dbo.asave()
        return {Entity}DBMapper.from_model_to_entity(dbo)

    async def update_{entity}(self, {entity}: {Entity}) -> {Entity}:
        qs = {Entity}DBO.objects.filter(uid={entity}.uid)
        if not await qs.aexists():
            raise ObjectDoesNotExist(f"{Entity} with uid {{{entity}.uid}} does not exist.")
        dbo = await qs.afirst()
        {Entity}DBMapper.update_model_from_entity(dbo, {entity})
        await dbo.asave()
        return {Entity}DBMapper.from_model_to_entity(dbo)

    async def delete_{entity}(self, uid: str) -> None:
        qs = {Entity}DBO.objects.filter(uid=uid)
        if not await qs.aexists():
            raise ObjectDoesNotExist(f"{Entity} with uid {{uid}} does not exist.")
        dbo = await qs.afirst()
        await dbo.adelete()
```

**CRITICAL:** All DB operations MUST use Django's native async ORM methods:
- `await qs.aexists()` not `qs.exists()`
- `await qs.afirst()` not `qs.first()`
- `await qs.aget()` not `qs.get()`
- `await dbo.asave()` not `dbo.save()`
- `await dbo.adelete()` not `dbo.delete()`
- `await Model.objects.acreate()` not `Model.objects.create()`
- `async for obj in qs:` for iteration

---

## 9. DB Mapper

**File:** `driven/db/{entity}/mapper.py`

```python
from domain.entities.{entity}.{entity} import {Entity}
from driven.db.{entity}.models import {Entity}DBO


class {Entity}DBMapper:
    @staticmethod
    def from_model_to_entity(dbo: {Entity}DBO) -> {Entity}:
        return {Entity}(
            id=dbo.id,
            uid=dbo.uid,
            name=dbo.name,
            # Map remaining fields
        )

    @staticmethod
    def from_entity_to_model({entity}: {Entity}) -> {Entity}DBO:
        return {Entity}DBO(
            name={entity}.name,
            # Map remaining fields (exclude id for creation)
        )

    @staticmethod
    def update_model_from_entity(dbo: {Entity}DBO, {entity}: {Entity}) -> None:
        dbo.name = {entity}.name
        # Update remaining fields
```

---

## 10. Django ORM Model (DBO)

**File:** `driven/db/{entity}/models.py`

```python
from django.db import models
from django_extensions.db.models import TimeStampedModel


class {Entity}DBO(TimeStampedModel):
    uid = models.CharField(max_length=100, unique=True)
    name = models.CharField(max_length=255)
    active = models.BooleanField(default=True)
    # Add database fields here

    def __str__(self):
        return f"{{self.uid}} - {{self.name}}"

    class Meta:
        verbose_name = "{Entity}"
        verbose_name_plural = "{Entities}"
        db_table = "{entity}_{entities}"
        ordering = ("-created",)
        indexes = [
            models.Index(fields=["uid"]),
        ]
```

Also create:
- `driven/db/{entity}/__init__.py`
- `driven/db/{entity}/apps.py`:

```python
from django.apps import AppConfig


class {Entity}Config(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "driven.db.{entity}"
    verbose_name = "{Entity}"
```

---

## 11. Django Admin

**File:** `driven/db/{entity}/admin.py`

```python
from django.contrib import admin

from driven.db.{entity}.models import {Entity}DBO


@admin.register({Entity}DBO)
class {Entity}DBOAdmin(admin.ModelAdmin):
    list_display = ("uid", "name", "active", "created")
    list_filter = ("active",)
    search_fields = ("uid", "name")
    readonly_fields = ("created",)
    ordering = ("-created",)
```

---

## 12. DI Registration

**File:** `application/di/service_manager.py` — Add to registries:

```python
# In __init__:
self.services = {
    # ... existing services ...
    "{entity}": {Entity}Service,
}
self.repositories = {
    # ... existing repositories ...
    "{entity}_db": {Entity}DBRepositoryAdapter,
}
```

**File:** `application/di/dependencies.py` — Add bridge function:

```python
from application.services.{entity}.service import {Entity}Service


def get_{entity}_service() -> {Entity}Service:
    return ServiceManager.get_service_manager().get_or_create_service(
        "{entity}", ["{entity}_db"]
    )
```

---

## 13. FastAPI Router Registration

**File:** `driving/api/fastapi_app.py` — Add to `create_fastapi_app()`:

```python
from driving.api.{entity}.adapter import {Entity}APIAdapter

# Inside create_fastapi_app():
{entity}_adapter = {Entity}APIAdapter()
app.include_router({entity}_adapter.router, prefix="/api")
```

---

## 14. Django App Registration

**File:** `config/settings/base.py` — Add to `OWN_APPS`:

```python
OWN_APPS = [
    # ... existing apps ...
    "driven.db.{entity}",
]
```

Then generate migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```
