# File Organization Directive — SunBelt

**Purpose:** Ensure clean project structure and proper file placement
**Version:** v1.0
**Enforcement:** MANDATORY

---

## Core Principle

**Minimal Project Root** — Keep root directory clean and organized.

**Rule:** NEVER create files in project root without checking allowed list first.

---

## Allowed in Project Root

**Configuration & Build:**
- `package.json`, `package-lock.json`, `pom.xml`, `build.gradle`, etc.
- `.gitignore`, `.gitattributes`, `.editorconfig`
- Docker files: `Dockerfile`, `docker-compose.yml`
- CI/CD: `.github/`, `azure-pipelines.yml`

**Documentation (Root Level Only):**
- `README.md` — Project overview
- `MASTER_TODO.md` — Task tracking
- `NEXT_STEPS.md` — Immediate next actions
- `PROJECT_STRUCTURE.md` — Repository structure
- `CLAUDE.md` — Claude Code entry point
- `LICENSE`, `CHANGELOG.md`, `CONTRIBUTING.md`

**Everything Else → Subdirectories**

---

## Required Directory Structure

### 1. Documentation — `docs/`

| Purpose | Directory | Examples |
|---------|-----------|----------|
| Reports | `docs/reports/` | Analysis, metrics, decisions |
| Setup | `docs/setup/` | Installation, configuration |
| Guides | `docs/guides/` | How-tos, tutorials |
| Reference | `docs/reference/` | API docs, specs |
| Architecture | `docs/architecture/` | Design docs, ADRs |

### 2. Session Notes — `sessions/`

**Pattern:** `sessions/recent/YYYY-MM-DD_description.md` (STRICTLY ENFORCED)

- `sessions/recent/` — Last 10 sessions
- `sessions/archive/YYYY-MM/` — Older sessions

### 3. Source Code — `src/`

Follow project tech-stack conventions:
- `src/`, `src/components/`, `src/lib/`, etc.
- `tests/`, `test/`

### 4. Scripts — `scripts/`

Utility scripts, automation, build helpers.

### 5. Data — `data/`

Data files, imports, sample data.

### 6. Claude Directives — `.claude/`

- NEVER commit `.claude/settings.local.json`

### 7. GitHub Config — `.github/`

- `workflows/` — GitHub Actions CI/CD
- `ISSUE_TEMPLATE/` — Issue templates
- `PULL_REQUEST_TEMPLATE.md`

---

## File Placement Decision Tree

```
1. Configuration or build file?  → Project root (if on allowed list)
2. Documentation?                → docs/[reports|setup|guides|reference|architecture]/
3. Session note?                 → sessions/recent/YYYY-MM-DD_description.md
4. Source code or test?          → src/ or tests/
5. Script or tool?               → scripts/
6. Data file?                    → data/
7. Claude directive?             → .claude/
8. GitHub config?                → .github/
9. None of the above?            → STOP and ask
```

---

## Naming Conventions

**Session Notes (MANDATORY):** `YYYY-MM-DD_description.md`
- ✅ `2026-02-27_initial-setup.md`
- ❌ `session-notes.md`, `01-27-2026-work.md`

**Documentation:** kebab-case, descriptive names
- ✅ `api-usage-guide.md`, `database-setup.md`
- ❌ `doc1.md`, `Performance Analysis.md`

**Directories:** lowercase kebab-case
- ✅ `docs/reports/`, `docs/api-reference/`
- ❌ `docs/API_Reference/`

---

## NEVER

- Create files in project root without checking allowed list
- Put session notes anywhere except `sessions/`
- Use wrong date format (use YYYY-MM-DD)
- Commit `.claude/settings.local.json`

---

**Version:** v1.0 | **Project:** SunBelt
