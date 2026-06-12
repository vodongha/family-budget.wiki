# Connection & Wallet

The backend connects to Oracle ADB with `oracledb` in **thin mode** — no Oracle Instant
Client required. mTLS is established from the downloaded wallet.

## How thin mode uses the wallet

Thin mode reads **`ewallet.pem`** and decrypts it with the **wallet password** (set when
the wallet was downloaded). It does **not** use `cwallet.sso` (that is for thick mode /
other clients). A missing or blank `WALLET_PASSWORD` means no connection.

`app/core/database.py` passes these to the driver:

| connect arg | source (`.env`) |
|---|---|
| `user` | `ORACLE_USER` (`ADMIN`) |
| `password` | `ORACLE_PASSWORD` |
| `dsn` | `ORACLE_DSN` — a TNS alias from `wallet/tnsnames.ora` (e.g. `vodongha_tp`, OLTP) |
| `config_dir` + `wallet_location` | `WALLET_DIR` |
| `wallet_password` | `WALLET_PASSWORD` |

## WALLET_DIR differs by run target

- **Docker:** `/app/wallet` — compose mounts `./wallet` there read-only. This is the
  `.env` value.
- **Local (uvicorn / pytest helper):** point the env var at the absolute local `wallet/`
  path; environment variables override `.env` in pydantic-settings.
  - PowerShell: `$env:WALLET_DIR = "$PWD\wallet"`
  - bash: `export WALLET_DIR="$PWD/wallet"`

## Verify connectivity first

`GET /health` runs `SELECT 1 FROM dual` and returns `{status, database, error}`. A green
`/health` means the wallet + thin-mode config is correct — this is the single biggest
infra risk, so check it before building features.

## Secrets — never commit

`.gitignore` excludes `wallet/`, `.env`, `.env.*` (except `.env.example`), and key
material (`*.sso`, `*.pem`, `*.p12`, `*.jks`). Before committing config changes, confirm
with `git status --ignored` that `wallet/` and `.env` are ignored.

- Real secrets live only in `.env` locally / container secrets in deploy — never in code,
  never in `.env.example` (placeholders only).
- The wallet password cannot be recovered. If lost, re-download the wallet from the OCI
  console with a new password and overwrite `wallet/`; the DSN is unchanged so `.env`
  needs no edit.
