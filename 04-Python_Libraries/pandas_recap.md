# Recap: Pandas — concepts learned from the restaurant orders exercise

Quick revision notes — concepts, not the program itself. Examples reference `data.tsv.txt` (columns: `order_id`, `quantity`, `item_name`, `choice_description`, `item_price`).

## 1. `groupby()` doesn't compute anything by itself

- `df.groupby(by="item_name")` only **splits** rows into buckets (one per unique `item_name`) — it returns a `DataFrameGroupBy` object, not a table of results.
- The pattern is **split → apply → combine**:
  ```python
  df.groupby(by="item_name")["quantity"].sum()
  #      ↑ split              ↑ pick col   ↑ apply (combine each group into one number)
  ```
- Printing a bare `groupby()` result shows `<pandas.core.groupby.generic.DataFrameGroupBy object at 0x...>` — that's Python's default "object living at this memory address" message, not an error.



## 2. `Series.replace()` vs `Series.str.replace()`

- `series.replace("\$", "")` does **exact whole-value matching** — it only replaces cells that equal `"\$"` exactly, so on values like `"$2.39"` nothing matches.
- `series.str.replace("$", "")` applies the replacement **element-wise**, treating each cell as text and replacing the substring inside it — this is what you want for stripping a `$` prefix from every row.
- `regex=False` treats the pattern as a literal string. `$` is a regex special character (end-of-string anchor), so passing it without `regex=False` is only safe because a lone `$` doesn't behave like an anchor in this position — being explicit with `regex=False` avoids relying on that.



## 3. Python-style prefix/suffix removal has a pandas equivalent

- Python: `"$2.39".removeprefix("$")`
- Pandas: `series.str.removeprefix("$")` / `series.str.removesuffix("...")` — safer than `.replace()` since it only strips the character when it's actually at that specific end, not anywhere in the string.



## 4. `.head()` limits rows — don't chain it before reuse

- `series.head()` returns only the **first 5 rows** by default.
- Mistake made here: `clean_item_price = df["item_price"].str.replace(...).head()` then later `df["item_price"] = clean_item_price` — this only assigns cleaned values to the first 5 rows; the rest become `NaN` because pandas aligns by index and the other rows have no match in the (truncated) Series.
- Fix: only call `.head()` when you're just *previewing* output, never when the result feeds into further computation.



## 5. Assigning one column back into a DataFrame

- Wrong: `df = clean_series` — this throws away the entire DataFrame and replaces the variable with just that one column.
- Right: `df["item_price"] = clean_series` — overwrites just that column in place; every other column (`order_id`, `quantity`, `item_name`, `choice_description`) stays untouched.
- This is pandas' equivalent of JS's `{...obj, item_price: newValue}` — except pandas mutates in place rather than building a new object.



## 6. String columns loaded from CSV/TSV are text, not numbers — even if they look numeric

- `pd.read_csv(...)` reads `item_price` as strings like `"$2.39"` because of the `$` — even after removing the `$`, the column is still text (`"2.39"`), not a float.
- Multiplying a string column by an int column (e.g. `quantity * item_price`) doesn't error immediately — Python/pandas silently does **string repetition** (`"2.39" * 3 → "2.392.392.39"`), producing garbage that only surfaces later (e.g. `sort_values` throwing `TypeError: '<' not supported between instances of 'str' and 'int'`).
- Fix: convert explicitly after cleaning — `df["item_price"] = df["item_price"].str.replace("$", "", regex=False).astype(float)`.



## 7. Multiplying two Series only works if their index means the same thing

- `df["item_price"] * grouped_quantity_series` is wrong when one Series is indexed **per row** (e.g. one row per order line) and the other is indexed **per group** (e.g. one row per `item_name`) — pandas aligns by index, and these two don't correspond to the same thing row-for-row.
- Fix: do the row-level multiplication first (`quantity * item_price`, both from the same row), *then* `groupby(...).sum()` the result — never multiply two Series that came from different levels of aggregation.



## 8. Series vs DataFrame

- **Series** — a single labeled column (1-D array + an index). `pd.Series([10, 20, 30])` or with custom labels: `pd.Series([90, 85], index=["math", "science"])`.
- **DataFrame** — a 2-D table (rows & columns), essentially multiple Series sharing the same index. Can be built from a dict of columns (`pd.DataFrame({"name": [...], "score": [...]})`) or a list of rows with `columns=[...]`.



## 9. `df.loc[]` vs `df.iloc[]`

- `df.loc[]` — selects by **label** (the actual index value, or a boolean condition). Works with whatever the index *is*, even if it's been reordered, filtered, or set to something non-numeric.
  ```python
  df.loc[0]                       # row labeled 0
  df.loc[0:2]                     # rows labeled 0, 1, 2 — inclusive of both ends!
  df.loc[df["quantity"] > 5]      # rows matching a condition
  df.loc[0, "item_name"]          # row 0, column 'item_name'
  ```
- `df.iloc[]` — selects by **integer position**, exactly like Python list indexing. Ignores what the labels actually are — always counts from `0`.
  ```python
  df.iloc[0]                      # the 1st row, whatever its label is
  df.iloc[0:2]                    # 1st and 2nd rows — exclusive of the end, like a normal slice
  df.iloc[0, 2]                   # 1st row, 3rd column, by position
  ```
- **The key trap:** `.loc[0:2]` and `.iloc[0:2]` look identical but behave differently —
  - `.loc` slicing is **label-based and inclusive**: `0:2` gives rows labeled 0, 1, *and* 2 (3 rows).
  - `.iloc` slicing is **position-based and exclusive**: `0:2` gives positions 0 and 1 only (2 rows) — same rule as regular Python list/string slicing.
- **Why it matters after filtering:** if you do `filtered = df[df["quantity"] > 1]`, the row labels stay whatever they originally were (e.g. 4, 7, 12 — not 0, 1, 2). `filtered.loc[4]` still finds the row labeled 4, but `filtered.iloc[0]` gets the *first remaining row* regardless of its original label. Use `.iloc` when you want "the Nth row of what's left"; use `.loc` when you want "the row originally labeled X."

---



## Must-know functions & attributes (using `data.tsv.txt`)

```python
import pandas as pd
df = pd.read_csv("../assets/data.tsv.txt", sep="\t")
```



### Loading & inspecting


| Function/Attribute            | What it does                                                              |
| ----------------------------- | ------------------------------------------------------------------------- |
| `pd.read_csv(path, sep="\t")` | load a delimited file into a DataFrame (`sep="\t"` for tab-separated)     |
| `df.shape`                    | `(rows, columns)` tuple, e.g. `(4622, 5)`                                 |
| `df.columns`                  | list of column names                                                      |
| `df.dtypes`                   | data type of each column                                                  |
| `df.head(n)` / `df.tail(n)`   | first/last `n` rows (default 5)                                           |
| `df.describe()`               | summary stats (count, mean, std, min, max, quartiles) for numeric columns |
| `df.info()`                   | column names, types, non-null counts in one summary                       |
| `df.isnull().sum()`           | count of missing (`NaN`) values per column                                |




### Selecting & filtering


| Function/Attribute       | What it does                           |
| ------------------------ | -------------------------------------- |
| `df["col"]`              | select one column as a Series          |
| `df[["col1", "col2"]]`   | select multiple columns as a DataFrame |
| `df[df["quantity"] > 1]` | filter rows by a condition             |
| `df.loc[0]`              | select row(s) by label/index           |
| `df.iloc[0]`             | select row(s) by integer position      |




### Cleaning & transforming


| Function/Attribute                                    | What it does                                                   |
| ----------------------------------------------------- | -------------------------------------------------------------- |
| `series.str.replace(old, new, regex=False)`           | element-wise substring replacement                             |
| `series.str.removeprefix(s)` / `.str.removesuffix(s)` | strip a fixed prefix/suffix from each value                    |
| `series.astype(float)`                                | convert a column's type (e.g. cleaned price strings → numbers) |
| `df["new_col"] = df["a"] * df["b"]`                   | create a new column from row-wise math on existing columns     |




### Aggregating


| Function/Attribute                      | What it does                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------ |
| `df.groupby("col")`                     | split rows into groups by a column's values (needs an aggregation to produce output) |
| `df.groupby("col")["other_col"].sum()`  | total of `other_col` per group                                                       |
| `series.sort_values(ascending=False)`   | sort values, largest first                                                           |
| `series.count()` / `.sum()` / `.mean()` | aggregate functions usable after `groupby` or directly on a Series                   |


