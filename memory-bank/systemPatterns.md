# System Patterns

This file is the briefing. The atlas is [`docs/architecture/`](../docs/architecture/index.md). What this backend is not yet lives in [`docs/architecture/not-yet.md`](../docs/architecture/not-yet.md).

## How This System Works

SumMem is a script that owns a grow-only set of facts in the git tree, and a decaying view of that set. Agents never touch the store. They run `wake`, `note`, `nap`, `recall`, `zoom`, `start`, `init`, `version`, and `help` via `.summem/summem`.

The view matches [OptMem](https://github.com/VictorTaelin/OptMem): short notes, a merge tree of summaries, a bounded wake. The store does not. OptMem's one append-only log and position-as-identity cannot survive squash-merge, uninterested conflict resolution, or many writers at once. SumMem keeps the view and replaces the single log with a directory of immutable files.

Ingest is wait-free union: one immutable file per note. Integrate is cooperative: the script may fold a sealed block into a one-line caption plus a self-contained payload, then drop the children from the view. Wake is wait-free: it prints whatever captions exist and never blocks on a missing nap.

A command resolves one store. This development repo’s record is repo-root `summem`; `.summem/summem` (and dogfood’s) is a symlink to it. `ensure_store` creates `notes/`, `naps/`, and default config when missing. It does not place the driver.

```mermaid
graph TD
    classDef agent fill:#e1f5fe,stroke:#01579b;
    classDef script fill:#fff3e0,stroke:#ef6c00;
    classDef store fill:#f3e5f5,stroke:#7b1fa2;

    Agents["Agents"]:::agent --> CLI["SumMem CLI"]:::script
    CLI --> Notes["Notes: one immutable file each"]:::store
    CLI --> Caps["Naps: one-line captions"]:::store
    CLI --> Trees["Naps: canonical payloads"]:::store
    Root["Root wake"]:::script --> Agents
    Root --> Usage["Usage how-to"]:::script
    Root --> Catalog["Catalog of other started stores"]:::script
```

## Operator help is handwritten; agent invoke is host-specific

Bare invocation prints a handwritten catalog (`usage_text`) to stderr; `-h`, `--help` (anywhere before `--`), or `help` as the first argument prints `usage_text` to stdout and exits `0` before importing `argparse` or touching any store. A command registered only with argparse will not appear in `usage_text`. The catalog names one way to do each thing; `help` works and is not listed. `usage_text` uses `CLI_NAME` (`summem`).

`prompt_text` names SumMem, then the wake command `python .summem/summem wake`; it does not name `{AGENT_BIN}` as an invoke or include command flags. `how_to_text` and `fold_request`'s `Run:` line use `agent_invoke()`: `AGENT_BIN` when this host can exec that path, otherwise `python {AGENT_BIN}`. Every printed path (`Saved to`, `Run:`, catalog lines, `start`) comes from `_root_path`: git's root-anchored `:/rel` form (the root is `:/`), shell-quoted with `shlex.quote` when needed, never `$PWD`-relative, so it can be pasted back as `--path` from anywhere. Inside a sentence (`start`, `Saved to`, errors) the path is wrapped in backticks; `Run:` and catalog lines print it bare.

## Write rule lives in the prefix; recipes live on root wake

`prompt_text` is the committed bootstrap: the write rule (what to remember, when, and choosing the nearest store rather than always the root) plus the wake handoff (including reading wake output to the end without piping through `head`, `tail`, or a pager). The intro does not name an invoke path; wake prints recipes. `how_to_text` is the versioned how-to on root wake: reading wake whole, `--path` store selection (with its `:/` root form) on every root wake, writer-only, fold follow-ups, and catalog pull how-to (`wake --path`) only when non-empty other stores exist. Usage must not repeat the write rule.

`init` prints the bootstrap as a starting write rule the operator may edit; that block at the top of committed `AGENTS.md` is how a repository opts in. The script does not reassert its default over an edited prefix. The script assigns names, times, and hashes.

## Saved to `<store>` is the ACK; fold_request is the next fold

`fold_request` quotes captions without grain or prefix; those ids live on the `Run:` line. Successful `note` prints ``Saved to `<store>` `` (e.g. ``Saved to `:/` `` or ``Saved to `:/packages/cli` ``) then maybe that fold request; successful `nap` prints ``Saved to `<store>` `` then maybe that fold request or `Nothing left to compress.` Do not put the ACK or the idle line inside `fold_request`. `note`, `nap`, `zoom`, `recall`, and `surgery.py` require `--path` (missing exits `2` and writes nothing). `_input_path` reads `:/rel` from the git root and other values from `$PWD`, and refuses other leading `:` and any path whose own repository is not the one containing `$PWD` (outside it, or nested); `resolve_parent` refuses a store whose `.summem` resolves into a different repository, outside this tree or nested inside it (exit `1`). `wake`, `start`, and `migrate.py` share that resolver.

## Agent-facing errors are ratchets

Stderr states the problem. It adds a next step only when that step is known and not obvious. Do not invent a repair. A `nap` whose two ids are already some nap's two children succeeds. Two known ids that are not that pair are `not a fold row`. `unknown id` on a nap identity miss names each unmatched token and does not say to copy an id from wake. `unknown id` when a view nap has no children file stays problem-only. Zoom's identity miss still says to copy an id from wake, because zoom can open the rows wake printed. Shared `require_entry` copy must be true for both `note` and `nap`.

## Script is the only writer

Agents never create, edit, or delete store files. Invented filenames and rewritten notes are the failure this boundary prevents. The backend is swappable only if this holds. The files the script writes are part of your work; leaving them untracked is a publish failure, not a writer-boundary success. CLI output stays silent on git.

## A scope is a started directory

Walk up. Do not parse workspace manifests. Do not create a store because someone recorded a note from a deep folder. The git root auto-creates on first `wake`, `note`, `nap`, `zoom`, or `recall`. Every other store is `start <dir>` on a directory that already exists. `start` does not create that directory. Empty packages stay empty.

## Ingest commutes; naps are content-addressed

Two notes are two paths. There is no next id and no shared index. A nap's identity is a digest of the leaves, never of the summary sentence. The same two loose notes produce the same id and the same payload bytes; different wording produces the same id, a different caption, and a different filename. Git unions those paths. Nested captions and grouping are part of the payload, so the same leaf set can dump to different bytes.

## Sequence is in the filename

Note names carry writer time in UTC. Nap names carry the leftmost child's `{stamp}-{rand}`, not when compaction ran. Git-add date, squash commit time, and `git log` are the wrong clock.

## Wake dates leaves only, never positional ranges

A range such as `#16-31` is a picture of one listing and a lie after the next merge. Wake prints `x1 YYYY-MM-DD: text` for a note. The day is the UTC calendar date of the filename stamp, not note prose. Packs print `xN <prefix>: caption` with no date. `nap` and `zoom` accept the unique prefix of a content id they can already name; a leaf line is not a zoom target. A command that looks like a range is rejected.

Filenames and `.tree` nap identity stay 16 hex. Display is a unique prefix of that field (floor 8). Wake, recall hits, and zoom children share that grammar. Recall searches the sentence (note text / nap caption), not the formatted line. Proofs walk `Tree.kids` for nested pack ids; they do not parse zoom stdout.

A content id names leaves, not a unique view row: two notes with the same text share an id; after heal they are one view node. A nap still needs two distinct rows when two nodes exist. Prefix uniqueness is among distinct ids, not view-row count; a repeated id is still that one prefix. Recall and zoom unique-prefix against `named_ids`, which can print a longer prefix than wake for the same view pack.

## Payloads are write-once; same-block naps union then zipper

Fold writes a new pair. Children leave the view only after the parent payload exists on disk. Zoom is a property of `HEAD`: every sentence still owed lives in a file at the tip.

Different pair bytes are different paths; git unions them. Wake may print two same-id rows until the next `note` or `nap`. Equal leaf-sets collapse to the lexicographically greatest complete stem. `.tree` and `.summ` stay one atomic variant pair. Conflict markers in a caption mean skip that caption. Conflict markers in a payload are the failure the canonical dump exists to avoid.

## Wake is wait-free

A missing or conflict-marked caption degrades to grain and unique prefix with no caption. Wake does not open `.tree` to list an at-or-over-budget view. It does not drop oldest view nodes to fit `WAKE_LINES`. It may open `.tree` to expand an under-budget view.

Wake does not open `.tree` to heal overlapping packs; mutating `note` and `nap` may. Writers must not serialize on "cannot wake." Fold requests name the oldest power-of-two row that has a same-grain row below it, paired with the nearest such row, and still unlink. That grain is the digest count, not the filename wake lists. A loose note is one digest at `node.leaves`; the scan does not open the note file. `nap` pairs on that same count. A row nap cannot digest (children file missing or unreadable, or a parsed file whose note text is not a string) is never requested and never a nearer row. Heal, the fold scan, and `nap` share one parse per children file (`_as_child`). It is cached only while `with_store_lock` holds the lock. Every store write must go through `_replace_bytes`, which drops the path from that cache. A direct write under the lock would be served stale. Wake may expand in memory when the view is short, then sort the opened rows by date.

## Root pushes; other stores pull

Session start wakes the true root once, because of the `AGENTS.md` block, not a harness hook. Skip if a prior project-root wake is still readable in the conversation.

Root wake prints `== SumMem Usage ==` (`how_to_text`), then a labeled catalog (`== Additional SumMem Catalogs ==` and `N: :/path` lines, not pull commands; `0`-count child stores are omitted, though `started_stores()` still returns them) when non-empty other stores exist, then that store's decaying document under `== Project-root Memories ==` when the document is non-empty. Walk the tree, honor git ignore (including `.git/info/exclude`), do not keep a committed index. The pull recipe lives in Usage when non-empty other stores exist, not in the bootstrap.

`wake --path` prints only the nearest store: no Usage, no catalog, no Project-root header. Do not load every started store in the root wake. Child memory in context is advertised, not enforced. Outside a repository, store commands fail; `init`, `version`, and help still print.

## Settings live in the store

Budgets are per-store committed config, not environment variables. Missing values fall back to script defaults. The file is not rewritten unless someone runs `start`.

## What this system is not

Not OptMem's on-disk log. Not Niko's `memory-bank/`. Not a lease, primary agent, vector clock, or custom merge driver. Not git history as the zoom tree. Not harness hooks as the load mechanism. Personal and machine identity stays in a separate tool.
