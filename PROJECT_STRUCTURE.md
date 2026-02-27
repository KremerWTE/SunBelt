# SunBelt — Project Structure

**Last Updated:** 2026-02-27
**Repo:** https://github.com/KremerWTE/SunBelt.git

---

## Directory Layout

```
SunBelt/
├── .claude/                          # Claude Code directives and session protocols
│   ├── README.md                     # Entry point — read first
│   ├── CLAUDE.md                     # Full directives hub
│   ├── SESSION_STARTUP_DIRECTIVE.md  # Mandatory startup protocol
│   ├── FILE_ORGANIZATION_DIRECTIVE.md
│   ├── git-workflow-directive.md
│   └── SESSION_SUMMARY_TEMPLATE.md
│
├── .github/                          # GitHub configuration
│   ├── workflows/                    # CI/CD GitHub Actions
│   ├── ISSUE_TEMPLATE/               # GitHub Issue templates
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
│
├── data/                             # Data files and imports
│   └── README.md
│
├── docs/                             # Project documentation
│   ├── reports/                      # Analysis and metrics reports
│   ├── setup/                        # Installation and configuration guides
│   ├── guides/                       # How-tos and tutorials
│   ├── reference/                    # API docs and specifications
│   └── architecture/                 # Design docs and ADRs
│
├── scripts/                          # Utility and automation scripts
│
├── sessions/                         # Claude session notes
│   ├── recent/                       # Last 10 sessions
│   └── archive/                      # Older sessions by YYYY-MM/
│
├── src/                              # Source code
│
├── .gitignore
├── CLAUDE.md                         # Claude Code entry point (root)
├── MASTER_TODO.md                    # Task tracking and project planning
├── NEXT_STEPS.md                     # Immediate next actions
├── PROJECT_STRUCTURE.md              # This file
└── README.md                         # Project overview
```

---

## Key Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Claude Code entry point — directs to directives |
| `MASTER_TODO.md` | Master task list and project completion tracking |
| `NEXT_STEPS.md` | Quick reference for next session priorities |
| `.claude/SESSION_STARTUP_DIRECTIVE.md` | Mandatory session startup protocol |
| `.gitignore` | Git exclusion rules |

---

## Naming Conventions

- **Session notes:** `sessions/YYYY-MM-DD_description.md`
- **Documentation:** kebab-case, e.g. `api-usage-guide.md`
- **Scripts:** kebab-case, e.g. `build-release.sh`
- **Branches:** `kremer-dev` (main dev), `feature/[name]` (feature branches)

---

**Repo:** https://github.com/KremerWTE/SunBelt.git
