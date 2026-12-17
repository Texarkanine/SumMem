# Task: refuse a store symlink into another repository

* Complexity: Level 1

## Fix

- **Broke:** `resolve_parent` treated a `.summem` symlink as inside the repository when the resolved directory was lexically under the root. `note --path :/` then exited 0, printed `Saved to :/`, and wrote the note through the symlink into a nested repository.
- **Why:** The check was `is_relative_to(root)` on the resolved `.summem`. A nested repository is under the outer root, so the check passed, and the write follows the symlink.
- **Change:** Compare `find_store_parent` of the resolved `.summem` with the invoking root. A different repository, or no repository, is `store is not in this repository`, exit 1, and nothing is written. The message still names the unresolved parent.
- **Files:** `summem`, `tests/test_scopes.py`, `docs/user-guide/commands.md`, `docs/user-guide/troubleshooting.md`, `docs/architecture/store.md`, `memory-bank/systemPatterns.md`.
- **Verify:** the new test failed on the old check (exit 0, `Saved to :/`), then passed. `tox run-parallel` py311–py314 OK (468 tests). `properdocs build --strict` clean.

## QA

- **Result:** PASS (`.qa-validation-status`). KISS, DRY, YAGNI, completeness, regression, integrity, and documentation all pass against the fix above.
- **Verified:** `tox -e py311` 468 passed; `properdocs build --strict` clean; the new test goes red on the old check.
- **Advisory (non-blocking):** a `.summem` that is itself a git repository root is now refused where the old lexical check accepted it; not a supported layout, noted for transparency.
