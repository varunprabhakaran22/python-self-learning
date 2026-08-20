# Recap: List, Set, Tuple, Dict

Quick revision notes — concepts, not the program itself.

## 1. Comparison table

| Feature | List | Set | Tuple | Dict |
|---|---|---|---|---|
| Syntax | `[1, 2, 3]` | `{1, 2, 3}` | `(1, 2, 3)` | `{"key": "value"}` |
| Ordered | Yes | No | Yes | Yes (insertion order, since 3.7) |
| Mutable | Yes | Yes | **No** | Yes |
| Duplicates allowed | Yes | **No** | Yes | Keys: **No** · Values: Yes |
| Indexing (`x[0]`) | Yes | **No** | Yes | No — access by key instead |
| Slicing (`x[1:3]`) | Yes | **No** | Yes | No |
| Access by | position (index) | membership only | position (index) | key |
| Typical use | a sequence of items you'll change | unique items, membership/math ops | fixed data that shouldn't change | labeled/related data (key → value) |

## 2. Why each restriction exists
- **Set has no indexing/slicing**: a set has no guaranteed order, so "the 2nd item" is meaningless. You can only ask "is X in here?", not "what's at position 2?".
- **Set disallows duplicates**: that's its whole purpose — automatically de-duplicates whatever you put in.
- **Tuple is immutable**: once created, you can't `append`/`remove`/change an item. Any "change" (like `point + (30,)`) actually builds a *new* tuple — the original is untouched. This is why tuples only have 2 methods (`count`, `index`) instead of a dozen.
- **Dict has no indexing by position**: `car[0]` doesn't work — dicts are accessed by **key**, not position. `car["brand"]` works because `"brand"` is a key.

## 3. Where to use what
- **List** → default choice for an ordered collection you expect to grow/shrink/reorder (e.g. list of cars, tasks, scores).
- **Set** → you only care about *uniqueness* or fast membership checks (`x in my_set`), or you need math operations like union/intersection (e.g. finding common elements between two groups).
- **Tuple** → data that represents a fixed, unchanging group of values (e.g. a coordinate `(x, y)`, a date `(year, month, day)`) — using a tuple signals to readers "this won't change."
- **Dict** → you need to look things up by a meaningful label instead of position (e.g. `car["year"]` instead of remembering "year is the 3rd item").

## 4. Method families worth remembering
- **List**: `append`, `insert`, `remove`, `pop`, `sort`, `reverse`, `extend`, `count`, `index`, `copy`, `clear`.
- **Set**: `add`, `update`, `discard` (safe), `remove` (raises if missing), plus math ops — `union`, `intersection`, `difference`, `symmetric_difference`, `issubset`.
- **Tuple**: only `count` and `index` — no add/remove methods exist, because tuples can't be modified.
- **Dict**: `get` (safe access with optional default) vs `[]` (raises `KeyError` if missing), `update`, `pop`, `keys`, `values`, `items`, `copy`, `clear`.

## 5. Slicing recap (applies to List & Tuple)
- `x[start:stop]` — includes `start`, **excludes** `stop`.
- Default step is `+1` (left to right). `start` must come *before* `stop` in that direction, or you get an empty result.
- Negative step (e.g. `x[-2:-4:-1]`) walks right to left — for this to work, `start` must be the *later* position and `stop` the earlier one (still exclusive).
- `x[::-1]` is the common idiom for "reverse the whole sequence."
