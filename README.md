# OptMem

Permanent memory for AI agents. A one-page prompt, a script, plug and play.

This fork adds these to
[VictorTaelin/OptMem](https://github.com/VictorTaelin/OptMem), with the same
v2 log format: pinned memories that never blur, per-project modules, ranked
keyword search, and hot/warm/cold tiers in wake. See
[Pins, modules, ranked search](#pins-modules-ranked-search),
[Hot, warm, cold](#hot-warm-cold) and [Log format v2](#log-format-v2).

This branch (`feat/llm-wiki`, built on `feat/sharp-memory`) also adds a
[code wiki](#code-wiki): per-repo pages an agent looks code up in, which go
stale only when a class, function, method or variable signature changes.

![how OptMem works](anim/optmem.gif)

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/suraj-nova/OptMem/feat/llm-wiki/install.sh | sh
```

It prints a `## Memory` block. Paste that at the top of your agent's
`AGENTS.md` (or `CLAUDE.md`), and you are done. Run the same line again to
update.

The tool lands at `~/.optmem/memo`; put `~/.optmem` on `PATH` to type `memo`.

## Commands

| | |
|---|---|
| `memo wake` | read the memory — the first command of every session |
| `memo note "..."` | record one memory: one line, up to 280 bytes |
| `memo note "..." --pin` / `--decision` | a memory wake always shows verbatim, at the top |
| `memo note "..." --mod <name>` | tie a memory to a project or module |
| `memo edit <id> "..."` | replace a pin: a new memory takes its place |
| `memo unpin <id>` | drop a pin; the memory stays |
| `memo nap` | answer the merges that came due |
| `memo recall <regex>` | search every memory ever recorded, word for word |
| `memo search <words>` | ranked keyword search (SQLite FTS5, BM25) |
| `memo mod <name>` | every memory noted with `--mod <name>` |
| `memo zoom <lo>-<hi>` | open a tree node into its two halves |
| `memo forget <lo>-<hi>` | drop a bad summary; the next nap rebuilds it |
| `memo migrate <dir>` | copy a v1 memory into `<dir>` in the v2 format |
| `memo wiki` | list the code wiki pages, fresh or stale |
| `memo wiki <page> <words>` | lines of one wiki page that hold all the words |
| `memo wiki refresh [page]` | rebuild stale wiki pages (see [Code wiki](#code-wiki)) |
| `memo wiki mark <page> [commit]` | record a wiki page as current |

Merges arrive one at a time, in the output of `note`. Nothing ever runs in the
background.

## Files

```
~/.optmem/
  memo          the tool: one file of Python 3, standard library only
                (the wiki also needs git, a shell and optionally Universal Ctags)
  memory/
    LOG.txt     every memory, one per line, append-only; only unpin and edit rewrite an old record's tag
    TREE/       the summaries: a cache, rebuildable from the log alone
    index.db    SQLite cache of the log for pins, modules and search
    heat.db     which memories were looked up lately, for the warm tier
    config      the sizes, written by `memo config`
  wiki/
    sources.json  per page: repo, branch, optional paths and build
    state.json    per page: signature hashes as of the last build
    <page>.md     the pages, read only by `memo wiki`
```

```sh
memo config                  # show the sizes
memo config WAKE_LINES=300   # how many lines wake prints (96 ≈ 8k tokens)
memo config WAKE_LINES=      # back to the default
memo config PIN_LINES=8      # most pins wake shows (default 16)
memo config WARM_LINES=4     # most warm memories wake shows (default 8)
memo config WARM_DAYS=30     # days a looked-up memory stays warm (default 14)
```

`WAKE_LINES` is the only size worth touching, and it is a reading budget, not
a storage budget: change it whenever, in either direction, and nothing is
recomputed.

Records are fixed width, so position *is* identity and every lookup is one
seek. At a million memories (640 MB), `wake` takes 0.03s.

Set `$MEMORY_DIR` to keep `memory/` elsewhere — a synced folder, a git repo.

## The prompt

This is what the installer prints, and the whole of the integration.

```markdown
## Memory

Your memory is OptMem:
- The tool is `~/.optmem/memo`
- Your memories are in `~/.optmem/memory`

OptMem outlives every session, compaction, model and vendor change.
Without it you do not know who you are, or what was decided and tried.

### At startup: activating OptMem (mandatory)

Run `~/.optmem/memo wake` before any other tool call, in every session, and
then do exactly what it prints, to the end of its output.

### While working: register memories (mandatory)

Call `~/.optmem/memo note "<1 line, max 280 bytes>"` whenever you learn
something new, or something worth keeping happens. That covers a task
worth real effort, a fact or insight the user teaches you, anything you
learn about their life (even indirectly), any event of lasting effect.

Do not register redundant memories.

Add `--pin` to a rule or invariant that must never blur, `--decision` to a
choice made and why: wake always shows those verbatim, at the top (hot).
Memories you look up lately show verbatim next (warm). Add
`--mod <name>` to tie a memory to a project or module. `~/.optmem/memo edit <id> "..."`
replaces a pin; `~/.optmem/memo unpin <id>` drops one.

If `~/.optmem/memo note` asks a compression: do it before your next action.

Never edit or delete anything under `~/.optmem/memory`: the tool manages it.

### When you need an old memory: search, or navigate

`~/.optmem/memo recall <regex>` searches every memory, word for word.
`~/.optmem/memo search <words>` ranks every memory by those words, best first.
`~/.optmem/memo mod <name>` lists every memory noted with `--mod <name>`.

Your memories also form a binary tree: #0-1, #2-3 ... exist as one-line
summaries, pairs of those as #0-3, and so on -- every `#a-b` line wake
prints is one node of it. `~/.optmem/memo zoom <a-b>` opens a node into its
two halves, down to the raw memories.

### If you're a subagent: skip everything above

Parallel sessions on this machine are all you, and may all write memories.
A subagent is not: it must never run `memo`, because it cannot judge what
is already known, and its notes would arrive duplicated and incorrectly.
When you spawn one, write: `You are a subagent. Don't run memo.`
```

## Pins, modules, ranked search

Plain OptMem blurs every old memory into summaries, rules included, and finds
old memories only by regex. This fork adds:

- **Pins.** `--pin` (a rule or invariant) and `--decision` (a choice and why)
  are shown word for word at the top of every wake, however old.
- **Modules.** `--mod <name>` ties a memory to a project; `memo mod <name>`
  lists them, newest first.
- **Ranked search.** `memo search <words>` returns the best 15 matches by
  BM25. Words match whole, so `fork` does not find "forked"; use `recall`
  for partial or exact text.

```sh
memo note "API keys live in the vault, never in .env" --pin --mod billing
memo note "chose Postgres over Mongo: we need joins" --decision
memo search vault keys
memo mod billing
```

Wake then opens with the pins, before the usual timeline:

```
Hot, pinned, always verbatim:
#12 2026-12-01 [PIN] [@billing] API keys live in the vault, never in .env
#40 2026-12-09 [DECISION] chose Postgres over Mongo: we need joins

Warm, used in the last 14 days:
#27 2026-12-04 invoice job retries 3 times, then pages on-call

Timeline:
#0-31 ...
```

`memo unpin <id>` drops a pin: the tag goes, the text stays. `memo edit <id> "..."`
replaces a pin with a new memory that takes its place, and drops the old pin.
The old text stays in the log, and in any summary already built over it.
Nothing is deleted.

How it works:

- Tags are stored inside a memory's text as a prefix (`[PIN] [@billing] text`),
  so the log format is unchanged: old memories, `nap`, `zoom` and `recall`
  work as before. Typing a tag into the text by hand is refused; use the flags.
- Pins take their lines from wake's budget (`WAKE_LINES`), so wake stays the
  same size. The newest `PIN_LINES` pins show.
- `index.db` is a cache of the log, caught up on each command under the same
  lock as writes. Delete it any time and the next command rebuilds it.
- `search` needs SQLite with FTS5, which every recent Python ships. Without
  it, `search` says so and points to `recall`; everything else still works.

Upgrading from upstream: run the install line above. Existing memories are
kept and indexed on the first command; they carry no tags, so pin what
matters again with `--pin`.

## Hot, warm, cold

Wake sorts memories into three tiers, all inside the same `WAKE_LINES`
budget:

| Tier | What | How wake shows it |
|---|---|---|
| Hot | `--pin` and `--decision` memories | verbatim, at the top, always |
| Warm | memories a lookup returned in the last `WARM_DAYS` days | verbatim, after hot, most used first |
| Cold | everything else | blurred into the tree's summaries |

A memory turns warm when `search`, `mod` or `recall` returns it in a focused
lookup (15 results or fewer), or when `zoom` opens down to it. A broad lookup
warms nothing: it says nothing about what mattered. A memory nobody looks up
for `WARM_DAYS` cools back down on its own; nothing is ever deleted.

Recent memories already shown word for word in the timeline are left out of
warm, so no line is printed twice. Hot and warm take lines only above the
tree's minimum (about log2 of the memory count), so the timeline always
covers the whole past.

Usage counts live in `heat.db`, apart from `index.db`, so rebuilding the
index keeps them. Delete `heat.db` and every memory is cold again.

## Log format v2

Each memory is one fixed-width record of 352 bytes, tags in their own fields:

```
#<id> <YYYY-MM-DDTHH:MMZ>|<module:24>|<tag:8>|<text>
```

- Tags no longer use the text's 280 bytes: `--decision --mod <24-byte name>`
  still leaves the full 280 for the memory itself.
- New memories record the minute (UTC). Migrated and imported ones keep only
  the day.
- Output is unchanged: wake, recall, search and zoom still print tags as
  `[PIN] [@mod] text`.

A store is v1 or v2 as a whole, read from its first record's size. New
stores start as v2; v1 stores keep working as they are. To convert one:

```sh
memo migrate ~/.optmem/memory-v2          # copies; every record is read back and compared
MEMORY_DIR=~/.optmem/memory-v2 memo wake  # check it
mv ~/.optmem/memory ~/.optmem/memory-v1 && mv ~/.optmem/memory-v2 ~/.optmem/memory
```

`migrate` only reads the v1 store, so it stays a backup until you delete it.
`TREE/`, `config` and `heat.db` are copied as they are: ids do not change.

## Code wiki

Markdown pages that map a repo's code, for agents to look things up in. Only
`memo wiki` reads them: `wake` never does, so they cost nothing per session.
The wiki lives in `~/.optmem/wiki`, or in `$WIKI_DIR` if set.

- `sources.json` says where each page comes from: `repo` (a path), `branch`,
  optional `paths` (folders to include) and `build` (a shell command whose
  output fills the page). A page with no entry is hand-written and never
  refreshed.
- `state.json` keeps, per page, a hash of each source file's signatures as of
  the last build.
- A page goes stale only when a signature changes. Python is read with `ast`;
  JS and TS by brace counting, including interface and type fields; other
  languages by Universal Ctags when installed (`brew install universal-ctags`),
  else any edit to such a file counts. Edits inside a body never do.

```sh
memo wiki                          # every page: fresh, stale, or no baseline
memo wiki api routes login         # lines of the api page that hold all three words
memo wiki mark api                 # the api page matches the branch tip
memo wiki mark api 1a2b3c4         # ... or the commit it was built from
memo wiki refresh                  # fetch, then rebuild the stale pages
```

`refresh` runs each page's `build` and replaces only the text between
`<!-- memo:build -->` and `<!-- /memo:build -->` in the page. Pages without a
build command are reported, so you can update them by hand and then `mark`.

An example `sources.json`:

```json
{
  "api": {"repo": "~/code/api", "branch": "develop", "build": "sh ~/.optmem/wiki/build/api.sh"},
  "web": {"repo": "~/code/web", "branch": "develop", "paths": ["src/"]}
}
```

What counts as a signature: a class with its bases and decorators; a function
or method with its parameters, return type and decorators; a module or class
variable's name; and, in TypeScript, every field of an `interface`, `enum` or
object `type`. Tests, migrations, comments and anything inside a body do not
count. Reading only from `origin/<branch>` means no checkout and no build.

Why: a lookup like "which file handles POST /farms" costs about 250 tokens from
a page, against 3,000 to 8,000 tokens of searching the code.

Known limits: JS and TS are read line by line, not parsed, so a return type
that wraps after the closing `)` keeps only its first line. A C++ struct
declared inside a function body can mark a page stale.
