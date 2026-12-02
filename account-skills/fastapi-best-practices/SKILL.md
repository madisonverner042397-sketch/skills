---
name: "fastapi-best-practices"
description: "Use when building or reviewing a FastAPI backend: project layout, Pydantic v2 settings and schemas, SQLAlchemy 2.0, auth with JWT, dependency injection, testing, Docker."
---

# FastAPI Best Practices

Adapted from Awesome Grok Skills (MIT), updated for Pydantic v2 / SQLAlchemy 2.0 and current FastAPI guidance. If the project already has conventions, follow them over this layout.

## Project layout
```
app/
  main.py            # app factory, middleware, routers, lifespan
  core/config.py     # Settings (pydantic-settings)
  core/security.py   # hashing, JWT, current-user dependency
  db.py              # engine, session, Base
  models/            # SQLAlchemy ORM models
  schemas/           # Pydantic request/response models
  api/v1/routes/     # thin routers: users.py, auth.py, ...
  services/          # business logic, no FastAPI imports
tests/
alembic/             # migrations
```
Keep routers thin: parse/validate → call a service → return a schema.

## Configuration
```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    project_name: str = "API"
    environment: str = "development"
    secret_key: str            # required — never generate a random default
    access_token_expire_minutes: int = 30
    database_url: str

settings = Settings()
```
A random default secret silently invalidates tokens on every restart and differs across workers. Require it from the environment.

## App setup
- Use the `lifespan` context manager, not deprecated `@app.on_event`.
- Mount routers under `/api/v1`. Add CORS with an explicit origin list (never `*` with credentials).
- Add a `/health` endpoint. Register exception handlers that return a consistent error shape.

## Database (SQLAlchemy 2.0)
- Use `DeclarativeBase`, `Mapped[...]` and `mapped_column`.
- Sync: `create_engine(..., pool_pre_ping=True)` + `sessionmaker`. Async: `create_async_engine` + `async_sessionmaker` with `asyncpg`. Pick one style per project and don't call sync DB code inside `async def` routes (use plain `def` routes for sync I/O).
- Session per request via a `yield` dependency; manage schema with Alembic, never `create_all` in production.

## Schemas (Pydantic v2)
- Separate `UserCreate` (input with password), `UserUpdate` (all optional), `UserRead` (output, no secrets).
- `model_config = ConfigDict(from_attributes=True)` on read models; use `EmailStr`, `Field(min_length=...)`.
- Always set `response_model` (or return-type annotation) so internal fields never leak.

## Auth
- Hash passwords with Argon2 or bcrypt via `pwdlib` (current FastAPI docs) — passlib is unmaintained.
- JWT with `PyJWT`; short-lived access tokens, optional refresh tokens; include `sub` and `exp`.
- `OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")` + a `get_current_user` dependency. Enforce ownership/role checks in the dependency or service, not just authentication.
- Return the same error for unknown user and wrong password.

## Endpoints
- Use proper status codes (201 on create, 204 on delete, 404/409/422 as appropriate).
- Paginate list endpoints (`limit`/`offset` with a max cap).
- Use `Annotated[Session, Depends(get_db)]` style dependencies for readability.

## Testing
- pytest with `TestClient` (sync) or `httpx.AsyncClient` + `ASGITransport` (async).
- Override `get_db` via `app.dependency_overrides` to a test database; create/drop tables or wrap each test in a rolled-back transaction. Clear overrides after.
- Prefer the same DB engine as production (e.g. Postgres in a container) for integration tests; SQLite hides dialect differences.
- Test: happy path, validation errors, auth required, forbidden access to others' resources, duplicates.

## Deployment
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER nobody
CMD ["fastapi", "run", "app/main.py", "--port", "8000"]
```
Run migrations as a separate step before starting the app. Disable `/docs` in production if the API is private.

## Checklist before done
Types and schemas on every route; no secrets in code; auth + authorisation tested; migrations created; tests pass.