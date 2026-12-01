# OTT Content Aggregator API

Axlero Python Development Internship, **Project 1: Media, Entertainment & Content**.

A FastAPI backend that serves one catalog of movies and shows across OTT platforms (Netflix, Hulu, Prime Video and others). It provides fast multi-filter search with Redis caching, JWT authentication, and background jobs that sync catalogs from external platforms without blocking requests.

| Requirement | How it's met |
|---|---|
| Python 3.10+, strict type hints | Every function is typed. `mypy` and `ruff` are configured in `pyproject.toml`. |
| FastAPI + Swagger | `/docs` (Swagger UI) and `/redoc` |
| PostgreSQL + SQLAlchemy 2.0 (async) | `asyncpg` driver, `Mapped[]` typed models, `AsyncSession` everywhere |
| Pydantic v2 validation on 100% of POST/PUT/PATCH | Every input schema uses `extra="forbid"`, plus range, cross-field and slug/URL validation |
| JWT (python-jose) + passlib/bcrypt | `src/core/security.py`, with an OAuth2 password flow at `/auth/login` |
| Search under 150 ms | Measured on 20,000 titles: complex cold search **~77 ms**, cached **~4 ms (p50)** |
| Redis cache with invalidation | Versioned cache keys. Any catalog write invalidates all searches in O(1). |
| Async I/O everywhere | async DB, async Redis, async `httpx` for platform APIs |
| BackgroundTasks sync | `POST /sync/platforms/{slug}` returns `202` in about 15 ms. You poll the job for its status. |
| Alembic migrations | `alembic/versions/0001_initial_schema.py` (tested on PostgreSQL 16: upgrade, downgrade, upgrade) |
| pytest + httpx, at least 80% coverage | **36 tests, 97% coverage**. Runs with no Postgres or Redis needed. |

---

## Architecture (Clean / layered)

```
src/
├── core/        settings.py, database.py (async engine/session), security.py (JWT, hashing), cache.py (Redis)
├── models/      SQLAlchemy entities: User, Title, Genre, Platform, SyncJob (+ M2M tables)
├── schemas/     Pydantic DTOs: request validation & response serialization
├── services/    Business logic: UserService, CatalogService, SearchService, CacheService,
│                SyncService, platform clients. No FastAPI imports here.
├── api/         deps.py (DI: session, services, auth guards) + endpoints/ (thin routers)
└── main.py      App factory, domain-exception → HTTP mapping, timing header
alembic/         Async migration environment + versions
scripts/         seed.py (reference + bulk demo data), create_admin.py
tests/           api/ (endpoint tests via httpx) and services/ (unit tests)
```

**Rules followed:**
- Routes never touch the database. They call a service and return a schema.
- Services raise domain exceptions (`NotFoundError`, `ConflictError`, ...).
- `main.py` maps those exceptions to HTTP status codes, so services stay framework-agnostic and easy to unit-test.

### Data model

- `User`: email, bcrypt hash, `is_active`, `is_admin`
- `Title`: name, `content_type` (movie/show), year, rating (0–10), popularity, runtime **or** seasons, plus `external_id` and `source_platform_id` for sync de-duplication
- `Genre` and `Platform` link to `Title` through the `title_genres` and `title_platforms` many-to-many tables. Both have `ON DELETE CASCADE` and indexed FKs.
- `SyncJob`: status (pending → running → completed/failed), created/updated counts, error, timestamps

### Performance design (Week 3)

- **EXISTS sub-queries** handle the genre and platform filters. Joins would multiply rows, which would force `DISTINCT` and inflate `COUNT`.
- **`selectinload`** fetches the relationships: one page costs exactly 3 queries, so there's no N+1. Relationships are `lazy="raise"`, so an accidental lazy load fails loudly in development.
- Indexes cover `release_year`, `popularity`, `(content_type, release_year)`, `name` and the association FKs.
- **Cache keys are canonical:** filters are sorted and lower-cased, so `genre=drama&genre=Action` and `genre=action&genre=drama` share one entry.
- **Invalidation uses versions:** each key embeds `catalog:version`. Any create, update, delete or sync runs one `INCR`, which makes every old entry unreachable, and TTL cleans them up. This avoids slow `KEYS`/`SCAN` deletes.
- **Graceful degradation:** if Redis is down, search keeps working straight from Postgres.
- Every response carries `X-Cache: HIT|MISS` and `X-Process-Time-Ms` headers for verification.

---

## Running locally

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env                                   # then set JWT_SECRET_KEY

docker compose up -d                                   # PostgreSQL 16 + Redis 7
alembic upgrade head                                   # create tables
python -m scripts.seed                                 # genres + platforms (add --titles 20000 for load testing)
python -m scripts.create_admin admin@example.com 'AdminPass123'

uvicorn src.main:app --reload
```

Open **http://localhost:8000/docs**. Click **Authorize**, enter the admin email as `username` plus the password, and every endpoint is testable from Swagger.

### Tests

```bash
pytest                       # 36 tests + coverage report (uses SQLite + fakeredis, no services needed)
ruff check . && ruff format --check .
```

---

## API reference (`/api/v1`)

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | none | Create an account (always a non-admin) |
| POST | `/auth/login` | none | OAuth2 form login. Returns a JWT. |
| GET | `/auth/me` | user | Current user |
| GET | `/titles?page=&size=` | user | Paginated catalog |
| GET | `/titles/{id}` | user | One title, with its genres and platforms |
| POST / PATCH / DELETE | `/titles`, `/titles/{id}` | admin | CRUD. Invalidates the cache. |
| GET / POST / DELETE | `/genres`, `/genres/{id}` | public read, admin write | Genres (slug generated automatically) |
| GET / POST | `/platforms` | public read, admin write | OTT platforms |
| GET | `/search` | user | `q`, `genre` (repeatable), `platform` (repeatable), `content_type`, `year_from`, `year_to`, `min_rating`, `sort_by`, `order`, `page`, `size` |
| GET | `/search/top?genre=action&content_type=movie&limit=10` | user | "Top 10 Action Movies"-style lists (cached) |
| POST | `/sync/platforms/{slug}` | admin | Queue a background sync. Returns `202` with the job. |
| GET | `/sync/jobs`, `/sync/jobs/{id}` | admin | Poll sync status and results |
| GET | `/health` | none | DB and cache status |

Filter semantics: different filters are combined with **AND**. Repeated values of the same filter are combined with **OR**.

Example: `?genre=action&genre=thriller&platform=netflix&year_from=2015` means *(action OR thriller) AND on Netflix AND released 2015 or later*.

### Background sync

`MockPlatformClient` simulates a slow third-party API: an async sleep set by `MOCK_PLATFORM_LATENCY`, plus deterministic fake titles for each platform. The sync flow:

1. The endpoint creates a `pending` job and returns `202` immediately.
2. `BackgroundTasks` runs `run_sync_job` with its **own** DB session.
3. The job validates each record with `ExternalTitle` (Pydantic), creates genres as needed, and **upserts** on `(source_platform_id, external_id)`. Re-running a sync updates titles instead of duplicating them.
4. The job records its counts or error, then invalidates the cache.

`HttpPlatformClient` is the real-world variant, using async `httpx`.

---

## 4-week build plan and commit guide

> ⚠️ The program disqualifies repos without **daily commits across all 4 weeks**. Build this up over the 4 weeks, committing as you go, rather than pushing it all at once. Below is a suggested order with Conventional Commit messages. Write each piece yourself, test it, and adapt the messages to what you actually did.

**Week 1: setup and modelling**
- `chore: initialize project with venv, requirements and gitignore`
- `chore: add docker-compose for postgres and redis`
- `feat(core): add pydantic-settings configuration`
- `feat(core): add async sqlalchemy engine and session dependency`
- `feat(models): add declarative base with naming convention and timestamps`
- `feat(models): add user model`
- `feat(models): add title, genre and platform models with m2m tables`
- `feat(schemas): add user and catalog pydantic schemas with validation`
- `chore(db): configure async alembic environment`
- `feat(db): add initial schema migration`
- `feat: add fastapi app factory and health endpoint`

**Week 2: auth and CRUD**
- `feat(core): add password hashing and jwt utilities`
- `feat(auth): add user service with registration and authentication`
- `feat(auth): add register, login and me endpoints`
- `feat(api): add current-user and admin dependencies`
- `feat(catalog): add catalog service for genres and platforms`
- `feat(catalog): add title crud service and endpoints`
- `feat(api): map domain exceptions to http status codes`
- `test: add pytest fixtures with sqlite and auth tests`
- `test: add title crud and validation tests`
- `chore: add create_admin script`

**Week 3: search and caching**
- `feat(search): add search params schema with canonical cache key`
- `feat(search): add multi-filter search using exists subqueries`
- `perf(search): eager-load relationships with selectinload to avoid n+1`
- `perf(db): add composite and popularity indexes` (+ migration)
- `feat(cache): add redis client lifecycle`
- `feat(cache): add versioned read-through cache service`
- `feat(search): cache search results and add top-n endpoint`
- `feat(cache): invalidate cache on catalog writes`
- `feat: add x-cache and process-time headers`
- `test: add search and cache invalidation tests`
- `chore: add seed script for load testing`

**Week 4: background tasks and QA**
- `feat(models): add sync job model` (+ migration)
- `feat(sync): add mock and httpx platform clients`
- `feat(sync): add idempotent title import service`
- `feat(sync): run platform sync via background tasks`
- `feat(sync): add job status endpoints`
- `test: add sync and service unit tests`
- `fix(cache): degrade gracefully when redis is unavailable`
- `chore: configure ruff, mypy and greenlet-aware coverage`
- `docs: add readme with architecture and api reference`

**Migrations:** the included `0001_initial_schema.py` contains the final schema. If you build week by week, generate an incremental migration each time the models change (`alembic revision --autogenerate -m "..."`) and drop the bundled one.

**Branching tip:** use one feature branch per week (for example, `feature/week-3-search-cache`), merge it to `main` through a pull request, and put the coverage output and the Swagger screenshots in the PR description.
