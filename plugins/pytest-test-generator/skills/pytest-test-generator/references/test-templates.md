# Test Templates

Complete copy-paste templates for generating unit tests. Replace `{Entity}`, `{entity}`, and `{entities}` with actual names.

---

## 1. Domain Entity Test

**File:** `tests/domain/entities/test_{entity}.py`

```python
import pytest
from pydantic import ValidationError

from domain.entities.{entity} import {Entity}


@pytest.fixture
def valid_{entity}_data():
    return {
        "id": 1,
        "name": "Test {Entity}",
        # Add all required fields here
    }


class Test{Entity}Creation:
    """Test entity construction and validation."""

    def test_creates_{entity}_with_valid_data(self, valid_{entity}_data):
        {entity} = {Entity}(**valid_{entity}_data)

        assert {entity}.id == valid_{entity}_data["id"]
        assert {entity}.name == valid_{entity}_data["name"]

    def test_creates_{entity}_with_all_optional_fields(self, valid_{entity}_data):
        valid_{entity}_data["optional_field"] = "value"

        {entity} = {Entity}(**valid_{entity}_data)

        assert {entity}.optional_field == "value"


class Test{Entity}Validation:
    """Test validation rules and constraints."""

    def test_rejects_missing_required_field(self, valid_{entity}_data):
        del valid_{entity}_data["name"]

        with pytest.raises(ValidationError):
            {Entity}(**valid_{entity}_data)

    @pytest.mark.parametrize("invalid_value", [
        "",
        None,
        # Add more invalid values
    ])
    def test_rejects_invalid_name(self, valid_{entity}_data, invalid_value):
        valid_{entity}_data["name"] = invalid_value

        with pytest.raises((ValidationError, ValueError)):
            {Entity}(**valid_{entity}_data)

    def test_rejects_negative_id(self, valid_{entity}_data):
        valid_{entity}_data["id"] = -1

        with pytest.raises((ValidationError, ValueError)):
            {Entity}(**valid_{entity}_data)


class Test{Entity}BusinessRules:
    """Test domain methods and computed properties."""

    def test_business_method_returns_expected_result(self, valid_{entity}_data):
        {entity} = {Entity}(**valid_{entity}_data)

        result = {entity}.some_business_method()

        assert result == "expected_value"
```

---

## 2. Application Service Test

**File:** `tests/application/services/test_{entities}_service.py`

```python
import pytest
from unittest.mock import AsyncMock

from application.services.{entities}_service import {Entity}sService
from domain.entities.{entity} import {Entity}


# ---------------------------------------------------------------------------
# Fixtures
# ---------------------------------------------------------------------------

@pytest.fixture
def mock_repository():
    """Mock the driven port (repository)."""
    return AsyncMock()


@pytest.fixture
def mock_integration():
    """Mock an external integration port (if needed)."""
    return AsyncMock()


@pytest.fixture
def service(mock_repository):
    """Service under test with mocked dependencies."""
    return {Entity}sService(repository=mock_repository)


@pytest.fixture
def sample_{entity}():
    """A valid domain entity for test assertions."""
    return {Entity}(
        id=1,
        name="Test {Entity}",
        # Add required fields
    )


# ---------------------------------------------------------------------------
# Create
# ---------------------------------------------------------------------------

class TestCreate{Entity}:
    @pytest.mark.asyncio
    async def test_creates_{entity}_successfully(
        self, service, mock_repository, sample_{entity}
    ):
        mock_repository.create.return_value = sample_{entity}

        result = await service.create({
            "name": "Test {Entity}",
        })

        assert result == sample_{entity}
        mock_repository.create.assert_awaited_once()

    @pytest.mark.asyncio
    async def test_raises_on_repository_failure(self, service, mock_repository):
        mock_repository.create.side_effect = Exception("Unexpected error")

        with pytest.raises(Exception, match="Unexpected error"):
            await service.create({"name": "Test {Entity}"})


# ---------------------------------------------------------------------------
# Get by ID
# ---------------------------------------------------------------------------

class TestGet{Entity}ById:
    @pytest.mark.asyncio
    async def test_returns_{entity}_when_found(
        self, service, mock_repository, sample_{entity}
    ):
        mock_repository.get_by_id.return_value = sample_{entity}

        result = await service.get_by_id(1)

        assert result == sample_{entity}
        mock_repository.get_by_id.assert_awaited_once_with(1)

    @pytest.mark.asyncio
    async def test_returns_none_when_not_found(self, service, mock_repository):
        mock_repository.get_by_id.return_value = None

        result = await service.get_by_id(999)

        assert result is None


# ---------------------------------------------------------------------------
# List
# ---------------------------------------------------------------------------

class TestList{Entity}s:
    @pytest.mark.asyncio
    async def test_returns_all_{entities}(
        self, service, mock_repository, sample_{entity}
    ):
        mock_repository.list_all.return_value = [sample_{entity}]

        result = await service.list_all()

        assert len(result) == 1
        assert result[0] == sample_{entity}

    @pytest.mark.asyncio
    async def test_returns_empty_list_when_no_{entities}(
        self, service, mock_repository
    ):
        mock_repository.list_all.return_value = []

        result = await service.list_all()

        assert result == []


# ---------------------------------------------------------------------------
# Update
# ---------------------------------------------------------------------------

class TestUpdate{Entity}:
    @pytest.mark.asyncio
    async def test_updates_{entity}_successfully(
        self, service, mock_repository, sample_{entity}
    ):
        updated = {Entity}(id=1, name="Updated {Entity}")
        mock_repository.get_by_id.return_value = sample_{entity}
        mock_repository.update.return_value = updated

        result = await service.update(1, {"name": "Updated {Entity}"})

        assert result.name == "Updated {Entity}"
        mock_repository.update.assert_awaited_once()

    @pytest.mark.asyncio
    async def test_raises_when_{entity}_not_found(self, service, mock_repository):
        mock_repository.get_by_id.return_value = None

        with pytest.raises(Exception):
            await service.update(999, {"name": "Updated"})


# ---------------------------------------------------------------------------
# Delete
# ---------------------------------------------------------------------------

class TestDelete{Entity}:
    @pytest.mark.asyncio
    async def test_deletes_{entity}_successfully(
        self, service, mock_repository, sample_{entity}
    ):
        mock_repository.get_by_id.return_value = sample_{entity}
        mock_repository.delete.return_value = None

        await service.delete(1)

        mock_repository.delete.assert_awaited_once_with(1)

    @pytest.mark.asyncio
    async def test_raises_when_{entity}_not_found(self, service, mock_repository):
        mock_repository.get_by_id.return_value = None

        with pytest.raises(Exception):
            await service.delete(999)
```

---

## 3. Driving Adapter Test (FastAPI)

**File:** `tests/driving/api/{entity}/test_adapter.py`

```python
import pytest
from unittest.mock import AsyncMock
from httpx import AsyncClient, ASGITransport

from driving.api.fastapi_app import create_app
from application.di.dependencies import get_{entities}_service
from domain.entities.{entity} import {Entity}


# ---------------------------------------------------------------------------
# Fixtures
# ---------------------------------------------------------------------------

@pytest.fixture
def mock_service():
    return AsyncMock()


@pytest.fixture
def app(mock_service):
    app = create_app()
    app.dependency_overrides[get_{entities}_service] = lambda: mock_service
    return app


@pytest.fixture
async def client(app):
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test",
    ) as client:
        yield client


@pytest.fixture
def sample_{entity}():
    return {Entity}(
        id=1,
        name="Test {Entity}",
        # Add required fields
    )


# ---------------------------------------------------------------------------
# POST /{entities}
# ---------------------------------------------------------------------------

class TestCreate{Entity}Endpoint:
    @pytest.mark.asyncio
    async def test_returns_201_on_success(
        self, client, mock_service, sample_{entity}
    ):
        mock_service.create.return_value = sample_{entity}

        response = await client.post("/{entities}", json={
            "name": "Test {Entity}",
        })

        assert response.status_code == 201
        assert response.json()["id"] == 1

    @pytest.mark.asyncio
    async def test_returns_422_for_invalid_payload(self, client):
        response = await client.post("/{entities}", json={})

        assert response.status_code == 422

    @pytest.mark.asyncio
    async def test_returns_500_on_service_error(self, client, mock_service):
        mock_service.create.side_effect = Exception("Internal error")

        response = await client.post("/{entities}", json={
            "name": "Test {Entity}",
        })

        assert response.status_code == 500


# ---------------------------------------------------------------------------
# GET /{entities}/{id}
# ---------------------------------------------------------------------------

class TestGet{Entity}Endpoint:
    @pytest.mark.asyncio
    async def test_returns_200_when_found(
        self, client, mock_service, sample_{entity}
    ):
        mock_service.get_by_id.return_value = sample_{entity}

        response = await client.get("/{entities}/1")

        assert response.status_code == 200
        assert response.json()["id"] == 1

    @pytest.mark.asyncio
    async def test_returns_404_when_not_found(self, client, mock_service):
        mock_service.get_by_id.return_value = None

        response = await client.get("/{entities}/999")

        assert response.status_code == 404


# ---------------------------------------------------------------------------
# GET /{entities}
# ---------------------------------------------------------------------------

class TestList{Entity}sEndpoint:
    @pytest.mark.asyncio
    async def test_returns_200_with_list(
        self, client, mock_service, sample_{entity}
    ):
        mock_service.list_all.return_value = [sample_{entity}]

        response = await client.get("/{entities}")

        assert response.status_code == 200
        assert len(response.json()) == 1

    @pytest.mark.asyncio
    async def test_returns_200_with_empty_list(self, client, mock_service):
        mock_service.list_all.return_value = []

        response = await client.get("/{entities}")

        assert response.status_code == 200
        assert response.json() == []


# ---------------------------------------------------------------------------
# PUT /{entities}/{id}
# ---------------------------------------------------------------------------

class TestUpdate{Entity}Endpoint:
    @pytest.mark.asyncio
    async def test_returns_200_on_success(
        self, client, mock_service, sample_{entity}
    ):
        mock_service.update.return_value = sample_{entity}

        response = await client.put("/{entities}/1", json={
            "name": "Updated {Entity}",
        })

        assert response.status_code == 200

    @pytest.mark.asyncio
    async def test_returns_404_when_not_found(self, client, mock_service):
        mock_service.update.side_effect = Exception("Not found")

        response = await client.put("/{entities}/999", json={
            "name": "Updated",
        })

        assert response.status_code in (404, 500)


# ---------------------------------------------------------------------------
# DELETE /{entities}/{id}
# ---------------------------------------------------------------------------

class TestDelete{Entity}Endpoint:
    @pytest.mark.asyncio
    async def test_returns_204_on_success(self, client, mock_service):
        mock_service.delete.return_value = None

        response = await client.delete("/{entities}/1")

        assert response.status_code == 204

    @pytest.mark.asyncio
    async def test_returns_404_when_not_found(self, client, mock_service):
        mock_service.delete.side_effect = Exception("Not found")

        response = await client.delete("/{entities}/999")

        assert response.status_code in (404, 500)
```

---

## 4. Shared conftest.py

**File:** `tests/conftest.py`

```python
import pytest
from unittest.mock import AsyncMock


@pytest.fixture
def async_mock():
    """Factory fixture for creating AsyncMock instances."""
    def _create(**kwargs):
        return AsyncMock(**kwargs)
    return _create


@pytest.fixture
def make_{entity}():
    """Factory fixture for building {Entity} instances with defaults."""
    def _make(**overrides):
        from domain.entities.{entity} import {Entity}
        defaults = {
            "id": 1,
            "name": "Test {Entity}",
            # Add all required fields with sensible defaults
        }
        defaults.update(overrides)
        return {Entity}(**defaults)
    return _make
```

---

## 5. Service with Multiple Dependencies

**File:** `tests/application/services/test_{entities}_service_with_integration.py`

Use this template when the service depends on both a repository and an external integration port.

```python
import pytest
from unittest.mock import AsyncMock

from application.services.{entities}_service import {Entity}sService
from domain.entities.{entity} import {Entity}


@pytest.fixture
def mock_repository():
    return AsyncMock()


@pytest.fixture
def mock_notification_service():
    """Mock an external integration (e.g., email, push notification)."""
    return AsyncMock()


@pytest.fixture
def service(mock_repository, mock_notification_service):
    return {Entity}sService(
        repository=mock_repository,
        notification_service=mock_notification_service,
    )


class TestCreate{Entity}WithNotification:
    @pytest.mark.asyncio
    async def test_creates_{entity}_and_sends_notification(
        self, service, mock_repository, mock_notification_service
    ):
        created = {Entity}(id=1, name="Test")
        mock_repository.create.return_value = created
        mock_notification_service.send.return_value = None

        result = await service.create({"name": "Test"})

        assert result == created
        mock_repository.create.assert_awaited_once()
        mock_notification_service.send.assert_awaited_once()

    @pytest.mark.asyncio
    async def test_creates_{entity}_even_if_notification_fails(
        self, service, mock_repository, mock_notification_service
    ):
        created = {Entity}(id=1, name="Test")
        mock_repository.create.return_value = created
        mock_notification_service.send.side_effect = Exception("Service down")

        result = await service.create({"name": "Test"})

        assert result == created
        mock_repository.create.assert_awaited_once()


class TestIntegrationPortIsolation:
    """Verify that integration failures don't leak into domain logic."""

    @pytest.mark.asyncio
    async def test_repository_error_is_not_caught_silently(
        self, service, mock_repository
    ):
        mock_repository.create.side_effect = Exception("DB unreachable")

        with pytest.raises(Exception, match="DB unreachable"):
            await service.create({"name": "Test"})
```

---

## 6. Parametrized Edge Case Tests

Use this pattern for exhaustive validation testing.

```python
import pytest
from pydantic import ValidationError
from domain.entities.{entity} import {Entity}


class Test{Entity}EdgeCases:
    @pytest.mark.parametrize("field,value,should_fail", [
        ("name", "", True),
        ("name", None, True),
        ("name", "a" * 256, True),
        ("name", "Valid Name", False),
        ("name", "A", False),
        ("email", "invalid", True),
        ("email", "valid@email.com", False),
    ])
    def test_field_validation(self, field, value, should_fail):
        data = {
            "id": 1,
            "name": "Default",
            "email": "default@email.com",
        }
        data[field] = value

        if should_fail:
            with pytest.raises((ValidationError, ValueError)):
                {Entity}(**data)
        else:
            entity = {Entity}(**data)
            assert getattr(entity, field) == value
```

---

## 7. Mock Cheat Sheet

### Basic mock setup

```python
from unittest.mock import AsyncMock, Mock, patch, MagicMock

# Async method mock
mock_repo = AsyncMock()
mock_repo.get_by_id.return_value = some_entity
mock_repo.create.side_effect = ValueError("Duplicate")

# Sync method mock
mock_util = Mock()
mock_util.compute.return_value = 42
```

### Assertions

```python
# Called exactly once with specific args
mock_repo.get_by_id.assert_awaited_once_with(1)
mock_repo.create.assert_called_once_with(data)

# Called with any args
mock_repo.get_by_id.assert_awaited_once()

# Never called
mock_repo.delete.assert_not_called()
mock_repo.delete.assert_not_awaited()

# Called N times
assert mock_repo.get_by_id.await_count == 3

# Check call args
call_args = mock_repo.create.call_args
assert call_args[0][0]["name"] == "Alice"  # positional
assert call_args.kwargs["name"] == "Alice"  # keyword
```

### Patching

```python
# Using pytest-mock (mocker fixture)
def test_with_patch(mocker):
    mocker.patch(
        "application.services.users_service.some_function",
        return_value="mocked",
    )

# Using monkeypatch for env vars
def test_with_env(monkeypatch):
    monkeypatch.setenv("API_KEY", "test-key")

# Patch as async
def test_async_patch(mocker):
    mocker.patch(
        "module.path.async_function",
        new_callable=AsyncMock,
        return_value="mocked",
    )
```

### Side effects for sequential returns

```python
# Return different values on each call
mock_repo.get_by_id.side_effect = [entity_1, entity_2, None]

# Raise on first call, succeed on second
mock_repo.create.side_effect = [ValueError("Retry"), created_entity]
```
