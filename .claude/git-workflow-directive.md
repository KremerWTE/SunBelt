# Git Workflow Directive — SunBelt

**Purpose:** Git safety rules and commit standards
**Version:** v1.0
**Enforcement:** MANDATORY

---

## Repository Details

- **Remote:** https://github.com/KremerWTE/SunBelt.git
- **Active Dev Branch:** `kremer-dev`
- **Protected Branches:** `main`, `master`, and any branch with `beta`, `stage`, `staging`, `production`, `prod`, `deploy`, `release`

---

## Branch Safety — MANDATORY Every Session

```bash
# Step 1: Check current branch
git branch --show-current

# Step 2: Sync with remote
git fetch origin
git pull origin $(git branch --show-current)
```

**If on protected branch → switch to kremer-dev:**
```bash
git checkout kremer-dev
```

---

## Allowed Actions

- Commit to `kremer-dev` or feature branches
- Create PRs to `main` from `kremer-dev` or feature branches
- Push to `kremer-dev` (REQUIRED at session end)

---

## FORBIDDEN — Never Without Explicit User Confirmation

- Force push (`--force`, `-f`) to any branch
- Direct commits to `main` or `master`
- Delete remote branches
- Amend pushed commits (`--amend` after `git push`)
- Add "Co-Authored-By: Claude" or any AI attribution
- Commit secrets, credentials, or `.env` files
- Commit `.claude/settings.local.json`
- Skip hooks (`--no-verify`)

---

## Commit Standards

**Format:** `type(scope): description`

**Types:**
- `feat` — new feature
- `fix` — bug fix
- `docs` — documentation only
- `refactor` — code restructure (no new feature or bug fix)
- `perf` — performance improvement
- `test` — adding or fixing tests
- `chore` — build, tooling, dependencies
- `ci` — CI/CD changes
- `style` — formatting (no logic changes)

**Rules:**
- Minimum 10 characters in description
- Explain WHY, not just WHAT
- Keep commits focused and atomic

**Examples:**
- ✅ `feat(auth): add JWT token refresh to prevent session expiry`
- ✅ `fix(data): correct date parsing for ISO 8601 timestamps`
- ✅ `docs(setup): add database connection setup guide`
- ❌ `update stuff` (too vague)
- ❌ `Co-Authored-By: Claude` (forbidden)

---

## Session End — MANDATORY Push

```bash
git status                          # Verify clean or staged
git add [specific files]           # Stage specific files only
git commit -m "type(scope): msg"   # Commit with conventional format
git push origin kremer-dev         # Push to dev branch
git status                          # Verify clean
```

---

## PR Workflow

When creating a PR to `main`:
1. Ensure `kremer-dev` is up to date: `git pull origin main`
2. Resolve any conflicts
3. Push final state: `git push origin kremer-dev`
4. Create PR via GitHub: https://github.com/KremerWTE/SunBelt/pulls

---

**Version:** v1.0 | **Project:** SunBelt | **Branch:** kremer-dev
