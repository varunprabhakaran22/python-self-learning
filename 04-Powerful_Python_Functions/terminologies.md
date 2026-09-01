# Data Analysis Terminologies

Definitions + examples. Sample data embedded below so you don't need to open the source files while reading.

## Sample data used in examples

**`data.tsv.txt`** (restaurant orders, one row per order line):

| order_id | quantity | item_name | choice_description | item_price |
|---|---|---|---|---|
| 1 | 1 | Chips and Fresh Tomato Salsa | NULL | $2.39 |
| 1 | 1 | Izze | [Clementine] | $3.39 |
| 1 | 1 | Nantucket Nectar | [Apple] | $3.39 |
| 2 | 2 | Chicken Bowl | [Tomatillo-Red Chili Salsa (Hot), ...] | $16.98 |
| 3 | 1 | Chicken Bowl | [Fresh Tomato Salsa (Mild), ...] | $10.98 |
| 3 | 1 | Side of Chips | NULL | $1.69 |
| 4 | 1 | Steak Burrito | [Tomatillo Red Chili Salsa, ...] | $11.75 |
| 4 | 1 | Steak Soft Tacos | [Tomatillo Green Chili Salsa, ...] | $9.25 |
| 5 | 1 | Steak Burrito | [Fresh Tomato Salsa, ...] | $9.25 |
| 5 | 1 | Chips and Guacamole | NULL | $4.45 |
| 6 | 1 | Chicken Crispy Tacos | [Roasted Chili Corn Salsa, ...] | $8.75 |
| 7 | 1 | Chicken Bowl | [Fresh Tomato Salsa, ...] | $11.25 |
| 7 | 1 | Chips and Guacamole | NULL | $4.45 |
| 8 | 1 | Chicken Burrito | [Tomatillo-Green Chili Salsa (Medium), ...] | $8.49 |
| 9 | 1 | Chicken Burrito | [Fresh Tomato Salsa (Mild), ...] | $8.49 |
| 9 | 2 | Canned Soda | [Sprite] | $2.18 |
| 10 | 1 | Chicken Bowl | [Tomatillo Red Chili Salsa, ...] | $8.75 |

**`Sales Transactions-2019.csv`** (business sales ledger, one row per line item sold):

| Date | Voucher | Party | Product | Qty | Rate | Gross | Disc | Voucher Amount |
|---|---|---|---|---|---|---|---|---|
| 1/4/2019 | Sal:687 | BALAJI PLASTICS | DONA-VAI-9100 | 1 | 1,730.00 | 1,730.00 | | 3,460.00 |
| 1/4/2019 | Sal:687 | BALAJI PLASTICS | SMART BOUL(48) | 1 | 1,730.00 | 1,730.00 | | |
| 1/4/2019 | Sal:688 | BALAJI PLASTICS | Vishnu Ice | 110 | 18.5 | 2,035.00 | | 2,035.00 |
| 1/4/2019 | Sal:689 | BALAJI PLASTICS | 100LEAF -SP | 3 | 585 | 1,755.00 | | 1,755.00 |
| 2/4/2019 | Sal:1 | Tvr | BAHUBALI WINE | 110 | 25 | 2,750.00 | | 5,166.00 |
| 2/4/2019 | Sal:1 | Tvr | PP 5*6 | 10 | 155 | 1,550.00 | 1,550.00 | |
| 2/4/2019 | Sal:1 | Tvr | 22MRP THREADS | 24 | 14 | 336 | | |
| 2/4/2019 | Sal:1 | Tvr | ROBO 13*16 BLUE | 200 | 10.4 | 2,080.00 | | |
| 2/4/2019 | Sal:2 | BSR | SILVER POUCH 9*12 | 50 | 95 | 4,750.00 | | 4,750.00 |
| 2/4/2019 | Sal:3 | K.RAVIKUMAR-VGIRI | 4*5 MEET | 30 | 16 | 480 | | 9,380.00 |
| 2/4/2019 | Sal:3 | K.RAVIKUMAR-VGIRI | 5*6 ANKIT(20MIC) | 25 | 23 | 575 | | |
| 2/4/2019 | Sal:3 | K.RAVIKUMAR-VGIRI | 5*6 Poly | 30 | 22 | 660 | | |
| 2/4/2019 | Sal:3 | K.RAVIKUMAR-VGIRI | CYCLE-BK-13*16 | 100 | 13 | 1,300.00 | | |

---

## 1. Discrete vs Continuous

- **Discrete:** countable, distinct values — usually whole numbers, with gaps between possible values.
  - `quantity` in the orders table — always 1 or 2, never 1.5. You can't order half an item.
- **Continuous:** can take any value within a range, including fractions/decimals.
  - `item_price` — $2.39, $3.39, $16.98... could in theory be any decimal value.

## 2. Categorical vs Numerical

- **Categorical:** labels/groups — described in words, not measured in quantity.
  - `item_name` ("Chicken Bowl", "Steak Burrito") or `Party` in the sales table ("BALAJI PLASTICS", "Tvr").
- **Numerical:** actual numbers you can do math on — splits further into discrete/continuous (above).
  - `Qty`, `Rate`, `Gross` in the sales table.

## 3. Nominal vs Ordinal

Both are sub-types of categorical data.

- **Nominal:** categories with no inherent order.
  - `Product` in the sales table — "DONA-VAI-9100" isn't "more" or "less" than "SMART BOUL(48)", just different.
- **Ordinal:** categories that have a meaningful order, but no fixed numeric "distance" between them.
  - Not present in these two files, but common elsewhere — e.g. a rating scale like small/medium/large, or low/medium/high priority.

## 4. Interval vs Ratio

Both are sub-types of numerical data.

- **Interval:** numeric, ordered, equal spacing between values — but no true zero (zero doesn't mean "none").
  - Example (not in our data): temperature in Celsius — 0°C isn't "no temperature," it's just a point on the scale.
- **Ratio:** numeric, ordered, equal spacing, **and** has a true zero (zero means "none").
  - `item_price` or `Voucher Amount` — $0 genuinely means no money; $20 is twice $10. Almost all our numeric columns are ratio data.

## 5. Mean, Median, Mode (central tendency)

- **Mean:** the average — sum of values divided by count.
  - Looking at the sample `item_price` values (2.39, 3.39, 3.39, 16.98, 10.98, 1.69, 11.75, 9.25, 9.25, 4.45, 8.75, 11.25, 4.45, 8.49, 8.49, 2.18, 8.75) — add them all and divide by 17 rows to get the mean.
- **Median:** the middle value once sorted — less affected by extreme values than the mean.
  - Sort those same prices; the middle one (9th of 17) is the median — notice the $16.98 outlier barely shifts it, while it *does* pull the mean upward.
- **Mode:** the most frequently occurring value.
  - `quantity` = 1 appears far more often than any other value in the sample rows — that's the mode.

## 6. Variance & Standard Deviation (spread)

- **Variance:** how far values are spread out from the mean, on average (in squared units).
- **Standard deviation:** the square root of variance — same units as the original data, easier to interpret.
  - The sales table's `Rate` column ranges from 10.4 to 1,730.00 in just the sample above — a large standard deviation, meaning prices vary a lot. Compare that to `quantity` in the orders table, which barely varies (mostly 1s and 2s) — small standard deviation.

## 7. Outlier

- A value that sits far outside the normal range of the rest of the data — can skew the mean without affecting the median much.
  - In the sales sample, `Rate` = 1,730.00 (for DONA-VAI-9100) stands out sharply against rates like 10.4, 13, 14, 16 for other products — a likely outlier worth double-checking (data entry error? genuinely a premium item?).

## 8. Null / Missing Values

- Cells with no recorded data — shown as `NaN` in pandas.
  - `choice_description` in the orders table is `NULL` for simple items like "Chips and Fresh Tomato Salsa" that have no customization. `Disc` and `Voucher Amount` in the sales table are also frequently blank.

## 9. Duplicate Rows

- Rows that are exact (or near-exact) repeats of another row — often need to be identified and removed before analysis.
  - `df.duplicated().sum()` to count them, `df.drop_duplicates()` to remove them. (None of the sample rows above are exact duplicates, but this is common in raw exports.)

## 10. Correlation

- A measure of whether two numeric columns tend to move together (positively, negatively, or not at all).
  - In the sales table, do higher `Qty` values go with higher `Gross`? Compare: Qty=200 (ROBO 13*16 BLUE) → Gross=2,080; Qty=1 (DONA-VAI-9100) → Gross=1,730. Not a strict pattern here — checking `df[["Qty", "Gross"]].corr()` would quantify the relationship precisely.

## 11. Skew

- A measure of how lopsided a distribution is compared to a symmetric bell curve — one tail longer than the other.
  - `item_price` in the orders table is right-skewed — most items sit around $2–$11, but a few combo meals ($16.98) stretch the distribution's tail to the right.

## 12. Wide vs Long Format

- **Wide format:** one row per entity, with many columns — often one column per category/time-period.
- **Long format:** one row per (entity, attribute) pair — fewer columns, with a "type" column identifying what each row represents.
  - Both sample tables above are in **long format** — each row is one transaction/order line, with a single `item_name`/`Product` column rather than a separate column per possible product. `pivot_table` converts long → wide (e.g. one column per item); `pd.melt()` converts wide → long.

---

# From Data to Question to Function

The real skill: looking at a dataset, framing the right question, and knowing which function answers it. Here's the thinking process, broken into repeatable steps.

## Step 1 — Identify the grain of one row

Before anything else, ask: **what does one row represent?**

- In `data.tsv.txt`, one row = one item within one order (not "one order" — a single order can span multiple rows).
- In `Sales Transactions-2019.csv`, one row = one product line within one voucher/sale.

This matters because most beginner mistakes (like multiplying two differently-grouped Series, covered in `pandas_recap.md`) come from forgetting the grain and mixing row-level data with already-aggregated data.

## Step 2 — Is the question about ONE column, or a RELATIONSHIP between columns?

- **One column alone** ("what's the typical price?", "how many unique items are there?") → summary functions: `.describe()`, `.mean()`, `.value_counts()`, `.nunique()`.
- **A relationship between two or more columns** ("total revenue *per item*", "which party buys the most") → grouping/joining functions: `groupby`, `pivot_table`, `crosstab`, `corr`, `merge`.

Most real questions are the second kind — that's why `groupby` shows up so often.

## Step 3 — The real hack: match column TYPES to the function

This is the fastest way to pick the right tool. Look at the types of the columns involved in your question (categorical vs numerical, from the sections above):

| Column types in your question | What you're really asking | Function to reach for |
|---|---|---|
| Categorical + Numerical | "total/average X *per* category" | **`groupby`** |
| Categorical + Categorical | "how do these two categories combine / how often" | **`crosstab`** |
| Categorical + Categorical + Numerical | "value broken down by *two* categories at once" | **`pivot_table`** |
| Numerical + Numerical | "do these two numbers move together?" | **`.corr()`** or a scatter plot |
| Two separate tables, shared key column | "bring related info from another table together" | **`merge`** |
| Same structure, different batches | "stack these datasets together" | **`concat`** |

**Worked example from our data:** "Which item earns the most revenue?"
- `item_name` is categorical, `revenue` (quantity × price) is numerical → categorical + numerical → **`groupby("item_name")["revenue"].sum()`**. This is exactly the pattern from `pandas_recap.md` section 1.

**Another example:** "How many orders of each item came from repeat vs new customers?"
- `item_name` is categorical, "repeat/new" is also categorical → categorical + categorical → **`crosstab`**.

## Step 4 — Discrete vs continuous decides HOW to aggregate, not WHETHER to

Once you know you need `groupby`/`pivot_table`, the discrete/continuous distinction tells you *which* aggregation makes sense:

- **Discrete numeric columns** (like `quantity`) → `.sum()` or `.count()` are usually meaningful — "total items sold" is a real, addable quantity.
- **Continuous numeric columns** (like `item_price`) → `.mean()` or `.median()` usually make more sense than `.sum()` — summing unrelated prices across many rows (e.g. "total of all item prices ever charged") is rarely a meaningful business question, while "average price" is.

**Quick gut-check:** if summing the column would answer a real question ("how many units did we sell total?"), it's discrete-like — sum it. If summing feels meaningless but averaging feels natural ("what's the typical price?"), treat it as continuous — average it.

## A repeatable checklist

When you're handed a new dataset:

1. What does **one row** represent?
2. Read the question (or the question *you* want to ask) — is it about **one column**, or a **relationship**?
3. Identify the **type** of each column involved (categorical or numerical; if numerical, discrete or continuous).
4. Match those types to the table in Step 3 to pick the function.
5. If numerical, decide sum vs mean using the Step 4 gut-check.
6. Only then write the code — the function name should already be obvious before you type anything.
