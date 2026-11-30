# Contributing

Issues labeled **`good first issue`** are curated entry points — each one
describes what to build, where to look, and the acceptance criteria.

## Pick a task

1. Browse [open issues](https://github.com/KokosP/git-chronos/issues) —
   `good first issue` items are sized for a first contribution.
2. Comment on the issue that you want to take it, and it will be assigned
   to you (avoids duplicate work).
3. Fork, create a branch, implement.

## Conventions

- Python 3.10+, standard `pytest` for tests — put them in `tests/`.
- `Commit` objects can be built directly in tests; a real git repo is only
  needed for parser-level tests (see `tests/test_author_emails.py`).
- Keep the code compact and match the surrounding style — look at
  `git_chronos/exporters/` for exporter examples.
- Dev setup: `pip install -e ".[dev]"`, then `pytest -v`.
- CI runs the test suite on Python 3.10–3.12 for every PR.
- No new runtime dependencies without a good reason — the tool must stay
  fully offline.

## Opening a PR

- Reference the issue in the description: `Closes #N` (it auto-closes
  on merge).
- Keep commits short and factual.
- A maintainer will review; expect friendly, concrete feedback.
- PRs from first-time contributors need one workflow approval before CI
  runs — that's a GitHub anti-abuse gate, not a rejection.

---

*Enjoying Git-Chronos? A star on the [repository](https://github.com/KokosP/git-chronos) helps other freelancers find it.*
