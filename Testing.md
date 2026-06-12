# Testing

## Approach

- **Framework:** `pytest`. Plain `assert` (no extra assertion library).
- **Pure logic** (auth, balances, validation, scope) runs against **SQLite in-memory** —
  fast, no Oracle, no `oracledb` install needed. `tests/conftest.py` builds the engine and
  overrides the `get_session` dependency; an `auth_headers` fixture registers a family +
  owner and returns a `Bearer` header.
- **Oracle-specific behaviour** (sequences, `Identity`, locking, Oracle Text) is verified
  against ADB directly — SQLite cannot prove it.

```bash
pytest                 # full suite (SQLite)
ruff check app tests   # lint
```

## What's covered

| File | Covers |
|---|---|
| `test_health.py` | `/health` responds, root |
| `test_auth.py` | register / login / me, duplicate email, bad password |
| `test_wallets.py` | create/list, zero start balance, auth required, unknown wallet 404 |
| `test_transactions.py` | income/expense → derived balance, `amount > 0`, unknown wallet 404, dashboard totals |
| `test_invitations.py` | owner role on register, invite→accept joins same family, member can't invite, bad token 404, **cross-family isolation**, revoke |

## Why SQLite is necessary but not sufficient

SQLite hides Oracle constraints (it auto-increments integer PKs, so a missing `Identity()`
slips through). For schema / identity / locking changes, also exercise the path against
ADB — e.g. with a short `TestClient(app)` script after `$env:WALLET_DIR` is pointed at the
local wallet (see [[Connection-and-Wallet]]).

## CI

`.github/workflows/ci.yml` runs `ruff check` + `pytest` on pushes and PRs to `master`.
Tests use SQLite, so CI needs no ADB wallet or secrets.
