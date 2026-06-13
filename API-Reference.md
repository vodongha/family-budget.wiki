# API Reference

Base URL (local): `http://localhost:8000`. Interactive docs at `/docs`.

All endpoints except `/health`, `/`, `/auth/register`, `/auth/login`, and
`/invitations/accept` require a `Bearer` JWT. Tenant-owned data is scoped by the
`family_id` in the token.

## Health

| Method | Path | Notes |
|---|---|---|
| GET | `/health` | Runs `SELECT 1 FROM dual`; `{status, database, error}` |
| GET | `/` | App + env info |

## Auth

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/auth/register` | `{email, password, display_name, family_name, phone?}` | Creates a family + its **owner**. `phone` optional (E.164, validated, unique) |
| POST | `/auth/login` | form `username` (=email) + `password` | Returns `{access_token}`. Soft-deleted accounts cannot log in |
| POST | `/auth/google` | `{id_token}` | Verifies a Google ID token; links it to an existing email or creates a new family + owner. Returns `{access_token}`. Needs `GOOGLE_CLIENT_ID` set |
| GET | `/auth/me` | — | Current user incl. `role` and `phone` |
| PATCH | `/auth/me` | `{display_name, phone}` | Update display name + optional **phone** (E.164; always sent, blank clears). `422` invalid, `409` duplicate |
| DELETE | `/auth/me` | — | **Self-service account deletion** (Google Play policy). `204`. Soft-deletes immediately; a scheduled 30-day job purges the data. Owner with other members → `409` (transfer first); a sole owner also deletes the family |

### Account deletion & data retention

Deletion is **soft-delete + scheduled purge**, satisfying both the in-app deletion and the
data-removal parts of Google Play's policy:

- `DELETE /auth/me` sets `is_deleted` + `deleted_at`. Login and token validation reject the
  account immediately (401).
- A daily job (`app/domains/account/maintenance.py`, Celery Beat) purges data after 30 days:
  a fully-deleted **family** is hard-deleted with all its data; a **member** in a still-active
  family is **anonymised** (PII scrubbed) because shared transactions reference their row.

## Members & ownership

| Method | Path | Body | Notes |
|---|---|---|---|
| GET | `/members` | — | Active members of the caller's family: `[{rid, display_name, email, phone?, role}]` |
| POST | `/families/transfer-ownership` | `{target_rid}` | **Owner-only**. Makes `target_rid` the owner; the caller becomes a member (single-owner). `404` if target isn't an active member, `400` if it's yourself |

## Invitations (owner-only, except accept)

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/invitations` | `{email?, phone?, role?}` | Owner invites by **email or phone** (at least one). If the contact matches an **existing account** the response is `in_app: true` (delivered in-app, see below); otherwise a link invite. `409` if the account is already in this family |
| GET | `/invitations` | — | List the family's invitations (incl. `in_app`) |
| GET | `/invitations/{token}` | — | **Public** — the invite landing page reads this: `{family_name, role, status, email?}` |
| POST | `/invitations/accept` | `{token, password, display_name, email?}` | Public; creates a **new** invitee's user + auto-login JWT. `email` required for phone-only invites |
| DELETE | `/invitations/{rid}` | — | Owner revokes a pending invitation |

### In-app invites (existing accounts)

Delivered to the matched account instead of a link — accepted in one tap, with consent.

| Method | Path | Notes |
|---|---|---|
| GET | `/invitations/inbox` | Pending invites for the signed-in account: `[{rid, family_name, invited_by, role}]` |
| POST | `/invitations/{rid}/accept-existing` | Joins the inviting family; returns a fresh `{access_token}`. Their now-empty old family is soft-deleted. `409` if they own a family with other members (transfer ownership first) |
| POST | `/invitations/{rid}/decline` | Dismisses the invite |

## Statistics

| Method | Path | Returns |
|---|---|---|
| GET | `/stats/monthly?months=N` | `[{month: "YYYY-MM", income, expense}]` for the last `N` months (clamped 1–24), oldest first |

## Wallets

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/wallets` | `{name}` | Balance starts at 0 |
| GET | `/wallets` | — | List with derived balances |
| GET | `/wallets/{rid}` | — | One wallet + balance |

## Transactions

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/transactions` | `{wallet_rid, type, amount, note?, occurred_on?}` | `type` ∈ `expense`/`income`; `amount` > 0 (đồng); `occurred_on` defaults to today |
| GET | `/transactions` | query `wallet_rid?`, `limit?` (1–500) | Newest first |

## Dashboard

| Method | Path | Returns |
|---|---|---|
| GET | `/dashboard/summary` | `{total_income, total_expense, net_balance, wallet_count, wallets:[{rid,name,balance,created_at}]}` |

## Common errors

| Status | When |
|---|---|
| 401 | Missing/invalid token |
| 403 | Non-owner attempts an owner-only action |
| 404 | Wallet/invitation not found **in this family** (also covers cross-family access) |
| 409 | Email/phone already in use · duplicate pending invitation · already a family member · owner must transfer ownership before leaving/deleting |
| 422 | Validation (e.g. `amount <= 0`, bad email, invalid phone number) |
