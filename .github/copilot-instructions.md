# Full Stack FastAPI Template - AI Agent Guide

## Architecture Overview

This is a **full-stack template** combining FastAPI (backend), React (frontend), PostgreSQL (database), and Docker Compose orchestration. The architecture uses:

- **Backend**: FastAPI with SQLModel ORM, JWT authentication, Alembic migrations
- **Frontend**: React + TypeScript, TanStack Router & Query, Chakra UI, auto-generated OpenAPI client
- **Infrastructure**: Docker Compose with Traefik reverse proxy, separate configs for dev/prod
- **Key pattern**: Shared `.env` file at root, read by both `docker-compose.yml` and `backend/app/core/config.py`

## Critical Workflows

### Development Setup

```bash
# Start entire stack with hot reload
docker compose watch

# Access points:
# Frontend: http://localhost:5173
# Backend API: http://localhost:8000
# API Docs: http://localhost:8000/docs
# Adminer: http://localhost:8080
# Mailcatcher: http://localhost:1080
```

### Backend Development

```bash
cd backend
uv sync                           # Install dependencies
source .venv/bin/activate         # Activate virtual environment
fastapi dev app/main.py           # Run local dev server (outside Docker)

# Inside running container:
docker compose exec backend bash
alembic revision --autogenerate -m "description"  # Create migration
alembic upgrade head                              # Apply migration
```

### Frontend Development

```bash
cd frontend
npm install
npm run dev                       # Local dev server on :5173

# After backend API changes:
./scripts/generate-client.sh      # Regenerate OpenAPI client
```

### Testing

```bash
# Backend tests
cd backend
bash ./scripts/test.sh            # Full test suite with coverage

# Frontend E2E tests
cd frontend
npx playwright test               # Requires backend running
npx playwright test --ui          # Interactive mode
```

## Project-Specific Conventions

### Backend Patterns

**Dependency Injection with Type Aliases** (`backend/app/api/deps.py`):

```python
SessionDep = Annotated[Session, Depends(get_db)]
CurrentUser = Annotated[User, Depends(get_current_user)]
TokenDep = Annotated[str, Depends(reusable_oauth2)]

# Usage in routes:
def read_items(session: SessionDep, current_user: CurrentUser):
    ...
```

**Model Structure** (`backend/app/models.py`):

- `UserBase`: Shared properties for API input/output
- `UserCreate`: API creation input (includes plain password)
- `User`: Database table model (includes hashed_password, `table=True`)
- `UserPublic`: API response (excludes hashed_password)
- Pattern: Pydantic validation + SQLModel ORM in single file

**CRUD Operations** (`backend/app/crud.py`):

- Simple functions, not classes: `create_user(session, user_create)`, `get_user_by_email(session, email)`
- Always accept `session: Session` as first parameter
- Return database models, conversion to Public models happens in routes

**Route Organization** (`backend/app/api/routes/`):

- Each resource has its own router file: `users.py`, `items.py`, `login.py`
- Private routes (local dev only): `private.py` - conditionally included based on `ENVIRONMENT`
- All routers aggregated in `backend/app/api/main.py`

**Configuration** (`backend/app/core/config.py`):

- Single `Settings` class using `pydantic-settings`
- Reads from `../.env` (parent directory)
- Uses `@computed_field` for derived values (e.g., `SQLALCHEMY_DATABASE_URI`, `all_cors_origins`)
- Enforces non-default secrets in non-local environments

### Frontend Patterns

**Auto-Generated API Client** (`frontend/src/client/`):

```tsx
import { UsersService } from "./client";

// Client configured globally in main.tsx:
OpenAPI.BASE = import.meta.env.VITE_API_URL;
OpenAPI.TOKEN = async () => localStorage.getItem("access_token") || "";
```

**TanStack Router File-Based Routing** (`frontend/src/routes/`):

- `__root.tsx`: Root layout with global error boundary
- `_layout.tsx`: Protected routes wrapper (auth check)
- `_layout/index.tsx`: Nested protected routes
- `routeTree.gen.ts`: Auto-generated, don't edit manually

**Global Error Handling** (`frontend/src/main.tsx`):

- QueryClient configured with error handlers that auto-logout on 401/403
- Centralizes auth error handling across all API calls

**Component Structure**:

- `components/ui/`: Chakra UI wrapper components with theme customization
- `components/Common/`: Shared app components (Navbar, Sidebar, UserMenu)
- `components/Admin/`, `components/Items/`: Feature-specific components
- Hook pattern: `hooks/useAuth.ts`, `hooks/useCustomToast.ts`

### Docker Compose Architecture

**Three-File System**:

1. `docker-compose.yml`: Base production config
2. `docker-compose.override.yml`: Local dev overrides (auto-loaded)
   - Volume mounts for hot reload
   - `docker compose watch` for file sync
   - Local Traefik proxy
   - MailCatcher for email testing
3. `docker-compose.traefik.yml`: Public Traefik for production (separate deployment)

**Service Dependencies**:

- `prestart` service: Runs migrations before `backend` starts
- Backend depends on `db` (health check) and `prestart` (completion)
- Use `condition: service_healthy` for proper startup ordering

**Environment Variable Pattern**:

- Required vars: `${VAR?Variable not set}` - fails if missing
- Optional vars: `${VAR}` - empty if not set
- All services use same `.env` file at root

## Database Migrations

**Never manually edit the database schema** - always use Alembic:

1. Modify models in `backend/app/models.py`
2. Generate migration: `alembic revision --autogenerate -m "description"`
3. Review generated file in `backend/app/alembic/versions/`
4. Apply: `alembic upgrade head`
5. Commit migration file to git

**Migration runs automatically** via `scripts/prestart.sh` on container startup.

## Authentication Flow

1. User logs in via `/api/v1/login/access-token` (OAuth2PasswordRequestForm)
2. Backend returns JWT token
3. Frontend stores in `localStorage` as `access_token`
4. All API requests include token via OpenAPI client config
5. Backend validates via `reusable_oauth2` OAuth2PasswordBearer
6. Routes use `CurrentUser` dependency for automatic auth + user injection

**Superuser check**: Use `get_current_active_superuser` dependency for admin-only routes.

## Code Quality

**Pre-commit hooks** (configured in `.pre-commit-config.yaml`):

```bash
uv run pre-commit install          # Setup
uv run pre-commit run --all-files  # Manual run
```

**Backend linting**:

- Ruff for linting + formatting (configured in `pyproject.toml`)
- MyPy for type checking (strict mode)
- No print statements allowed (T201 rule)

**Frontend linting**:

- Biome for linting + formatting (`biome.json`)
- Run: `npm run lint`

## Common Pitfalls

1. **Don't use `fastapi run` for production in docker** - The override file uses `fastapi run --reload` for dev only
2. **Don't edit `routeTree.gen.ts`** - Regenerated automatically by TanStack Router plugin
3. **Don't forget to regenerate frontend client** after API schema changes (`./scripts/generate-client.sh`)
4. **Don't commit `.env` with real secrets** - Use `changethis` placeholders for template
5. **Environment-specific code**: Check `settings.ENVIRONMENT` before enabling dev-only features (see `private.py` router)
6. **Domain configuration**: Local dev uses `localhost` with different ports; production uses subdomains (`api.domain.com`, `dashboard.domain.com`)

## Testing Patterns

**Backend tests** (`backend/tests/`):

- Fixtures in `conftest.py` (client, db, superuser)
- Test utilities in `tests/utils/` for creating test data
- Coverage reports generated in `htmlcov/index.html`

**Frontend E2E tests** (`frontend/tests/`):

- Playwright with auth setup in `auth.setup.ts`
- Uses MailCatcher for email verification tests
- Run against Docker backend: `docker compose up -d --wait backend`

## Deployment Considerations

**Environment variables to change from defaults**:

- `SECRET_KEY`: Generate with `python -c "import secrets; print(secrets.token_urlsafe(32))"`
- `POSTGRES_PASSWORD`: Same generation method
- `FIRST_SUPERUSER_PASSWORD`: Change from `changethis`

**Production deployment**: See `deployment.md` for:

- Traefik public network setup
- GitHub Actions self-hosted runner configuration
- Multi-environment support (staging/production)
