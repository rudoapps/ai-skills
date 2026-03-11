---
name: hexagonal-python
description: Hexagonal architecture (Ports & Adapters) for Python projects using FastAPI for driving (HTTP API) and Django for driven (ORM, admin, migrations). Use when adding new entities, creating ports, services, adapters, repositories, mappers, DTOs, or any component following hexagonal architecture patterns. Also use when refactoring code to follow hexagonal boundaries, reviewing architecture compliance, or setting up a new hexagonal project with Django + FastAPI.
---

# Hexagonal Python (Django + FastAPI)

Implement hexagonal architecture in Python using FastAPI for the driving side (HTTP API) and Django for the driven side (ORM, admin, migrations).

## Architecture Overview

```
Driving (FastAPI)  →  Application (Services + Ports)  →  Domain (Entities)
                                                          ↑
                                              Driven (Django ORM)  implements ports
```

**Dependency rule:** Dependencies point inward. Domain has zero external imports. Application defines ports (ABCs). Adapters implement ports.

## Workflow Decision Tree

1. **Adding a new entity** → Follow "Add New Entity" workflow below
2. **Adding an external integration** → Follow "Add Integration" workflow
3. **Modifying existing entity** → Read existing files first, maintain port contracts
4. **Architecture review** → Check constraints in "Architectural Rules"

## Add New Entity Workflow

Create files in this exact order. For code templates, see [references/entity-templates.md](references/entity-templates.md).

### Step 1: Domain Layer

Create `domain/entities/{entity}/{entity}.py`:
- Pydantic `BaseModel` with business attributes
- No framework imports (no Django, no FastAPI)
- Add business methods if needed

### Step 2: Application Layer — Ports

Create these port interfaces (all methods `async def`, all classes extend `ABC`):

| File | Class | Purpose |
|---|---|---|
| `application/ports/driven/db/{entity}/repository_port.py` | `{Entity}DBRepositoryPort` | DB operations contract |
| `application/ports/driving/{entity}/service_port.py` | `{Entity}ServicePort` | Business operations contract |
| `application/ports/driving/{entity}/api_port.py` | `{Entity}APIPort` | HTTP adapter contract |

### Step 3: Application Layer — Service

Create `application/services/{entity}/service.py`:
- Class `{Entity}Service` implements `{Entity}ServicePort`
- Constructor receives repository ports via injection
- All methods `async def`
- Pure orchestration — no DB or HTTP logic

### Step 4: Driving Side — API Adapter

Create these files under `driving/api/{entity}/`:

| File | Purpose |
|---|---|
| `adapter.py` | `{Entity}APIAdapter` implements `{Entity}APIPort`, defines FastAPI routes |
| `mapper.py` | `{Entity}APIMapper` with `entity_to_response()` and `request_to_entity()` |
| `models/requests.py` | Pydantic `BaseModel` DTOs for input validation |
| `models/responses.py` | `ToDictMixin` DTOs for output serialization |

Adapter pattern:
- `self.router = APIRouter(prefix="/{entities}", tags=["{entities}"])`
- Use `@get`, `@post`, `@put`, `@delete` decorators from `commons_package`
- Use `register_routes(self)` in `__init__`
- Inject service via `Depends(get_{entity}_service)`
- Apply `@exception_handler` and `@is_authenticated__ms` decorators

### Step 5: Driven Side — DB Adapter

Create these files under `driven/db/{entity}/`:

| File | Purpose |
|---|---|
| `models.py` | `{Entity}DBO(TimeStampedModel)` — Django ORM model |
| `adapter.py` | `{Entity}DBRepositoryAdapter` implements `{Entity}DBRepositoryPort` |
| `mapper.py` | `{Entity}DBMapper` with `from_model_to_entity()` and `from_entity_to_model()` |
| `admin.py` | Django admin registration with `@admin.register` |
| `apps.py` | Django `AppConfig` with `name = "driven.db.{entity}"` |

**CRITICAL — Async ORM mandate:** All DB operations MUST use Django's native async methods:

| Sync (FORBIDDEN) | Async (REQUIRED) |
|---|---|
| `qs.exists()` | `await qs.aexists()` |
| `qs.first()` | `await qs.afirst()` |
| `qs.get()` | `await qs.aget()` |
| `obj.save()` | `await obj.asave()` |
| `obj.delete()` | `await obj.adelete()` |
| `Model.objects.create()` | `await Model.objects.acreate()` |
| `for obj in qs:` | `async for obj in qs:` |

### Step 6: Wire Everything

1. **DI:** Register service and repository in `application/di/service_manager.py`, add bridge function in `application/di/dependencies.py`
2. **FastAPI:** Register adapter router in `driving/api/fastapi_app.py` → `create_fastapi_app()`
3. **Django:** Add `"driven.db.{entity}"` to `OWN_APPS` in `config/settings/base.py`
4. **Migrations:** Run `python manage.py makemigrations && python manage.py migrate`

## Add Integration Workflow

For external service integrations (third-party APIs, microservices):

1. Define port in `application/ports/driven/api/{service}/repository_port.py` or `application/ports/driven/microservices/{service}/repository_port.py`
2. Implement adapter in `driven/api/{service}/adapter.py` or `driven/microservices/{service}/adapter.py`
3. Register in `service_manager.py` repositories dict
4. Inject into services that need it

## Naming Conventions

| Component | Pattern | Example |
|---|---|---|
| Domain Entity | `{Entity}` | `User` |
| Port | `{Entity}{Type}Port` | `UserDBRepositoryPort`, `UserAPIPort` |
| Service | `{Entity}Service` | `UserService` |
| API Adapter | `{Entity}APIAdapter` | `UserAPIAdapter` |
| DB Adapter | `{Entity}DBRepositoryAdapter` | `UserDBRepositoryAdapter` |
| DBO | `{Entity}DBO` | `UserDBO` |
| Mapper | `{Entity}APIMapper` / `{Entity}DBMapper` | `UserAPIMapper` |
| Request DTO | `Create{Entity}Request` | `CreateUserRequest` |
| Response DTO | `{Entity}Response` | `UserResponse` |

## Architectural Rules

1. **Domain purity** — `domain/` must never import from `driving/`, `driven/`, or `application/`
2. **Port abstraction** — Services depend on port interfaces (ABCs), never adapter implementations
3. **No business logic in adapters** — Adapters only translate and delegate
4. **DTO separation** — API request/response models are distinct from domain entities
5. **Mapper isolation** — All data transformation in dedicated mapper classes
6. **Async everywhere** — All service methods, port methods, and adapter methods are `async def`
7. **Async ORM only** — Repository adapters use Django's native async ORM methods exclusively
8. **Unidirectional deps** — Driving → Application → Domain ← Driven (adapters implement ports)

## Directory Structure Quick Reference

```
domain/entities/{entity}/              # Domain entity (Pydantic)
application/ports/driven/db/{entity}/  # Repository port (ABC)
application/ports/driving/{entity}/    # API + Service ports (ABC)
application/services/{entity}/         # Service implementation
driving/api/{entity}/                  # API adapter + mapper + DTOs
driven/db/{entity}/                    # DB adapter + mapper + DBO + admin
```
