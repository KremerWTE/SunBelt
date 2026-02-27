# Claude Code Directives — SunBelt

**Welcome!** This file directs you to the correct startup directives for this project.

---

## Start Here

### For Every Claude Code Session:

1. **Read the startup directive first:**
   - **Location:** `.claude/SESSION_STARTUP_DIRECTIVE.md`
   - **Purpose:** Startup protocol, branch safety, and session workflow

2. **Follow the protocol:**
   - The SESSION_STARTUP_DIRECTIVE will guide you through the rest
   - Do NOT read files randomly — follow the directive's instructions

---

## Available Directives

All directives are located in the `.claude/` directory:

- **SESSION_STARTUP_DIRECTIVE.md** — Start here! Startup protocol and modes
- **FILE_ORGANIZATION_DIRECTIVE.md** — Where to put files
- **git-workflow-directive.md** — Git safety rules and commit standards
- **SESSION_SUMMARY_TEMPLATE.md** — End-of-session documentation template

---

## CRITICAL DIRECTIVES — MUST FOLLOW

### Git Safety — MANDATORY at Every Startup

**Branch Safety Check (REQUIRED FIRST STEP):**
```bash
git branch --show-current
```

**Protected Branches — NO COMMITS WITHOUT EXPLICIT USER PERMISSION:**
- `main`, `master`
- Any branch containing: `beta`, `stage`, `staging`, `production`, `prod`, `deploy`, `release`

**Active Dev Branch:** `kremer-dev`

**Remote:** `https://github.com/KremerWTE/SunBelt.git`

**If on protected branch → IMMEDIATELY create or switch to dev branch:**
```bash
git checkout -b kremer-dev
# OR
git checkout -b feature/[NAME]
```

### Git Prohibitions — NEVER Without User Confirmation

- Force push (`--force`, `-f`)
- Commit to protected branches
- Delete remote branches
- Amend pushed commits
- Add AI co-author attribution ("Co-Authored-By: Claude")
- Commit secrets or credentials

### Git Requirements — ALWAYS Required

- Conventional commit format: `type(scope): description`
  - Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `ci`, `style`
- Push all commits at session end
- Verify `git status` before ending session

### File Organization — MANDATORY

**Root Files (Allowed ONLY):**
- `README.md`, `MASTER_TODO.md`, `NEXT_STEPS.md`, `PROJECT_STRUCTURE.md`, `CLAUDE.md`
- Build files, config files (`.gitignore`, `.editorconfig`)
- `LICENSE`, `CHANGELOG.md`, `CONTRIBUTING.md`

**Documentation (Categorize by PURPOSE):**
- Reports → `docs/reports/`
- Setup → `docs/setup/`
- Guides → `docs/guides/`
- Reference → `docs/reference/`
- Architecture → `docs/architecture/`

**Session Notes (MANDATORY pattern):**
- `sessions/recent/YYYY-MM-DD_description.md`

**NEVER commit:** `.claude/settings.local.json`

### Session End Protocol — MANDATORY

1. Update `NEXT_STEPS.md` (if significant work completed)
2. Update `MASTER_TODO.md` (if major work or phase completion)
3. Create session summary in `sessions/recent/YYYY-MM-DD_description.md`
4. Push all commits to `kremer-dev`
5. Verify `git status` is clean

---

**Version:** v1.0
**Last Updated:** 2026-02-27
**Repo:** https://github.com/KremerWTE/SunBelt.git
**Dev Branch:** kremer-dev
