# Architecture

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Python 3.12 (Docker); local dev venv may be 3.11 — keep code 3.12-compatible |
| Web framework | FastAPI — sync routes (run in a threadpool) |
| ORM | SQLAlchemy 2.0 (sync) |
| Database | Oracle Autonomous Database 19c, region `ap-singapore-1` |
| DB driver | `oracledb` thin mode (no Instant Client; wallet mTLS) |
| Migrations | Alembic (app-managed) |
| Validation | Pydantic v2 |
| Auth | OAuth2 password flow + JWT (`python-jose`); `bcrypt` hashing |
| Jobs (planned) | Celery + Celery Beat on Redis |
| Lint / types | `ruff` + `mypy` (strict) |
| Tests | `pytest` + SQLite in-memory |

## Layered design

```
router → service → repository → SQLAlchemy → Oracle ADB
```

- **Routers** are thin: parse the request, pull `CurrentUser` / `CurrentFamily` from
  dependencies, delegate to a service, map to a Pydantic DTO.
- **Services** are stateless: they receive the `Session` and `family_id` per call and
  hold the business logic.
- **Repositories** are DB-only: read/write queries, always scoped by `family_id` for
  tenant-owned data.

## Domains

```
app/
├── main.py                 # FastAPI app, router registration
├── core/
│   ├── config.py           # pydantic-settings (env / .env, wallet, JWT, Redis)
│   ├── database.py         # Base + lazy engine (get_engine) + get_session dependency
│   ├── security.py         # bcrypt hashing + JWT create/decode
│   ├── deps.py             # SessionDep, CurrentUser, CurrentFamily
│   └── celery_app.py       # Celery app (Redis broker)
└── domains/
    ├── auth/               # register / login / me
    ├── users/              # User + Family models, UserRole (owner/member)
    ├── invitations/        # invite / accept / revoke (owner-only)
    ├── wallets/            # wallets + derived balance
    ├── transactions/       # expense / income
    ├── dashboard/          # family totals
    └── health/             # ADB connectivity probe
```

Each domain is a vertical slice: `router.py / service.py / repository.py / schemas.py /
models.py` (plus `tasks.py` for Celery once jobs land).

## Tenant scope — `get_current_family`

`app/core/deps.py` exposes `CurrentFamily` (an `int family_id` resolved from the JWT /
current user). Pass it into every service/repository call that reads or writes
family-owned data. A query that touches a tenant table without a `family_id` filter is a
bug. Cross-family isolation is covered by tests (see [[Testing]]).

## Roles & membership

A `User` belongs to one family and has a `role` (`owner` / `member`). The person who
registers a family becomes its `owner`. Only an owner can create / list / revoke
invitations. See [[API-Reference]].

## Admin panel (`/admin`)

A server-rendered (Jinja2 + signed-cookie session) **super-admin** console, separate from the
JWT API and the Flutter web app. `setup_admin(app)` (`app/domains/admin/router.py`) is wired in
`main.py` **before** the SPA `StaticFiles` mount, so `/admin*` takes precedence over the catch-all.

- **Identity:** a `users.is_superadmin` flag, **independent of** the family `owner`/`member`
  role. An admin is a `users` row with `family_id = NULL` + `is_superadmin = 1`, created only via
  the bootstrap CLI `python -m app.scripts.create_admin` — never through the public API.
- **Auth:** a Starlette `SessionMiddleware` cookie signed with `ADMIN_SESSION_SECRET`, storing
  only the admin's `rid`; `require_admin` re-checks `is_superadmin and not is_deleted` on every
  request. POST forms carry a session CSRF token.
- **Cross-tenant:** `AdminRepository` intentionally bypasses the `family_id` boundary — the only
  repository allowed to, and only behind `require_admin`. Every mutation is written to
  `admin_audit_log` (actor / action / target / detail).
- **UI (structure in `base.html` / `shell.html`, styling in `styles/*.scss`):** styles are
  authored as SCSS partials in `app/domains/admin/styles/` and compiled with **libsass** to
  `static/admin.css` once at startup (`setup_admin`), served at `/admin/static/` with a
  cache-busting hash; the compiled CSS is a git-ignored artifact. The UI is responsive —
  collapsible grouped icon sidebar that
  becomes an off-canvas drawer on mobile; tables use a self-contained (no-CDN) datatable enhancer
  (`class="dt"`) giving a page-size selector + per-column sort + search + pagination; **every admin
  table is a `dt`** (one consistent style, no bespoke server-side pagination — large tables load up
  to a cap and page client-side). Pages also get a breadcrumb + flash messages. Pages: dashboard,
  **user management** (detail/edit/soft-delete/restore/reset-password/
  unlink-Google, **create**, and **soft-delete** [flag only — admin never removes real data]),
  **transaction CRUD** per wallet + a global transactions
  view, **family management** (rename / soft-delete / restore, members + wallets,
  category & budget CRUD), wallet rename/delete, and the Audit log. Admin transaction writes **reuse the app's money
  logic** (`TransactionRepository`, integer minor units, derived balances) and only bypass the
  tenant guard; transfers are delete-only (both legs). An Ops **Dependencies** panel
  (`/admin/dependencies`) reads GitHub Dependabot alerts for both repos via a `GITHUB_TOKEN` secret
  (cached 1h), surfacing outdated / vulnerable libraries without leaving the admin.

## Lazy database engine

`app.core.database.get_engine()` builds the Oracle engine on first use, not at import
time. Importing the app therefore needs no Oracle driver — the SQLite test suite runs
without `oracledb`, and the real connection opens only when a request needs it. Don't
move engine creation to module top level.

## Async

Currently sync end-to-end on purpose (FastAPI threadpool + SQLAlchemy sync). If async is
ever adopted it must be all the way down — no sync-over-async.
