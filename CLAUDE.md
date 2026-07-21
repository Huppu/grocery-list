# CLAUDE.md

- Stack: Python 3.13
- Test: pytest
- Lint: ruff check .
- Always launch claude from the project root.
- venv must be active before running python/pip/pytest.
- Learning note: we never tried running pytest with zero tests to see it fail/pass — worth checking at project end for learning purposes.
- CI runs on `ubuntu-latest` but the app targets Windows. Fine for Phase 1; revisit at Phase 2b when PyInstaller needs a `windows-latest` runner (or a build matrix).

## Known gotchas / tech debt

- The required CI status check is matched by the job name (`test`) from `.github/workflows/ci.yml`, not the workflow name (`CI`). GitHub only offers a check as requirable after it has run at least once. If you rename the job in the YAML, the branch-protection ruleset still requires the old name — the old check never reports again, so every PR gets stuck unmergeable until you update the ruleset to the new job name.
