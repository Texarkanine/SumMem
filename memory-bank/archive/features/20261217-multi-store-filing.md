---
task_id: multi-store-filing
complexity_level: 2
date: 2026-12-17
status: completed
---

# TASK ARCHIVE: Multi-store filing

## SUMMARY

`note`, `nap`, `zoom`, `recall`, and `surgery.py` require `--path`. `:/` is the repository root, as in git, and every path the script prints is in that form so it can be pasted back. A path or a `.summem` symlink whose repository is not the current one is refused before anything is written. Root `wake` omits empty child stores. `-h`, `--help`, and a leading `help` print usage and do not touch a store. Shipped on [PR #104](https://github.com/Texarkanine/SumMem/pull/104) for [issue #103](https://github.com/Texarkanine/SumMem/issues/103). The first build was Level 2. Later cycles were Level 1. QA passed on each cycle that had one. The last matrix was py311–py314, 468 passed.

## REQUIREMENTS

The brief started as `--root` xor `--path`. The operator replaced that, before it ever shipped, with one flag. The contract that landed:

- `--path P` is the only store selector. `--root` is gone, with no alias and no upgrade text, because it never shipped.
- `P` starting with `:/` is relative to the git root. `:/` alone is the root store. Any other value is relative to `$PWD`. Any other leading `:` is `unknown path prefix`. A literal colon name is `./:name`.
- Missing `--path` on `note`, `nap`, `zoom`, `recall`, and `surgery.py` exits 2, prints one line, and writes nothing. That check runs before the repository check. `wake --path` stays optional. Bare `wake` is still the current directory.
- Every printed path (`Saved to`, `Run:`, catalog lines, `start`, errors) is `:/` form. `shlex.quote` quotes it when the path needs it. Paths inside a sentence sit in backticks. `Run:` and catalog lines stay bare.
- A path whose own repository is not the current directory's is `not in this repository`, exit 1, nothing written. The same check covers `:/../x` and a nested repository. From inside the nested repository, commands work.
- A `.summem` whose resolved directory is in another repository (outside the tree, or a nested one) is `store is not in this repository`, exit 1, nothing written. The message names the unresolved parent.
- Root wake hides child stores whose count is 0, and hides the catalog heading when none remain. Usage still explains `--path`.
- Help prints top-level usage, exits 0, and takes no lock. The scan stops at `--`.
- The driver stays short. Stdlib only. Python 3.11+.

Dismissed on 2026-12-17, with no code:

- A second quoter so PowerShell and POSIX agree on apostrophes and curly quotes. A path with a space already quotes as one argument in both. A store directory whose name contains a quote is not a case this product will chase.
- A root `wake` traceback when a cataloged directory has been replaced by a symlink to outside the clone, with the note file still present at the target. A clone of a repository that ships this script does not have that layout.

## IMPLEMENTATION

[`summem`](../../../summem) is the driver. `surgery.py` and `migrate.py` use the same resolver.

- `_input_path` parses `:/`, refuses other `:` prefixes, and refuses a target whose `find_store_parent` is not the current directory's repository.
- `resolve_parent` walks to the nearest store, then compares `find_store_parent` of the resolved `.summem` with that repository. The first check was `is_relative_to`, which treated a symlink into a nested repository as inside the outer tree. The write followed the symlink and the acknowledgment said `Saved to `:/``. The repository comparison refuses that before the write.
- `_root_path` is the only formatter. `_fold_store_flag` and the catalog call it. `shlex.quote` leaves an ordinary path bare and quotes a path with a space (`':/team docs'`). A typographic-quote splice is still in the formatter from an earlier review pass. It was left in place when the PowerShell chase was dismissed.
- `catalog_text` skips a count of 0. `prompt_text` tells the agent to file in the nearest store. Repo `AGENTS.md` is operator-owned and is not locked to `prompt_text()`.

The store-flag creative settled one `--path` and the `:/` anchor because a root-relative `Run:` line failed from a sibling directory. The nested-repo creative settled refusal (git's rule) over documenting the old behavior or walking past the nested repository. One comparison also covers `:/..`, so the driver did not grow a second check.

SLOBAC rework, same branch: 47 of 49 findings fixed. Findings 47 and 49 stayed, so `tests/test_path_walkup_and_catalog.py` remains a child-process binary test beside the in-process suites. `tests/test_cli.py` and `tests/test_zipper.py` were split into capability modules. `test_agents_md_starts_with_prompt_text` was deleted.

Docs that name the rule: `docs/user-guide/commands.md`, `docs/user-guide/troubleshooting.md`, `docs/user-guide/upgrading.md`, `docs/architecture/store.md`. `memory-bank/systemPatterns.md` and `memory-bank/productContext.md` carry the lasting contract.

## TESTING

Tests first on each behavior change. The nested-symlink test went red (exit 0, `Saved to `:/``) and then green: exit 1, `store is not in this repository: `:/``, and no `notes/` in the nested repository. The outside-repository symlink test stayed green.

`tests/gitutil.py::git_free` allows the phrase `as in git` and rejects other git mentions in agent-facing text. Error paths stay strict.

Preflight of the first plan: PASS WITH ADVISORY. Preflight of the SLOBAC plan: FAIL (fixable) twice, then PASS WITH ADVISORY. Preflight of the single-`--path` plan: FAIL (fixable), then PASS WITH ADVISORY. QA of each built cycle: PASS. The last QA advisory: a `.summem` directory that is itself a git repository root is now refused. That layout is not a supported store.

Final verification for the symlink fix: `tox run-parallel`, 468 passed on py311–py314, and `properdocs build --strict` clean.

## LESSONS LEARNED

- A token-level rewrite of test lists can turn `assert "a" in x` into `assert "a", "b" in x`, which is always true. After that kind of edit, search for `assert "…", "…" in` before trusting a green run.
- Put the repository check in the one resolver. Formatting then only sees paths that already belong here.
- An interface that never shipped gets no migration text. Check the tags before writing upgrade copy.
- In-process `m.main` tests and a child-process run of the binary are two layers. Keeping one binary test is not a duplicate of the branch matrix.
- `tests/test_summem_fixture.py` fails if the substring `load_summem` appears in any `tests/test_*.py` file.
- This repository's `AGENTS.md` is operator-owned. A test that pins it to `prompt_text()` does not belong. When that test goes away, search the docs for the plain sentence that claimed the pin (`in step`, `A test checks this`), not only the word `lockstep`.
- Store-layer helpers still run on a bare non-git `tmp_path`. A repository lookup inside them has to tolerate `find_store_parent` raising `ValueError`.

## PROCESS IMPROVEMENTS

Nothing to change in the phase order. Preflight caught a missed doc page, a stale `.summem` note, and a vacuous assertion before those reached build. Reconciling the collected test count before a file split (`459 − 14 = 445`, later 468 after the new cases) kept the splits from dropping a test quietly.

## TECHNICAL IMPROVEMENTS

None required. The QA note about a `.summem` that contains its own `.git` is the behavior of the repository check, and that layout is not a store this product supports.

## NEXT STEPS

[PR #104](https://github.com/Texarkanine/SumMem/pull/104) carries the branch. This archive does not merge it.
