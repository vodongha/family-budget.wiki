# Git Workflow

Two long-lived branches, mirroring the `vodongha-personal` setup.

```
feature/* ──┐
bug/*    ──→  develop  →  PR → develop (merged)  →  PR → master  →  Fly.io auto-deploy
                                                                          ↓
hotfix/* ──────────────────────────────────────────────→  PR → master    ↓
                                                                    develop ← auto-synced by sync-develop.yml
```

## Branch rules

| Branch type | Base branch | PR target | When to use |
|---|---|---|---|
| `feature/short-description` | `develop` | `develop` | New feature |
| `bug/short-description` | `develop` | `develop` | Non-urgent bug fix |
| `hotfix/short-description` | `master` | `master` | Urgent production fix |

**`master` is production-only — never commit directly.** All feature/bug work goes through
`develop` first; merging `develop → master` triggers the Fly.io deploy. Hotfixes bypass `develop`
and go straight to `master`; `develop` picks them up via auto-sync.

Default branch is `master`. History from the previous project (`htford`) is intentionally kept
(the repo was renamed, not recreated).

## Feature / bug workflow

```bash
# 1. Branch from develop
git checkout develop && git pull origin develop
git checkout -b feature/my-feature   # or bug/my-fix

# 2. Make changes, commit, push
git add <files>
git commit -m "short description"
git push origin feature/my-feature

# 3. PR: feature → develop
gh pr create --title "Add my feature" --base develop --head feature/my-feature

# 4. After it merges into develop → open the release PR: develop → master
gh pr create --title "Release: description" --base master --head develop

# 5. Merge develop → master → Fly.io auto-deploys
# 6. sync-develop.yml auto-syncs develop ← master (no action needed)
```

## Hotfix workflow

```bash
git checkout master && git pull origin master
git checkout -b hotfix/urgent-fix
# ...commit, push...
gh pr create --title "Fix: urgent description" --base master --head hotfix/urgent-fix
# Merge → Fly.io auto-deploys → develop auto-syncs.
```

## CI / CD

- [`ci.yml`](https://github.com/vodongha/family-budget/blob/master/.github/workflows/ci.yml) —
  `ruff check` + `pytest` (SQLite, no ADB) on **pushes to `develop`** and **PRs to `master`**.
- [`deploy.yml`](https://github.com/vodongha/family-budget/blob/master/.github/workflows/deploy.yml)
  — re-runs ruff + pytest then `flyctl deploy --remote-only` on **push to `master`**.
- [`sync-develop.yml`](https://github.com/vodongha/family-budget/blob/master/.github/workflows/sync-develop.yml)
  — merges `master → develop` after each deploy.
- Dependabot PRs (NuGet/pip/actions) target `master`; `dependabot-auto-merge.yml` merges them once
  CI is green.

Keep CI green.

## Author identity

This is a **personal** repo — commits must use the personal identity, never the cisbox company
email (the machine's global git config defaults to the company email, so set it locally per clone):

```bash
git config --local user.name "vodongha"
git config --local user.email "vodongha@hotmail.com"
```

## AI-assisted commits

AI-assisted commits are **authored by `vodongha`** with **Claude as the committer** (so the push
still goes through the `vodongha` account):

```bash
GIT_COMMITTER_NAME="Claude Opus 4.8" GIT_COMMITTER_EMAIL="noreply@anthropic.com" \
  git commit --author="vodongha <vodongha@hotmail.com>" -m "..."
```

## Conventions

- PR title: short imperative phrase ("Add wallet transfers", "Fix purge job crontab").
- Merge with a **merge commit** (no squash, no rebase).

## Gotchas

- PyPI package is **`oracledb`**, not `python-oracledb`.
- Use the **`bcrypt`** library directly — not `passlib` (broken with bcrypt 5.x).
- Oracle integer PKs need explicit **`Identity()`** (see [[Database-and-Migrations]]).
- `wallet/` and `.env` are gitignored — verify with `git status --ignored` before committing config.
