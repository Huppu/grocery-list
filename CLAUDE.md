# CLAUDE.md

- Stack: Python 3.13
- Test: pytest
- Lint: ruff check .
- Always launch claude from the project root.
- venv must be active before running python/pip/pytest.
- Learning note: we never tried running pytest with zero tests to see it fail/pass — worth checking at project end for learning purposes.
- CI runs on `ubuntu-latest` but the app targets Windows. Fine for Phase 1; revisit at Phase 2b when PyInstaller needs a `windows-latest` runner (or a build matrix).
