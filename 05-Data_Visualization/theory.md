# Data Visualization — Theory

Goal of this module: understand **which tool** and **which chart type** to reach for, and **why**, the way a data analyst/data scientist actually decides on the job — not just how to call a plotting function.

---

## 1. The three libraries — Matplotlib, Seaborn, Plotly

### Matplotlib
- The foundational plotting library in Python. Almost everything else (Seaborn, Pandas `.plot()`) is built on top of it.
- Low-level: you control every pixel (axis ticks, labels, colors, layout) but you write more code to get there.
- Static output (an image), not interactive by default.

**When to use it:**
- You need precise, custom control over a figure (e.g., a very specific report chart, publication-quality figure).
- You're building a custom chart type that Seaborn doesn't have a shortcut for.
- You need to combine/arrange multiple plots in a custom grid (`subplots`).

**Real-world scenario:** You're finalizing a chart for a PDF report going to leadership — exact fonts, exact colors matching the company deck, annotations pointing at specific data points. Matplotlib gives you that fine control.

---

### Seaborn
- Built on top of Matplotlib. Higher-level, statistical-plotting focused.
- Works beautifully with **Pandas DataFrames** directly (`sns.boxplot(data=df, x=..., y=...)`) — no manual data wrangling into arrays.
- Has good-looking defaults (colors, styles) out of the box, and built-in statistical aggregation (e.g., automatically shows confidence intervals, computes group means).

**When to use it:**
- Fast **exploratory data analysis (EDA)** — you want to quickly see distributions, relationships, correlations across many columns.
- Statistical plots: box plots, violin plots, pair plots, heatmaps (e.g., correlation matrix), regression plots.
- You want good defaults with minimal code, especially early in analysis when you're still exploring.

**Real-world scenario:** You just got a new dataset (say, customer churn data). Before building any model, you want to quickly check: does churn differ by contract type? Is monthly charge correlated with tenure? Seaborn's `boxplot`, `pairplot`, and `heatmap` get you there in 3–4 lines each — this is the bulk of day-1 EDA work for an analyst/data scientist.

---

### Plotly
- Interactive, browser-based plotting (hover tooltips, zoom, pan, click-to-filter legends).
- Great for **dashboards** and anything meant to be explored by someone else (not just you, in a notebook).
- Can be embedded in web apps (Dash, Streamlit) directly.

**When to use it:**
- Building a **dashboard** or a deliverable stakeholders will interact with themselves (hover over a point to see exact values, zoom into a time range).
- Presenting where interactivity adds real value — e.g., a large time series where someone wants to zoom into a specific quarter.
- Final polished visuals for **stakeholder-facing** presentations/web apps, as opposed to your own internal exploration.

**Real-world scenario:** You've finished analysis on sales trends and need to hand a live dashboard to the sales team so they can filter by region and hover over months to see exact revenue. Plotly (often via Dash/Streamlit) is built for exactly this — Matplotlib/Seaborn images can't do that.

---

### Quick decision guide

| Need | Use |
|---|---|
| Fast EDA on a DataFrame, statistical plots | **Seaborn** |
| Full manual control / custom static report figure | **Matplotlib** |
| Interactive chart / dashboard for others to explore | **Plotly** |

In practice: you'll often start with **Seaborn** for exploration, drop to **Matplotlib** to fine-tune a specific chart for a report, and reach for **Plotly** when the output needs to be interactive or embedded in a dashboard. All three coexist in a real workflow — it's not "pick one forever."

---

## 2. Univariate, Bivariate, Multivariate Analysis

This is about **how many variables you're looking at together** in one chart/analysis — and it directly drives which chart type is correct.

### Univariate (1 variable)
Looking at **one column at a time** — its distribution, spread, central tendency, outliers.

- **Numerical column** → histogram, box plot, KDE (density) plot
- **Categorical column** → count plot (bar chart of frequencies), pie chart

**When/why:** Always your **first step** with a new dataset. Before comparing anything, you need to know: what's the range of this variable? Is it skewed? Are there outliers? What are the categories and how frequent is each?

**Real-world scenario:** Before building a churn model, you check the univariate distribution of `monthly_charges` — is it normally distributed or skewed? You check the univariate distribution of `churn` (categorical: Yes/No) — is the dataset balanced or heavily skewed toward "No churn" (this affects model choice later).

---

### Bivariate (2 variables)
Looking at the **relationship between two columns**.

- **Numerical vs Numerical** → scatter plot, line plot (regression/trend)
- **Numerical vs Categorical** → box plot, violin plot, bar plot (grouped means)
- **Categorical vs Categorical** → grouped/stacked bar chart, crosstab heatmap

**When/why:** Used once you have a specific question of the form "does X relate to Y?" — this is where you start finding actual **insights**, not just descriptive stats.

**Real-world scenario:** "Does tenure (numerical) relate to monthly charges (numerical)?" → scatter plot. "Does churn (categorical) differ by contract type (categorical)?" → grouped bar chart. "Do churned customers have higher monthly charges (numerical) than non-churned (categorical)?" → box plot.

---

### Multivariate (3+ variables)
Looking at **three or more variables together** — how they jointly interact.

- Scatter plot with a third variable encoded as **color/hue** (e.g., `sns.scatterplot(x=, y=, hue=)`)
- Scatter plot with a fourth variable encoded as **size**
- `pairplot` — grid of all pairwise scatter plots across many numerical columns at once, often colored by a categorical variable
- Heatmap of a full correlation matrix (many numerical variables at once)
- Facet grids (`sns.FacetGrid` / `catplot` with `col=`/`row=`) — same chart repeated per category, so you compare subgroups side-by-side

**When/why:** Real-world questions are rarely about just 2 variables — you often need to know if a relationship *holds across groups*, or if a third factor is actually driving what looked like a 2-variable relationship (this is the idea behind confounding variables).

**Real-world scenario:** "Does the relationship between tenure and monthly charges (bivariate) change depending on contract type?" → scatter plot of tenure vs. monthly charges, colored (`hue`) by contract type. This can reveal that what looked like one trend is actually different trends per group — a classic insight that a 2-variable chart would hide.

---

### Decision guide

| Question shape | Analysis type | Typical chart |
|---|---|---|
| "What does this column look like?" | Univariate | Histogram, box plot, count plot |
| "Does X relate to Y?" | Bivariate | Scatter, grouped box plot, bar chart |
| "Does the X–Y relationship change by group Z?" | Multivariate | Scatter with hue, facet grid, pairplot |

---

## 3. How this fits into a real analyst/data scientist workflow

1. **Load data** → check shape, dtypes, missing values.
2. **Univariate EDA** on every important column → understand distributions, spot outliers/skew, check class balance.
3. **Bivariate EDA** driven by your actual business question(s) → find relationships worth reporting.
4. **Multivariate EDA** to check if those relationships hold across segments, or if a third variable is a confounder.
5. **Communicate findings**:
   - Internal, exploratory → Seaborn/Matplotlib in a notebook.
   - Final report/PDF → polished Matplotlib figure.
   - Stakeholder dashboard → Plotly (often via Dash/Streamlit).

This EDA → insight → communication pipeline **is** the core day-to-day work of a data analyst, and the first stage of any data scientist's modeling workflow (you can't build a good model on data you don't understand).

---

## Dataset for this module

- Task sheet: `assets/Data Visualisation TaskSheet.docx` (load any dataset, produce all types of visualization + insights).
- Primary dataset: `assets/mtcars.csv` — 32 cars, columns: `model, mpg, cyl, disp, hp, drat, wt, qsec, vs, am, gear, carb`. Good mix of numerical columns (mpg, hp, wt, disp...) and categorical/binary ones (cyl, vs, am, gear) — enough to practice univariate, bivariate, and multivariate analysis end to end.
- If you want a second, richer dataset for extra practice, **Seaborn's built-in datasets** are useful too:
  - `sns.load_dataset("tips")` — restaurant bills/tips, mix of numerical + categorical.
  - `sns.load_dataset("titanic")` — classic, lots of categorical variables, good for count/bar plots.
