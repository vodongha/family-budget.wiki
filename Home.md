# Family Budget — Wiki

Multi-member household expense tracker. A family shares wallets and records
income/expense together, scoped per family (`family_id`).

- **Repo:** https://github.com/vodongha/family-budget
- **Backend:** FastAPI + SQLAlchemy 2.0 + Oracle ADB (`oracledb` thin mode)
- **Mobile:** Flutter — *in progress*

---

## Pages

| Page | Description |
|---|---|
| [[Architecture]] | Layered design, tech stack, domains, tenant scope |
| [[Connection-and-Wallet]] | ADB thin-mode connection, wallet, env, `/health` |
| [[Database-and-Migrations]] | Alembic, Identity PKs, Oracle gotchas |
| [[API-Reference]] | Endpoint reference per domain |
| [[Testing]] | pytest (SQLite) + live ADB verification |
| [[Git-Workflow]] | Branches, identity, commit attribution, CI |

---

## Quick start

```bash
git clone https://github.com/vodongha/family-budget.git
cd family-budget
cp .env.example .env            # fill ORACLE_PASSWORD + WALLET_PASSWORD
# put the unzipped ADB wallet under ./wallet/  (gitignored)
docker compose up --build
curl http://localhost:8000/health
```

See [[Connection-and-Wallet]] for the wallet setup and [[Architecture]] for the layout.

---

## Money rules (non-negotiable)

- Amounts are integer minor units (đồng) — never `float`; direction comes from the
  transaction `type`.
- Wallet balance is **derived** from transactions, never stored stale.
- Every scoped query filters by **`family_id`** (the tenant boundary).
- Identifiers: numeric `id` (Oracle `Identity()` PK) + `rid` ULID (external).
