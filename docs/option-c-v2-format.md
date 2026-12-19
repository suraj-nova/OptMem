# Option C: structured v2 log format

Starts from `feat/sharp-memory` (option A). A already gives pins, modules and
ranked search with the v1 log unchanged. C moves tags out of the text into a
fixed-width header, as in the hybrid spec:

    #<id> <YYYY-MM-DDTHH:MMZ>|<module:12>|<TAG:8>|<text>

## Decisions needed before code

| Question | Options | Lean |
|---|---|---|
| Record size | v1 is 320 bytes and holds 280 text bytes. The header adds 23 bytes (time 7, module 13, tag 9, minus v1's space). | `LOG_REC = 352`, text limit stays 280 |
| Old memories | Convert in place, or keep v1 `LOG.txt` read-only and start `LOG2.txt` | Convert into a new dir, swap only after `test.py` and a wake diff pass |
| Tree | The v1 summaries cover ids, not bytes, so `TREE/` survives a same-id conversion | Keep `TREE/` as is |
| Time | v1 stores only the date | Old records get `T00:00Z` |

## Steps

1. `memo migrate <new_dir>`: read v1 records, split `[PIN] [@mod]` prefixes into header fields, write v2 records with the same ids, copy `TREE/` and `config`.
2. `parse()` and `records()` read both formats (detect by record size), so `recall`, `zoom` and `wake` work during the switch.
3. `index()` reads tag and module from the header, not the text prefix.
4. Tests: migrate a synthetic 5000-memory v1 store; wake, recall and search give the same output before and after.
5. Swap: point `MEMORY_DIR` at the new dir; keep the v1 dir as a backup.

## Out of scope

- Dropping `nap`/`zoom`: C keeps the summary tree, unlike the spec's v2.
