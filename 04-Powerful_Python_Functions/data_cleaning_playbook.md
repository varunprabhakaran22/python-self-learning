# Data Cleaning Playbook

How a senior data analyst/engineer actually approaches a new, messy dataset — before doing any real analysis. The mistake beginners make is jumping straight to `.dropna()` or `.fillna()` without first understanding *what* is wrong and *why*. Real cleaning follows an order: **understand → detect → decide → act**.

Examples below reference the `Sales Transactions` files in `../assets/` (which genuinely contain messy `Party` values like `"try"`, `"#NAME?"`, `"dummy entry"` — good real practice material).

---

## 1. Understand the shape and structure first

Before touching anything, know what you're working with.

```python
df.shape          # (rows, columns)
df.info()         # column names, non-null counts, dtypes -- all at once
df.head()         # eyeball real rows, don't trust column names blindly
df.dtypes         # is each column the type it SHOULD be?
```

**Why first:** this alone often reveals problems — e.g. `Rate` loaded as `object` (text) instead of a number, because the raw CSV has commas like `"1,690.00"`. You can't clean what you haven't looked at.

## 2. Check for missing values — and *where* they cluster

```python
df.isnull().sum()                      # count of missing values per column
df.isnull().mean() * 100               # percentage missing per column
```

Don't just count — ask **why**. Missing randomly vs. clustered (e.g. only rows from one date, only one `Party`) changes whether you drop, fill, or investigate further. Filling blindly before understanding *why* something is missing is a common beginner mistake.

## 3. Check for duplicate rows

```python
df.duplicated().sum()          # how many fully duplicate rows exist
df[df.duplicated()]            # see the actual duplicate rows
```

Common in sales/transaction data from double imports or repeated entries.

## 4. Fix data types

Numbers stored as text (commas, currency symbols) and dates stored as text are the most common real-world mess.

```python
df["Rate"] = df["Rate"].str.replace(",", "").astype(float)   # "1,690.00" -> 1690.00
df["Date"] = pd.to_datetime(df["Date"])                       # text -> real date type
```

Why it matters: you can't do math/sorting/date-filtering correctly on text — `"9" > "10"` is `True` as strings, but wrong as numbers.

## 5. Check for outliers / invalid values

Not just missing — also *wrong*.

```python
df["Qty"].describe()                    # min/max/mean -- spot impossible values (negative qty?)
df[df["Qty"] < 0]                       # find the actual bad rows
```

Look for: negative quantities, absurd prices, dates in the future, zero values where they shouldn't exist.

## 6. Check uniqueness / consistency of categorical columns

```python
df["Party"].unique()          # see every distinct value
df["Party"].nunique()         # how many distinct values
```

This is how you catch inconsistent category spelling (`"southwest"` vs `"Southwest"` vs `"SW"`) and junk/test rows (`"try"`, `"dummy entry"`, `"#NAME?"`) sitting in your data — easy to miss otherwise, and they'll quietly corrupt any `groupby`/`crosstab` results downstream.

---

## More cleanup functions & practices (once the above is done)

### Handling missing values

```python
df.dropna()                          # drop rows with ANY missing value
df.dropna(subset=["Rate"])           # drop rows only if THIS column is missing
df.fillna(0)                         # replace missing with a fixed value
df["Rate"].fillna(df["Rate"].mean())  # replace missing with the column's average
```
**When to use which:** `dropna` when missing data is rare and unimportant to keep; `fillna` when the column matters too much to lose rows, and a reasonable default/average exists.

### Removing duplicates

```python
df.drop_duplicates()                        # remove full-row duplicates
df.drop_duplicates(subset=["Voucher"])      # remove duplicates based on one key column
```

### Standardizing text/categorical values

```python
df["Party"] = df["Party"].str.strip()        # remove leading/trailing whitespace
df["Party"] = df["Party"].str.lower()        # normalize case so "ABC" and "abc" match
df["region"] = df["region"].replace({"SW": "southwest"})   # fix known inconsistent labels
```

### Renaming columns for consistency

```python
df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
# "Voucher Amount" -> "voucher_amount"
```

### Resetting the index after dropping rows

```python
df = df.reset_index(drop=True)
```
**Why:** after `dropna`/`drop_duplicates`, the row index has gaps (e.g. 0,1,3,4,7...) — reset it so it's clean and sequential again.

### Filtering out obvious junk rows

```python
df = df[~df["Party"].isin(["try", "dummy entry", "#NAME?"])]
```
`~` means "NOT" — this keeps every row *except* the junk values listed.

---

## The mental model, one more time

1. **Understand** — shape, dtypes, a first look.
2. **Detect** — missing values, duplicates, bad types, outliers, inconsistent categories.
3. **Decide** — for each issue: drop it, fill it, fix it, or leave it (with a reason)?
4. **Act** — apply the fix, then re-check (`.info()`, `.isnull().sum()` again) to confirm it worked.

Cleaning isn't one function call — it's this loop, repeated until the data is trustworthy enough to analyze.
