# OptMem

Permanent memory for AI agents. A one-page prompt, a script, plug and play.

This fork (`feat/sharp-memory`) adds three things to
[VictorTaelin/OptMem](https://github.com/VictorTaelin/OptMem), with the same
log format: pinned memories that never blur, per-project modules, and ranked
keyword search. See [Pins, modules, ranked search](#pins-modules-ranked-search).

![how OptMem works](anim/optmem.gif)

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/suraj-nova/OptMem/feat/sharp-memory/install.sh | sh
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
| `memo nap` | answer the merges that came due |
| `memo recall <regex>` | search every memory ever recorded, word for word |
| `memo search <words>` | ranked keyword search (SQLite FTS5, BM25) |
| `memo mod <name>` | every memory noted with `--mod <name>` |
| `memo zoom <lo>-<hi>` | open a tree node into its two halves |
| `memo forget <lo>-<hi>` | drop a bad summary; the next nap rebuilds it |

Merges arrive one at a time, in the output of `note`. Nothing ever runs in the
background.

## Files

```
~/.optmem/
  memo          the tool: one file of Python 3, standard library only
  memory/
    LOG.txt     every memory, one per line, append-only, never edited
    TREE/       the summaries: a cache, rebuildable from the log alone
    index.db    SQLite cache of the log for pins, modules and search
    config      the sizes, written by `memo config`
```

```sh
memo config                  # show the sizes
memo config WAKE_LINES=300   # how many lines wake prints (96 ≈ 8k tokens)
memo config WAKE_LINES=      # back to the default
memo config PIN_LINES=8      # most pins wake shows (default 16)
```

`WAKE_LINES` is the only size worth touching, and it is a reading budget, not
a storage budget: change it whenever, in either direction, and nothing is
recomputed.

Records are fixed width, so position *is* identity and every lookup is one
seek. At a million memories (608 MB), `wake` takes 0.03s.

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
choice made and why: wake always shows those verbatim, at the top. Add
`--mod <name>` to tie a memory to a project or module.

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
Pinned, always verbatim:
#12 2026-12-01 [PIN] [@billing] API keys live in the vault, never in .env
#40 2026-12-09 [DECISION] chose Postgres over Mongo: we need joins

Timeline:
#0-31 ...
```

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

Not on this branch. Branch
[`feat/v2-format`](https://github.com/suraj-nova/OptMem/tree/feat/v2-format#hot-warm-cold)
adds tiers to wake: hot (pins, always verbatim), warm (memories a focused
lookup returned in the last `WARM_DAYS` days, verbatim), cold (the rest,
summarized). Install it with:

```sh
curl -fsSL https://raw.githubusercontent.com/suraj-nova/OptMem/feat/v2-format/memo -o ~/.optmem/memo
```
