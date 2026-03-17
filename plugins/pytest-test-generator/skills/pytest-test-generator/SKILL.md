---
name: pytest-test-generator
description: Generate pytest unit tests with comprehensive mock management for Python projects. Creates isolated tests that never hit databases or external services. Covers domain entity validation, application service orchestration, and driving adapter behavior. Uses pytest fixtures, parametrize, and pytest-mock for clean, maintainable test suites. Use when the user wants to write unit tests, generate test files, add test coverage, or set up a testing structure for a Python project.
---

# Pytest Test Generator

Generate isolated pytest unit tests with mock management. All tests run without databases, network calls, or external service dependencies.

## Workflow Decision Tree

1. Determine what the user wants to test:
   - **Domain entity** → Pure tests, no mocks needed. See [Domain Tests](#domain-entity-tests)
   - **Application service** → Mock driven ports (repositories, integrations). See [Service Tests](#application-service-tests)
   - **Driving adapter (API)** → Mock services, test HTTP layer. See [Driving Adapter Tests](#driving-adapter-tests)
   - **Utility / helper function** → Pure tests or light mocks. See [Utility Tests](#utility-tests)
   - **Full test suite setup** → Scaffold test structure for the project. See [Test Suite Scaffolding](#test-suite-scaffolding)
   - **Existing test improvement** → Review and enhance current tests. See [Test Improvement](#test-improvement)

2. For each test type, follow the corresponding section below.

3. For code templates, see [references/test-templates.md](references/test-templates.md).

---

## Core Principles

- **Unit tests only** — no database, no network, no filesystem side effects
- **One behavior per test** — each test verifies exactly one thing
- **Arrange-Act-Assert** — every test follows this structure
- **Mock at boundaries** — mock ports and interfaces, never internal domain logic
- **Descriptive names** — test names describe the scenario and expected outcome
- **Fast execution** — all tests must run in milliseconds

---

## Test File Organization

Mirror the source directory structure under a `tests/` root:

```
tests/
├── conftest.py                      # Shared fixtures (factories, common mocks)
├── domain/
│   └── entities/
│       └── test_{entity}.py         # Domain entity tests
├── application/
│   └── services/
│       └── test_{entity}_service.py # Service tests with mocked ports
├── driving/
│   └── api/
│       └── {entity}/
│           └── test_adapter.py      # API adapter tests
└── utils/
    └── test_{module}.py             # Utility tests
```

**Naming rules:**
- Test files: `test_{module}.py`
- Test classes: `Test{Feature}` or `Test{Class}{Method}`
- Test functions: `test_{scenario}_{expected_outcome}`

---

## Domain Entity Tests

Domain entities are pure Python (Pydantic models). No mocks needed.

**What to test:**
- Valid construction with correct attributes
- Validation rules (required fields, value constraints, formats)
- Computed properties and business methods
- Edge cases (boundary values, empty strings, None handling)
- Immutability guarantees (if applicable)

**Strategy:** Use `pytest.raises` for validation errors, `@pytest.mark.parametrize` for multiple inputs.

```python
import pytest
from domain.entities.user import User


class TestUser:
    def test_creates_user_with_valid_data(self, valid_user_data):
        user = User(**valid_user_data)

        assert user.name == valid_user_data["name"]
        assert user.email == valid_user_data["email"]

    def test_rejects_empty_name(self, valid_user_data):
        valid_user_data["name"] = ""

        with pytest.raises(ValueError):
            User(**valid_user_data)

    @pytest.mark.parametrize("invalid_email", [
        "not-an-email",
        "@missing-local.com",
        "missing-domain@",
        "",
    ])
    def test_rejects_invalid_email(self, valid_user_data, invalid_email):
        valid_user_data["email"] = invalid_email

        with pytest.raises(ValueError):
            User(**valid_user_data)
```

---

## Application Service Tests

Services orchestrate domain logic and depend on driven ports. **Mock all ports.**

**What to test:**
- Successful operation flow (happy path)
- Correct delegation to repository/integration ports
- Error handling when ports raise exceptions
- Business rule enforcement within the service
- Correct arguments passed to port methods

**Strategy:** Use `AsyncMock` for async port methods. Inject mocks via constructor. Verify calls with `assert_called_once_with` or `assert_awaited_once_with`.

```python
import pytest
from unittest.mock import AsyncMock

from application.services.users_service import UsersService
from domain.entities.user import User


@pytest.fixture
def mock_repository():
    return AsyncMock()


@pytest.fixture
def service(mock_repository):
    return UsersService(repository=mock_repository)


class TestUsersServiceCreate:
    @pytest.mark.asyncio
    async def test_creates_user_successfully(self, service, mock_repository):
        user_data = {"name": "Alice", "email": "alice@example.com"}
        expected_user = User(id=1, **user_data)
        mock_repository.create.return_value = expected_user

        result = await service.create(user_data)

        assert result == expected_user
        mock_repository.create.assert_awaited_once()

    @pytest.mark.asyncio
    async def test_propagates_repository_error(self, service, mock_repository):
        mock_repository.create.side_effect = Exception("DB error")

        with pytest.raises(Exception, match="DB error"):
            await service.create({"name": "Alice", "email": "alice@example.com"})


class TestUsersServiceGetById:
    @pytest.mark.asyncio
    async def test_returns_user_when_found(self, service, mock_repository):
        expected_user = User(id=1, name="Alice", email="alice@example.com")
        mock_repository.get_by_id.return_value = expected_user

        result = await service.get_by_id(1)

        assert result == expected_user
        mock_repository.get_by_id.assert_awaited_once_with(1)

    @pytest.mark.asyncio
    async def test_returns_none_when_not_found(self, service, mock_repository):
        mock_repository.get_by_id.return_value = None

        result = await service.get_by_id(999)

        assert result is None
```

---

## Driving Adapter Tests

API adapters handle HTTP concerns. **Mock the injected service.**

**What to test:**
- Correct HTTP status codes for success and error cases
- Response body structure and content
- Request validation (invalid payloads rejected)
- Correct delegation to the service layer
- Error response format

**Strategy:** Use FastAPI's `TestClient` (sync) or `httpx.AsyncClient` with `ASGITransport` (async). Override dependencies to inject mock services.

```python
import pytest
from unittest.mock import AsyncMock
from httpx import AsyncClient, ASGITransport

from driving.api.fastapi_app import create_app
from application.di.dependencies import get_users_service
from domain.entities.user import User


@pytest.fixture
def mock_service():
    return AsyncMock()


@pytest.fixture
def app(mock_service):
    app = create_app()
    app.dependency_overrides[get_users_service] = lambda: mock_service
    return app


@pytest.fixture
async def client(app):
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test",
    ) as client:
        yield client


class TestCreateUserEndpoint:
    @pytest.mark.asyncio
    async def test_returns_201_on_success(self, client, mock_service):
        mock_service.create.return_value = User(
            id=1, name="Alice", email="alice@example.com"
        )

        response = await client.post("/users", json={
            "name": "Alice",
            "email": "alice@example.com",
        })

        assert response.status_code == 201

    @pytest.mark.asyncio
    async def test_returns_422_for_invalid_payload(self, client):
        response = await client.post("/users", json={})

        assert response.status_code == 422
```

---

## Utility Tests

For standalone functions and helpers. Use mocks only if the utility depends on external resources.

```python
import pytest
from core.commons.slug import generate_slug


class TestGenerateSlug:
    @pytest.mark.parametrize("input_text,expected", [
        ("Hello World", "hello-world"),
        ("  spaces  ", "spaces"),
        ("Special!@#Chars", "specialchars"),
    ])
    def test_generates_correct_slug(self, input_text, expected):
        assert generate_slug(input_text) == expected
```

---

## Test Suite Scaffolding

When setting up a test suite for a project, create these files:

### 1. `pyproject.toml` — pytest configuration

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
markers = [
    "unit: Unit tests (no I/O)",
]
```

### 2. `tests/conftest.py` — shared fixtures

Centralize reusable fixtures here. Keep entity-specific fixtures in their own test files or in scoped `conftest.py` files.

```python
import pytest


# Example: factory fixture for building domain entities with defaults
@pytest.fixture
def make_user():
    def _make_user(**overrides):
        defaults = {
            "id": 1,
            "name": "Test User",
            "email": "test@example.com",
        }
        defaults.update(overrides)
        from domain.entities.user import User
        return User(**defaults)
    return _make_user
```

### 3. Required dependencies

```
pytest
pytest-asyncio
pytest-mock
```

---

## Test Improvement

When reviewing existing tests, check for:

| Problem | Fix |
|---|---|
| Test hits the database | Replace with `AsyncMock` on the repository port |
| Test calls external API | Mock the integration port |
| Test name is vague (`test_1`, `test_it_works`) | Rename to `test_{scenario}_{expected}` |
| Multiple assertions testing different behaviors | Split into separate tests |
| Fixtures with too much setup | Extract factory fixtures |
| No error case coverage | Add tests for exceptions and edge cases |
| Hardcoded test data everywhere | Use fixtures or `@pytest.mark.parametrize` |

---

## Mock Patterns Quick Reference

| Scenario | Pattern |
|---|---|
| Mock a sync method | `mock.method.return_value = value` |
| Mock an async method | `AsyncMock(return_value=value)` |
| Mock raising an exception | `mock.method.side_effect = ValueError("msg")` |
| Mock returning different values per call | `mock.method.side_effect = [val1, val2]` |
| Verify a call was made | `mock.method.assert_called_once_with(args)` |
| Verify async call was made | `mock.method.assert_awaited_once_with(args)` |
| Verify no calls were made | `mock.method.assert_not_called()` |
| Mock a context manager | `mock.__aenter__.return_value = value` |
| Patch a module-level function | `mocker.patch("module.path.func", return_value=val)` |
| Patch an environment variable | `monkeypatch.setenv("KEY", "value")` |

---

## Safety Rules

- **NEVER** import or use Django's `TestCase` or database-backed test utilities — this is for unit tests only
- **NEVER** use `@pytest.mark.django_db` — tests must not touch the database
- **NEVER** make real HTTP calls — mock all external service interactions
- **NEVER** write to the filesystem — mock file operations if needed
- **ALWAYS** use `AsyncMock` for async port methods, never regular `Mock`
- **ALWAYS** verify mock interactions to ensure the service delegates correctly
- **ALWAYS** test both success and error paths
- **ALWAYS** keep test execution time under 1 second per test file
