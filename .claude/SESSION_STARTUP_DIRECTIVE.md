# Session Startup Directive — SunBelt

**Purpose:** Startup protocol for every new session on this repository
**Status:** MANDATORY — execute at the start of every session
**Version:** 1.0

---

## Session Startup Protocol

### Step 1: Verify Project Context and Branch Safety

```bash
pwd
git branch --show-current
git status
```

**Expected:**
- Working directory: `C:\Users\Chris Kremer\Documents\GitHub\SunBelt`
- Active dev branch: `kremer-dev` (or feature branch)
- Remote: `https://github.com/KremerWTE/SunBelt.git`

**Protected Branches (NO DIRECT COMMITS):**
- `main` or `master`
- Any branch containing: `beta`, `stage`, `staging`, `production`, `prod`, `deploy`, `release`

**If on protected branch, STOP and warn the user before proceeding.**

**Correct dev branch:**
```bash
git checkout kremer-dev
# OR for new feature work:
git checkout -b feature/[NAME]
```

---

### Step 2: Sync with Remote

```bash
git fetch origin
CURRENT_BRANCH=$(git branch --show-current)
git pull origin $CURRENT_BRANCH
```

_If the remote does not yet exist, skip this step and note it in the startup summary._

---

### Step 3: Load Project Context

Read in order:

1. **`NEXT_STEPS.md`** — immediate priorities (Quick Mode: read this only)
2. **`MASTER_TODO.md`** — overall completion and critical items
3. **`CLAUDE.md`** — project-specific rules and constraints

---

### Step 4: Check Build Status

Run the appropriate build command for the current tech stack:

```bash
# Node.js / JavaScript
npm install && npm run build

# Python
pip install -r requirements.txt

# .NET / C#
dotnet build

# Generic (if no build system yet)
echo "No build system configured yet — skip this step"
```

**Expected:** 0 errors (warnings acceptable)

_If no build system is configured, note it in the startup summary._

---

### Step 5: Present Session Startup Summary

```
# Session Startup — SunBelt

**Branch:** [current branch]
**Branch Status:** [Safe / Protected — needs confirmation]
**Remote Sync:** [✅ Up to date / ⚠️ Behind / ⚠️ Not yet configured]
**Last Session:** [date from sessions/ or "No previous session found"]

## Context Loaded
- NEXT_STEPS.md reviewed
- MASTER_TODO.md checked
- CLAUDE.md reviewed
- Build status: [0 errors / X warnings / Not configured]

## Current State
- Project phase: [Phase X from MASTER_TODO.md]
- Phase completion: [% from MASTER_TODO.md]
- Critical tasks: [top 2-3 items from NEXT_STEPS.md]
- Recent accomplishments: [from last session]

## Recommended Next Steps
1. [Highest priority from NEXT_STEPS.md]
2. [Second priority]
3. [Third priority]

What would you like to focus on this session?
```

---

## Project Overview

**Project:** SunBelt
**Repo:** https://github.com/KremerWTE/SunBelt.git
**Active Dev Branch:** `kremer-dev`
**Tech Stack:** TBD — confirm at project start

**Key directories:**
- `data/` — data files and imports
- `docs/` — project documentation
- `scripts/` — utility and automation scripts
- `sessions/` — session notes
- `src/` — source code
- `.claude/` — Claude Code directives
- `.github/` — GitHub configuration

**Key root files:**
- `CLAUDE.md` — project rules and entry point
- `MASTER_TODO.md` — task tracking
- `NEXT_STEPS.md` — immediate priorities
- `PROJECT_STRUCTURE.md` — directory layout reference
- `.gitignore` — git exclusion rules

---

## Critical Rules

### Git Workflow

**ALLOWED:**
- Commit to `kremer-dev` or feature branches
- Create PRs to `main` from `kremer-dev` or feature branches

**FORBIDDEN (without explicit user confirmation):**
- Direct commits to `main` or `master`
- Force push to any branch
- Delete remote branches

### Commit Standards

**DO:**
- Use conventional commit format: `type(scope): description`
  - Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `ci`, `style`
- Keep commits focused and atomic
- Explain WHY, not just WHAT

**NEVER:**
- Add "Co-Authored-By: Claude" or any AI attribution
- Commit secrets or credentials
- Commit `.claude/settings.local.json`

### Security-Sensitive Files
- `.env` — environment variables (never commit)
- Any file containing API keys, tokens, or passwords
- `appsettings.Production.json` (if .NET project)

---

## Session End Protocol

After significant work:

1. **Update** `NEXT_STEPS.md` — mark completed items, add new priorities
2. **Update** `MASTER_TODO.md` — if tasks changed or completion % shifted
3. **Write** session summary: `sessions/recent/YYYY-MM-DD_brief-description.md`
4. **Commit** staged changes with conventional commit message
5. **Push** to `kremer-dev` (REQUIRED)
6. **Update** project MEMORY.md → "Top Priorities for Next Session"

---

## Quick Verification Checklist

- [ ] Current branch identified and safety checked
- [ ] On `kremer-dev` or safe feature branch
- [ ] Synced with remote (git pull completed)
- [ ] NEXT_STEPS.md reviewed
- [ ] MASTER_TODO.md and CLAUDE.md checked
- [ ] Build verified (if applicable)
- [ ] Session startup summary presented to user

---

**Created:** 2026-02-27
**Version:** 1.0
**Project:** SunBelt
**Repo:** https://github.com/KremerWTE/SunBelt.git
**Dev Branch:** kremer-dev
