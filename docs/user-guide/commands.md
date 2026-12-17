# Commands

Agents run these commands as `.summem/summem <command>`. They learn them from the how-to that root `wake` prints.

```text
summem wake    [--path PATH]                              print this store's view
summem note    --path FILE TEXT                           record one line
summem nap     --path STORE ID-A ID-B CAPTION             fold two ids of the same grain
summem zoom    --path STORE ID                            open a nap to its children
summem recall  --path STORE PATTERN                       search remembered text
summem start <path>                                       create a store in that directory
summem init                                               print the agent prompt
summem version                                            print this script's version

note, nap, zoom, and recall require --path. It walks up from a file or directory to the nearest store.
A path is relative to where you stand; :/path is relative to the repository root and :/ is the root, as in git.
```

That output is what `.summem/summem -h` (or `--help` or `help`) prints.

## Choosing a store

`note`, `nap`, `zoom`, and `recall` each act on one store and require `--path`. It walks up from that file or directory toward the repository root and uses the first directory that has a store (or the repository root if none do). The path is written the way git writes pathspecs:

- **`:/path`** is relative to the repository root, from any working directory. **`:/`** alone is the root store.
- **Any other path** is relative to the current directory. Absolute paths work too.
- **Any other leading `:`** is reserved and refused with `unknown path prefix`. Write a name that really starts with `:` as `./:name`.
- **The repository you are in is the repository**, as in git. A path outside it (such as `:/../x`), or inside a nested repository such as a submodule, is refused with `not in this repository` and exit status `1`. So is a `.summem` symlink whose target is in another repository, outside this tree or inside a nested one. To use a nested repository's store, run the command from inside that repository.

A store command with no `--path` writes nothing and exits with status `2`, before any repository check. `wake` takes an optional `--path` and walks up from the current directory when `--path` is omitted.

Every path SumMem prints (`Saved to`, `Run:`, catalog lines, `start`, and errors) is in `:/` form and shell-quoted when it needs it, so you can paste it back as `--path` from any directory: `:/pkg` prints bare, while a store at `team docs` prints as `':/team docs'`. Inside a sentence the path sits in backticks, as in ``There is a store in `':/team docs'`.`` The quoting works in POSIX shells and PowerShell, not in Windows `cmd`.

A repository has one store at its root until someone runs `start`. See [Stores and Settings](stores.md).

## Reading a memory line

`wake`, `zoom`, and `recall` print memories in the same two forms:

| Line | What it is |
|---|---|
| `x1 2026-11-06: Docs build with properdocs.` | A **note**: one memory, with the UTC day it was written. |
| `x2 44cf08be: Test with tox -e py311; ...` | A **nap**: a summary of 2 memories, with its id. |

The number after `x` is the **grain**: how many original notes the line stands for. A nap's id is printed as the shortest prefix that is unique in that list, at least 8 characters long. Copy ids from what SumMem printed. Do not type a line number or a range.

## `wake`

Prints the memory list. Agents run it once, at the start of a session.

At the repository root, `wake` prints up to three sections, then a final line:

```text
== SumMem Usage ==
...how-to for agents...

== Additional SumMem Catalogs ==
1: :/pkg/a

== Project-root Memories ==
x1 2026-11-06: Run tests with tox -e py311.
You are up to speed.
```

- **SumMem Usage** is the how-to for agents, including `--path` and its `:/` root form. It comes from the script, so a newer script brings a newer how-to.
- **Additional SumMem Catalogs** lists the other stores in the repository that hold at least one memory. Empty child stores are omitted, and the section is left out when none remain. `1:` is how many notes that store holds. These lines are not commands.
- **Project-root Memories** is the root store's list. It is left out while the store is empty.

`wake --path <dir>` prints only the nearest store's list for that path, with no how-to and no catalog.

`wake` never changes a file and never refuses to print. If the list is over its wake budget, for example right after a merge, `wake` prints all of it. The next `note` or `nap` folds it back.

## `note`

Records one line in the selected store (`--path <file>`) and prints ``Saved to `<store>` ``.

The text must be a single line, at most 280 bytes of UTF-8 by default. Accented and other non-ASCII characters take 2 or more bytes. The limit is the store's `ENTRY_CHARS` setting.

If the list is now over its wake budget, `note` then asks for a nap:

```text
Saved to `:/dogfood`

Summarize these two into one line of at most 280 characters.
Keep what has lasting effect, drop what does not. Invent nothing.

  g
  h

Run: .summem/summem nap --path :/dogfood 3fc87382 fa6da6a9 "<your line>"
```

Run the `Run:` line from the repository root, with your summary in place of `<your line>`. Its `--path` works from any directory, but `.summem/summem` is relative to the root. It always carries `--path :/` for the root store or `--path :/<dir>` naming the store directory (never a file inside it). When more than one fold is needed, the request ends with a count of how many remain after this one.

Recording text that the store already holds still prints ``Saved to `<store>` ``. The store still holds that memory once, not twice.

## `nap`

Folds two memories in the selected store (`--path <store>`) into one summary. Use the ids from the `Run:` line, and write a summary of the two lines it quoted. The summary has the same length limit as a note.

```console
$ .summem/summem nap --path :/dogfood 3fc87382 fa6da6a9 "g & h"
Saved to `:/dogfood`

Nothing left to compress.
```

After ``Saved to `<store>` ``, `nap` prints either the next fold request or `Nothing left to compress.`

SumMem asks for one pair at a time: the oldest memory that has another of the same grain later in the list, with the nearest such memory. `nap` also accepts any other two memories of the same grain with no memory of that grain between them. [Troubleshooting](troubleshooting.md) lists what it refuses.

## `zoom`

Opens a nap in the selected store (`--path <store>`) one level, into the two memories under it:

```console
$ .summem/summem zoom --path dogfood cfbf987a
x1 2026-08-19: g
x1 2026-08-19: h
```

Zoom into a printed child nap to go further down.

## `recall`

Searches remembered text in the selected store (`--path <store>`) with a [Python regular expression](https://docs.python.org/3/library/re.html#regular-expression-syntax). It searches note text and nap summaries, including those inside naps, and prints every match without cutting at the wake budget. It does not search the grain, the id, or the date.

```console
$ .summem/summem recall --path dogfood 'c|f'
x4 01b18901: a, b, c, d
x2 abd13ab8: e & f
x2 bbd5a70e: c & d
x1 2026-08-19: c
x1 2026-08-19: f
```

The search is case-sensitive. Start the pattern with `(?i)` to ignore case. No match prints nothing.

## `start <path>`

Creates a store in a directory that already exists. `<path>` follows the same rules as `--path` (`:/path` from the root, anything else from the current directory). It prints ``There is a store in `:/path`.`` whether the store is new or already there, and it does not rewrite an existing config. A path that is not a directory fails with ``not a directory: `:/path` ``. See [Stores and Settings](stores.md).

## `init`

Prints the activation block for `AGENTS.md`, with a short instruction above it. See [Quickstart](quickstart.md) and [What to Remember](what-to-remember.md).

## `version`

Prints the script's version, such as `0.12.2`.

## Outside a repository

`wake`, `note`, `nap`, `zoom`, `recall`, and `start` need a git repository, and fail with `not in a repository` outside one. A store command with no `--path` fails with the missing-flag line first, before that check. `init`, `version`, and `-h` work anywhere.
