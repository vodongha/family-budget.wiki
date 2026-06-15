# API Reference

Base URL (local): `http://localhost:8000`. Interactive docs at `/docs`.

All endpoints except `/health`, `/`, `/privacy`, `/auth/register`, `/auth/login`, and
`/invitations/accept` require a `Bearer` JWT. Tenant-owned data is scoped by the
`family_id` in the token.

## Health & meta

| Method | Path | Notes |
|---|---|---|
| GET | `/health` | Runs `SELECT 1 FROM dual`; `{status, database, error}` |
| GET | `/` | App + env info |

## Legal

| Method | Path | Notes |
|---|---|---|
| GET | `/privacy?lang=vi\|en` | Public, no-auth bilingual **privacy policy** as HTML (default `vi`). The Google Play store-listing URL (`https://famo.io.vn/privacy`); the app also embeds it in an in-app WebView. |

## Auth

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/auth/register` | `{email, password, display_name, family_name?, phone?}` | Creates an **account**. `family_name` **optional** — omit to register without a family (create/join one later via `POST /families`); supply it to create + own a family in one step. `phone` optional (E.164, validated, unique). Email stored lowercased |
| POST | `/auth/login` | form `username` (=email) + `password` | Returns `{access_token}`. Email matched case-insensitively. Soft-deleted accounts cannot log in |
| POST | `/auth/google` | `{id_token}` | Verifies a Google ID token; links to an existing account by email (**case-insensitive**) or creates a new account with **no family**. Returns `{access_token}`. Needs `GOOGLE_CLIENT_ID` set |
| POST | `/families` | `{name}` | Create a family for the signed-in **family-less** account → owner + seeded categories. Returns a fresh `{access_token}` (new family scope). `409` if already in a family |
| POST | `/auth/change-password` | `{current_password?, new_password}` | Change the password (`current_password` required), or **set the first** for a Google-only account (omit it). `204`; `400` if current is wrong |
| GET | `/auth/me` | — | Current user incl. `role`, `phone`, `has_family`, `has_password` |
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
| PATCH | `/families` | `{name}` | Rename the family (**owner-only**) → `{name}` |
| DELETE | `/families` | — | Delete the family + its **shared** data (**owner-only, only when sole member**; `409` otherwise). Personal data is kept. Returns a fresh `{access_token}` (family-less) |
| POST | `/families/leave` | — | Leave the family (personal data kept). Owner with other members → `409`. Returns a fresh `{access_token}` |
| DELETE | `/families/members/{rid}` | — | **Owner** removes a member (their personal data stays). `404` if not a member, `400` on self. `204` |

> **Personal without a family.** `wallets.family_id` / `transactions.family_id` are nullable. A
> personal wallet is owned by the user and needs no family; the personal scope works for a
> family-less account. The family scope (shared wallets) requires a family. Wallet/transaction/
> dashboard/stats endpoints use an *optional* family.

## Invitations (any member; accept is public)

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/invitations` | `{email?, phone?, role?}` | **Any family member** invites by **email or phone** (at least one); the invitee joins as `member`. If the contact matches an **existing account** the response is `in_app: true` (delivered in-app, see below); otherwise a link invite. `409` if the account is already in this family |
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

All scope-aware via `?scope=all|family|personal`.

| Method | Path | Returns |
|---|---|---|
| GET | `/stats/monthly?months=N&scope=` | `[{month: "YYYY-MM", income, expense}]` for the last `N` months (clamped 1–24), oldest first |
| GET | `/stats/by-category?kind=expense\|income&months=N&scope=` | Per-category totals sorted by amount desc; uncategorized folds into one bucket (`category_rid` null, `default_key` `"uncategorized"`) |

## Categories

| Method | Path | Body | Notes |
|---|---|---|---|
| GET | `/categories` | — | Family's categories (income + expense) |
| POST | `/categories` | `{name, kind, icon?, color?}` | `kind` ∈ `expense`/`income` |
| PATCH | `/categories/{rid}` | `{name?, icon?, color?, is_archived?}` | |
| DELETE | `/categories/{rid}` | — | Transactions keep their data (category set null) |

## Wallets

A wallet is **family** (shared) or **personal** (private to its creator). Reads accept
`?scope=all|family|personal`.

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/wallets` | `{name, visibility?, icon?, color?}` | `visibility` ∈ `family` (default) / `personal`. `icon` (emoji) + `color` (hex) optional |
| GET | `/wallets?scope=` | — | List with derived balances (caller's visible wallets); each carries `icon`/`color` + `created_by_me` |
| GET | `/wallets/{rid}` | — | One wallet + balance (404 if not visible) |
| PATCH | `/wallets/{rid}` | `{name?, icon?, color?}` | Edit name/icon/color. Family wallet: owner **or creator**; personal: its owner. Visibility immutable |
| DELETE | `/wallets/{rid}` | — | Cascades its transactions. Family wallet: owner **or creator**; personal: its owner |

Each wallet records its creator (`created_by_user_id`); the response exposes `created_by_me` so a client can show edit/delete to the creator of a shared wallet, not only the family owner. Wallets created before this field have an unknown creator and stay owner-managed.

## Transactions

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/transactions` | `{wallet_rid, type, amount, note?, category_rid?, occurred_on?}` | `type` ∈ `expense`/`income`; `amount` > 0 (đồng); `occurred_on` defaults to today |
| GET | `/transactions` | query `wallet_rid?`, `scope?`, `limit?` (1–500), `type?`, `category_rid?`, `date_from?`, `date_to?` | Newest first; may include `transfer_in`/`transfer_out` legs |
| PATCH | `/transactions/{rid}` | same as POST | Full update (only if its wallet is visible to you) |
| DELETE | `/transactions/{rid}` | — | `204` |

## Budgets

Monthly per-category spending limit (family-level; one per category).

| Method | Path | Body | Notes |
|---|---|---|---|
| GET | `/budgets` | — | `[{rid, category, amount, spent}]` — `spent` is current-month over family wallets |
| POST | `/budgets` | `{category_rid, amount}` | `409` if the category already has a budget |
| PATCH | `/budgets/{rid}` | `{amount}` | |
| DELETE | `/budgets/{rid}` | — | `204` |

## Transfers

Move money between two of the family's wallets (two linked legs; excluded from income/expense
totals & statistics, included in wallet balances).

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/transfers` | `{from_wallet_rid, to_wallet_rid, amount, note?, occurred_on?}` | `400` if same wallet; `404` if a wallet isn't visible |
| DELETE | `/transfers/{group_rid}` | — | Removes both legs |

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
