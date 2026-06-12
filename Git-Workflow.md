# Git Workflow

## Branches

- Default branch: `master`. History from the previous project (`htford`) is intentionally
  kept (the repo was renamed, not recreated).
- Real work: `feature/short-description` or `bug/short-description` off `master`; PR into
  `master`; merge with a **merge commit** (no squash/rebase).
- Early scaffolding has used direct pushes to `master`; prefer PRs once the app is in real
  use.

## Author identity

This is a **personal** repo — commits must use the personal identity, never the cisbox
company email (the machine's global git config defaults to the company email, so set it
locally per clone):

```bash
git config --local user.name "vodongha"
git config --local user.email "vodongha@hotmail.com"
```

## AI-assisted commits

Commits made with AI assistance are **authored by Claude**, with the personal identity as
committer (so the push still goes through the `vodongha` account):

```bash
git commit --author="Claude Opus 4.8 <noreply@anthropic.com>" -m "..."
# committer stays vodongha <vodongha@hotmail.com> (from local config)
```

## CI

`.github/workflows/ci.yml` runs `ruff check` + `pytest` (SQLite, no ADB) on pushes and PRs
to `master`. Keep it green.

## Gotchas

- PyPI package is **`oracledb`**, not `python-oracledb`.
- Use the **`bcrypt`** library directly — not `passlib` (broken with bcrypt 5.x).
- Oracle integer PKs need explicit **`Identity()`** (see [[Database-and-Migrations]]).
- `wallet/` and `.env` are gitignored — verify with `git status --ignored` before
  committing config.
