# Recap — When to use what

Quick plain-English cheat sheet. If you're stuck deciding which tool fits, scan the "use when" column.

| Topic | Use when... |
|---|---|
| `groupby` | you want one summary number **per category** — e.g. average charge per region. |
| `pivot_table` | you want a summary across **two categories at once**, laid out like a spreadsheet (rows x columns). |
| `.agg` | you want **multiple different summaries** (min, max, mean...) in one go, instead of separate calls. |
| `crosstab` | you want to **count** how often two categorical columns occur together. |
| `concat` | you have **separate files/tables with the same columns** and just want to stack them (e.g. 2017 sales + 2018 sales). No shared key needed. |
| `merge` | you have **two related tables linked by a common column** (like a SQL join) and want to pull matching info together. |
| `apply` | the transformation is **too custom** for a built-in pandas function — write your own function and run it per row/value. |
| `lambda` | the custom logic is **short enough for one line** — used inline instead of writing a whole `def`, usually paired with `apply`/`sort_values`/`filter`/`map`. |
| `del` | you want to **permanently remove** a column/variable/list item — not just clear its value. |
| List comprehension `[...]` | build a **new list** from another iterable, with optional filtering, in one line. |
| Dict comprehension `{k: v ...}` | build a **new dict** the same way — key/value pairs from a loop. |
| Set comprehension `{...}` | same idea, but you want **unique values only** (auto-dedupes). |
| Generator expression `(...)` | you want to loop through values **one at a time without storing them all in memory** — good for huge data, but it gets used up after one pass. |
| `zip` | you need to **loop through two (or more) lists together**, position by position, instead of indexing each manually. |
| `map` | you want to **transform every item** in a plain list into something else. |
| `filter` | you want to **keep only some items** from a plain list, based on a condition. |
| `reduce` (from `functools`) | you want to **collapse a whole list into one single value** (like a manual `sum()`). Rarely needed in pandas — `.sum()`/`.agg()` usually do the job already. |
| `sort_values` with `key` | normal sorting isn't quite right (e.g. case sensitivity) — `key` lets you **transform values just for sorting**, without changing the actual data. |

## The short version

- **Summarizing one category** → `groupby`
- **Summarizing two categories at once** → `pivot_table`
- **Multiple stats in one call** → `.agg`
- **Counting category combinations** → `crosstab`
- **Same-shape tables, stack them** → `concat`
- **Different tables, linked by a key** → `merge`
- **Custom row-by-row logic** → `apply` (+ `lambda` if it's short)
- **Remove something for good** → `del`
- **Build a new list/dict/set quickly** → comprehensions
- **Process huge data without loading it all into memory** → generator expression
- **Loop through multiple lists together** → `zip`
- **Transform every item** → `map`
- **Keep only some items** → `filter`
- **Collapse to one value** → `reduce` (or just use pandas `.sum()`/`.agg()`)
- **Custom sort order** → `sort_values(key=...)`
