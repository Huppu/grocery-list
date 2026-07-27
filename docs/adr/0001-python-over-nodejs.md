# 1. Python over Node.js for the application stack

## Status

Accepted (backfilled). The decision was made at the start of the project; this
ADR documents it after the fact.

## Context

We needed to pick a primary language/runtime for the grocery-list app. The app
targets Windows as a desktop application and is expected to grow through later
phases that include SQLite-backed storage and web scraping, with a Windows
executable produced via PyInstaller (see `CLAUDE.md`).

Three options were weighed:

- **Python** — strong fit for the problem domain, and a smooth path through the
  planned SQLite and web-scraping phases. It also carries immediate day-job
  payoff: Python is the language used for security / IAM automation scripting,
  so time invested here transfers directly to real work.
- **Node.js** — the runner-up. Attractive as a web / full-stack stretch, but
  that upside isn't what this project needs first.
- **C# / .NET** — considered and rejected as the least transferable to the kind
  of work that pays off day-to-day.

## Decision

Use **Python** (3.13) as the primary language for the application, with the
standard Python tooling already in place: `pytest` for tests and `ruff` for
linting.

## Consequences

- Development compounds with day-job skills: Python practice here feeds directly
  into security / IAM automation scripting.
- The planned SQLite and web-scraping phases sit on well-trodden Python paths,
  lowering the risk and friction of those later phases.
- Packaging a Windows desktop app from Python requires PyInstaller (planned for
  Phase 2b). CI currently runs on `ubuntu-latest`, so the Windows build story is
  deferred and will need a `windows-latest` runner or a build matrix — tracked
  in `CLAUDE.md`.
- The Node.js / full-stack web option is parked, not discarded. It remains a
  candidate for a future project where a web/full-stack stretch is the goal.
- C# / .NET is set aside for this project on transferability grounds.
