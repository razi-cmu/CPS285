# CPS 285 Programming for Data Science
## Week 7: Data Pipelines and Visualization

This week has three parts. Part A turns the cleaning and joining steps of the last two weeks into a pipeline: a chain of small functions that takes a raw file and produces an analysis-ready table, the same way every time. Part B introduces matplotlib, the library that draws charts in Python, and the decisions behind a clear chart. Part C introduces seaborn, which builds on matplotlib to draw statistical charts straight from a DataFrame.

---

# Part A: Data Pipelines and ETL

## Why pipelines

In Weeks 5 and 6 we cleaned, enriched and joined data in notebook cells, one step after another. That works once. When next month's file arrives, you would have to rerun every cell in the right order, remember which ones changed a table in place, and hope nothing was skipped. Most errors in data work come from exactly that kind of manual repetition.

A pipeline is the same sequence of steps written as code that runs from start to end with one call. It has three stages, usually called ETL:

| Stage | What it does | Example |
|---|---|---|
| Extract | Read raw data from where it lives | `pd.read_csv`, `pd.read_json`, an API |
| Transform | Clean, add columns, join, check | everything from Weeks 5 and 6 |
| Load | Write the result where it will be used | `to_csv`, a database, a dashboard |

A good pipeline is repeatable (same input, same output), never changes the raw file, and stops loudly when the data breaks a rule instead of producing a quietly wrong table.

## A table to work with

The examples in Part A use the messy `raw` students table from Week 5 (Part C, "Why cleaning comes first"):

```python
import pandas as pd
import numpy as np

raw = pd.DataFrame({
    "name": ["Ana", "Ben", "Cy", "Ben", "Di", "Eli", "Fay"],
    "major": ["CS", " math", "cs", " math", "Stats ", "MATH", "Computer Science"],
    "gpa": ["3.7", "3.2", "3.9", "3.2", "n/a", "2.8", None],
    "credits": [15, 12, None, 12, 15, 9, 14],
    "enrolled": ["2025-08-25", "2024-08-26", "2023-08-28", "2024-08-26",
                 "2026-08-24", "25/08/2025", "2024-08-26"],
})
```

## Steps as functions

Each cleaning step from Week 5 Part C becomes a function that takes a DataFrame and returns a new one:

```python
def remove_duplicates(df):
    return df.drop_duplicates().copy()


def clean_major(df):
    df = df.copy()
    df["major"] = df["major"].str.strip().str.upper().replace({"COMPUTER SCIENCE": "CS"})
    return df


def fix_types(df):
    df = df.copy()
    df["gpa"] = pd.to_numeric(df["gpa"], errors="coerce")
    df["enrolled"] = pd.to_datetime(df["enrolled"], format="%Y-%m-%d", errors="coerce")
    return df
```

The rule is simple: take a table in, give a new table back, and never change the table you were given. The `df.copy()` on the first line of each function is what keeps that promise. Calling the functions one inside another runs the steps:

```python
students = fix_types(clean_major(remove_duplicates(raw)))
print(students)
print(raw["major"].tolist())
```

Output:

```
  name  major  gpa  credits   enrolled
0  Ana     CS  3.7     15.0 2025-08-25
1  Ben   MATH  3.2     12.0 2024-08-26
2   Cy     CS  3.9      NaN 2023-08-28
4   Di  STATS  NaN     15.0 2026-08-24
5  Eli   MATH  2.8      9.0        NaT
6  Fay     CS  NaN     14.0 2024-08-26
['CS', ' math', 'cs', ' math', 'Stats ', 'MATH', 'Computer Science']
```

`raw` is untouched, so you can rerun the steps at any time. Because each step is a named function, you can also test it on its own with `assert`, as in Week 3 (Part A, "Edge cases and testing with assert").

## Chaining steps with pipe

Nested calls read inside out: the first step is written last. `pipe` passes a DataFrame into a function and returns the result, so the steps can be written in the order they run:

```python
students = raw.pipe(remove_duplicates).pipe(clean_major).pipe(fix_types)
```

Extra arguments go after the function. Here the fill value for missing credits is a parameter, so a different term can use a different value without editing the function:

```python
def fill_credits(df, value):
    df = df.copy()
    df["credits"] = df["credits"].fillna(value).astype(int)
    return df


students = (raw
            .pipe(remove_duplicates)
            .pipe(clean_major)
            .pipe(fix_types)
            .pipe(fill_credits, value=12))
print(students)
```

Output:

```
  name  major  gpa  credits   enrolled
0  Ana     CS  3.7       15 2025-08-25
1  Ben   MATH  3.2       12 2024-08-26
2   Cy     CS  3.9       12 2023-08-28
4   Di  STATS  NaN       15 2026-08-24
5  Eli   MATH  2.8        9        NaT
6  Fay     CS  NaN       14 2024-08-26
```

The outer parentheses let the chain span several lines, one step per line. That layout makes it easy to add, remove or reorder a step, and to comment one out while debugging.

## Method chaining

Most pandas methods already return a new table, so they chain the same way. The chain below continues from `students`: it drops rows without a GPA, adds grade points, and computes a credit-weighted GPA per major:

```python
summary = (students
           .dropna(subset=["gpa"])
           .assign(points=lambda d: d["gpa"] * d["credits"])
           .groupby("major", as_index=False)
           .agg(students=("name", "count"), points=("points", "sum"), credits=("credits", "sum"))
           .assign(weighted_gpa=lambda d: (d["points"] / d["credits"]).round(2)))
print(summary)
```

Output:

```
  major  students  points  credits  weighted_gpa
0    CS         2   102.3       27          3.79
1  MATH         2    63.6       21          3.03
```

Inside a chain there is no variable name for the table at that point, so `assign` takes a `lambda` (Week 5, Part B, "Your own functions with apply"). `d` is the table as it arrives at that step. The second `assign` uses `points` and `credits` from the `agg` result, which do not exist in `students` at all.

A chain is easy to read once it works. While building one, run it a line at a time and look at the result before adding the next step.

## Checks inside the pipeline

A pipeline runs without anyone looking at the intermediate tables, so it needs its own checks. A check function takes the table, asserts the rules the rest of the work depends on, and returns the table unchanged so it can sit inside a chain:

```python
def check_students(df):
    assert df["name"].is_unique, "duplicate students"
    assert df["major"].isin(["CS", "MATH", "STATS"]).all(), "unexpected major"
    assert df["gpa"].dropna().between(0, 4).all(), "gpa out of range"
    return df


raw.pipe(check_students)
```

Output (last line):

```
AssertionError: duplicate students
```

The text after the comma in `assert` becomes the error message, so write it for the person who will read it when the pipeline stops. An error at this point is good news: a duplicate caught here cannot double someone's credits in a report later.

## Logging what each step did

A step that drops rows should say so. A small logging step prints the size of the table and passes it on unchanged:

```python
def log_step(df, label):
    print(f"{label:<12} {df.shape[0]} rows, {df.isna().sum().sum()} missing values")
    return df


students = (raw
            .pipe(log_step, "raw")
            .pipe(remove_duplicates)
            .pipe(log_step, "deduped")
            .pipe(fix_types)
            .pipe(log_step, "typed")
            .pipe(clean_major)
            .pipe(fill_credits, value=12)
            .pipe(check_students)
            .pipe(log_step, "final"))
```

Output:

```
raw          7 rows, 2 missing values
deduped      6 rows, 2 missing values
typed        6 rows, 4 missing values
final        6 rows, 3 missing values
```

The log tells a story you can check: one duplicate removed, two new gaps from values that could not be converted ("n/a" and the odd date), and one gap filled. If a step ever removes 600 rows instead of one, the log shows it at once.

## Extract and load, and where the code lives

The transform steps are in the middle. Reading and writing go at the two ends, as functions that take paths as parameters:

```python
def extract(path):
    return pd.read_csv(path)


def run(raw_path, out_path):
    clean = extract(raw_path).pipe(remove_duplicates).pipe(clean_major).pipe(fix_types)
    clean.to_csv(out_path, index=False)
    return clean
```

`run("data/fall.csv", "data/fall_clean.csv")` and `run("data/spring.csv", "data/spring_clean.csv")` now process two terms with the same code. A few habits make a pipeline trustworthy:

- Write to a new file, never over the raw one. Running the pipeline twice should give the same output both times.
- Keep the pipeline in a `.py` module, as in Week 3 (Part C, "Writing your own module"), so every notebook uses the same version. Remember to restart the kernel after editing the module.
- Keep decisions as named constants at the top of the module (a fill value, a list of allowed majors), not buried inside a function.

## Exercise: a reusable CampusBite pipeline

March is over, and the owners exported it from the admin dashboard the same way as February. Taco Tribe joined the app on March 1, and so did a new courier. Rerunning the Week 5 and Week 6 cells by hand for every new month is slow and easy to get wrong, so we will turn them into one pipeline.

Download `orders_mar.csv` from this week's course materials and put it in `campusbite/data/`. It has the same columns as `orders_feb.csv`. Create `week07_campusbite.ipynb` in the `campusbite` folder.

Step 1. In the `campusbite` folder, next to `campusbite_utils.py`, create a module named `pipeline.py`. Each transform function is code you already wrote, moved into a function:

- `clean` is Steps 2 to 4 of the Week 5 Part C exercise, "Cleaning a month of CampusBite orders" (in `week05_campusbite.ipynb`).
- `add_columns` is Step 1 of the Week 6 Part A exercise, "CampusBite revenue by restaurant and hour", plus the `day` column from Step 1 of the Week 6 Part C exercise, "Weekly patterns at CampusBite".
- `join_lookups` is Steps 2 and 3 of the Week 6 Part B exercise, "Joining CampusBite lookup tables". It reads `restaurants.csv`, `customers.csv` and `couriers.csv`, which you put in `data/` for that exercise.

```python
"""CampusBite monthly pipeline: a raw dashboard export in, one clean joined table out."""
import numpy as np
import pandas as pd
from campusbite_utils import order_total, DELIVERY_PROMISE_MIN


def extract(path):
    """Read a raw monthly export. Never changes the file."""
    return pd.read_csv(path)


def clean(raw):
    """Week 5, Part C exercise, Steps 2 to 4."""
    orders = raw.drop_duplicates().copy()
    orders["restaurant"] = orders["restaurant"].str.strip().str.title()
    orders["tip_percent"] = orders["tip_percent"].fillna(0).astype(int)
    placed = pd.to_datetime(orders["placed_at"], format="%Y-%m-%d %H:%M:%S", errors="coerce")
    old_app = pd.to_datetime(orders["placed_at"], format="%m/%d/%Y %I:%M %p", errors="coerce")
    orders["placed_at"] = placed.fillna(old_app)
    orders["delivered_at"] = pd.to_datetime(orders["delivered_at"], format="%Y-%m-%d %H:%M:%S")
    orders["minutes"] = (orders["delivered_at"] - orders["placed_at"]).dt.total_seconds() / 60
    bad = orders["minutes"] < 0
    orders.loc[bad, ["delivered_at", "minutes"]] = None
    return orders


def add_columns(orders):
    """Week 6, Part A exercise, Step 1, and Part C exercise, Step 1."""
    orders = orders.copy()
    orders["total"] = orders.apply(lambda r: order_total(r["subtotal"], r["delivery_fee"], r["tip_percent"]), axis=1)
    orders["late"] = np.where(orders["minutes"].isna(), np.nan, orders["minutes"] > DELIVERY_PROMISE_MIN)
    orders["hour"] = orders["placed_at"].dt.hour
    orders["day"] = orders["placed_at"].dt.day_name()
    return orders


def join_lookups(orders, data_dir="data"):
    """Week 6, Part B exercise, Steps 2 and 3."""
    restaurants = pd.read_csv(f"{data_dir}/restaurants.csv")
    customers = pd.read_csv(f"{data_dir}/customers.csv")
    couriers = pd.read_csv(f"{data_dir}/couriers.csv")
    full = orders.merge(restaurants, left_on="restaurant", right_on="name",
                        how="left", validate="many_to_one").drop(columns="name")
    full["commission"] = (full["subtotal"] * full["commission_pct"] / 100).round(2)
    full = full.merge(customers[["customer_id", "housing"]], on="customer_id",
                      how="left", validate="many_to_one")
    full = full.merge(couriers[["courier_id", "vehicle"]], on="courier_id",
                      how="left", validate="many_to_one")
    return full


def check(full):
    """Stop the pipeline if the result breaks a rule we rely on."""
    assert full["order_id"].is_unique, "duplicate order ids"
    assert full["placed_at"].notna().all(), "placed_at not parsed"
    unknown = full.loc[full["cuisine"].isna(), "restaurant"].unique()
    assert len(unknown) == 0, f"restaurants not in lookup table: {list(unknown)}"
    assert (full["minutes"].dropna() >= 0).all(), "negative delivery minutes"
    return full


def run(raw_path, out_path, data_dir="data"):
    """Extract, transform and load one month. Returns the clean table."""
    full = (extract(raw_path)
            .pipe(clean)
            .pipe(add_columns)
            .pipe(join_lookups, data_dir=data_dir)
            .pipe(check))
    full.to_csv(out_path, index=False)
    print(f"{raw_path}: {len(full)} orders -> {out_path}")
    return full
```

Step 2. Test the pipeline on February, where we already know the answers. In the notebook:

```python
import pandas as pd
import pipeline

feb = pipeline.run("data/orders_feb.csv", "data/orders_feb_full.csv")
delivered = feb[feb["status"] == "delivered"]
print(feb.shape)
print(f"Revenue: ${delivered['total'].sum():,.2f}, commission: ${delivered['commission'].sum():,.2f}, "
      f"late: {delivered['late'].mean():.0%}")
```

Output:

```
data/orders_feb.csv: 1308 orders -> data/orders_feb_full.csv
(1308, 23)
Revenue: $45,360.53, commission: $4,939.75, late: 33%
```

These match the revenue and late share from Step 1 of the Week 6 Part A exercise and the commission from Step 2 of the Week 6 Part B exercise. The pipeline replaced `orders_feb_full.csv` (saved in Step 4 of the Week 6 Part B exercise) with the same table plus the `day` column.

Step 3. Run it on March:

```python
mar = pipeline.run("data/orders_mar.csv", "data/orders_mar_full.csv")
```

Output (last line):

```
AssertionError: restaurants not in lookup table: ['Slice Soceity']
```

The check stopped the pipeline. Someone typed a misspelled restaurant name in the dashboard, and `strip` and `title` cannot fix a spelling. Without the check, those orders would have been joined with no cuisine or commission and silently left out of every cuisine total. Add a constant at the top of `pipeline.py` and use it in `clean`:

```python
NAME_FIXES = {"Slice Soceity": "Slice Society"}
```

```python
    orders["restaurant"] = orders["restaurant"].str.strip().str.title().replace(NAME_FIXES)
```

Save the file, restart the kernel, and run the first cell of Step 2 and the cell of Step 3 again. Then, in a new cell, look at the restaurants. Output of the three cells:

```python
print(mar.shape)
print(mar["restaurant"].value_counts())
```

Output:

```
data/orders_feb.csv: 1308 orders -> data/orders_feb_full.csv
data/orders_mar.csv: 1480 orders -> data/orders_mar_full.csv
(1480, 23)
restaurant
Slice Society    364
Noodle Nook      293
Pita Palace      286
Curry Corner     190
Taco Tribe       177
Green Bowl       170
Name: count, dtype: int64
```

Step 4. Stack the two months with a label column, as in Week 6 (Part B, "Stacking rows with concat"), compare them, and save the combined table for Parts B and C:

```python
both = pd.concat([feb.assign(month="Feb"), mar.assign(month="Mar")], ignore_index=True)
delivered = both[both["status"] == "delivered"]

months = delivered.groupby("month").agg(
    orders=("order_id", "count"),
    revenue=("total", "sum"),
    avg_minutes=("minutes", "mean"),
    late_share=("late", "mean"),
).round(2)
print(months)
rush = delivered[delivered["hour"].isin([18, 19])]
print(rush.groupby("month")["late"].mean().round(2))
both.to_csv("data/orders_feb_mar.csv", index=False)
```

Output:

```
       orders   revenue  avg_minutes  late_share
month                                           
Feb      1219  45360.53        35.90        0.33
Mar      1397  50408.69        34.04        0.24
month
Feb    0.48
Mar    0.32
Name: late, dtype: float64
```

Things to notice:

- Testing on February first was the point of Step 2. A pipeline that reproduces numbers you already trust is one you can run on a month you have never seen.
- The March file had the same kinds of problems as February (duplicates, odd spellings, missing tips, old app dates, clock glitches) and one new one. The old problems were handled without a single new line of code, and the new one was caught instead of slipping through.
- The fix went into a named constant, `NAME_FIXES`. When the next misspelling appears, the change is one entry in a dictionary.
- March is better: more orders, two minutes faster on average, and the late share fell from 33% to 24%. The rush hours improved the most, from 48% late to 32%. The owners added a ninth courier on March 1, which is the first thing to look at.
- Taco Tribe, which had no orders in February (Week 6, Part B exercise, Step 4), took 177 orders in its first month without needing any change to the code.

### Challenge

Add a function `report(full, path)` to `pipeline.py` that writes a short text summary of one month to a file: the number of orders, delivered revenue, the late share, and the restaurant with the highest revenue. Use `open` and `write` as in Step 3 of the Week 3 Part C exercise, "Loading CampusBite orders from a file". Call it at the end of `run` with a path like `data/report_mar.txt`, built from `out_path` with `str.replace`. Run both months again and compare the two reports.

---

# Part B: Charts with matplotlib

## Why charts

A table of numbers answers a question you already asked. A chart can show you something you did not think to ask: a gap, a spike, a skewed shape, a cluster of odd points. Charts are also how results reach people who will never read a DataFrame.

matplotlib is Python's main plotting library, and most other plotting tools, including seaborn in Part C, are built on it. The usual import is:

```python
import matplotlib.pyplot as plt
```

In a notebook, a chart appears below the cell that draws it.

## Figure and Axes

Every matplotlib chart has two layers. The Figure is the whole image. An Axes is one chart inside it, with its own x axis, y axis and title. `plt.subplots()` creates both:

```python
fig, ax = plt.subplots(figsize=(6, 4))
```

`figsize` is width and height in inches. Everything you draw goes through `ax`: `ax.plot`, `ax.bar`, `ax.set_title`. Working through `ax` rather than calling `plt.plot` directly matters as soon as a figure holds more than one chart.

## Line plots

A line plot shows how a value changes over an ordered axis, usually time:

```python
years = [2021, 2022, 2023, 2024, 2025, 2026]
majors = [38, 45, 61, 70, 84, 97]

fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(years, majors, marker="o")
ax.set_xticks(years)
ax.set_title("Data Science majors by year")
ax.set_xlabel("Year")
ax.set_ylabel("Students")
```

![Line plot of Data Science majors by year](figures/line_plot.png)

`marker="o"` draws a dot at each data point, so the reader can see where the real values are. `set_xticks` puts a tick at each year, instead of letting matplotlib pick values like 2021.5. Every chart needs a title and labeled axes. A chart without them is a puzzle.

## Bar charts

A bar chart compares one number across categories. The `students` table from Week 6 (Part A, "A table to work with") and a groupby give the numbers:

```python
students = pd.DataFrame({
    "name": ["Ana", "Ben", "Cy", "Di", "Eli", "Fay", "Gus", "Hal"],
    "major": ["CS", "Math", "CS", "Stats", "Math", "CS", "Stats", "Data Science"],
    "year": [2, 3, 4, 1, 2, 3, 4, 1],
    "gpa": [3.7, 3.2, 3.9, 3.5, 2.8, 2.6, 3.4, None],
    "credits": [15, 12, 16, 15, 9, 14, 12, 15],
})
avg = students.groupby("major")["gpa"].mean().dropna().sort_values()

fig, ax = plt.subplots(figsize=(6, 4))
ax.bar(avg.index, avg.values, color="steelblue")
ax.set_title("Average GPA by major")
ax.set_ylabel("GPA")
ax.set_ylim(0, 4)
```

![Bar chart of average GPA by major](figures/bar_chart.png)

Two habits matter here. Sort the bars so the ranking is visible without reading the numbers. Start the y axis at zero, because the length of a bar is what the eye compares. A bar axis starting at 2.5 would make Stats look twice as good as Math. Use `ax.barh` for horizontal bars when the category names are long.

## Histograms

A histogram shows the shape of one numeric column: where values cluster, how spread out they are, whether there is a long tail. NumPy's random generator from Week 4 (Part B, "Random numbers and missing values") gives us 300 made-up students. `rng.uniform(0, 10, 300)` draws 300 numbers spread evenly between 0 and 10:

```python
rng = np.random.default_rng(285)
hours = rng.uniform(0, 10, 300).round(1)
scores = (55 + 3 * hours + rng.normal(0, 7, 300)).clip(0, 100).round()

fig, ax = plt.subplots(figsize=(6, 4))
ax.hist(scores, bins=20, edgecolor="white")
ax.axvline(scores.mean(), color="red", linestyle="--", label=f"mean {scores.mean():.1f}")
ax.set_title("Exam scores")
ax.set_xlabel("Score")
ax.set_ylabel("Students")
ax.legend()
```

![Histogram of exam scores with the mean marked](figures/histogram.png)

`bins` is the number of bars. Too few hide the shape, and too many turn it into noise, so try two or three values. `bins` can also be a list of edges, such as `range(40, 101, 5)`, when you want bars of a fixed width.

## Scatter plots

A scatter plot shows the relationship between two numeric columns, one point per row:

```python
fig, ax = plt.subplots(figsize=(6, 4))
ax.scatter(hours, scores, alpha=0.5)
ax.set_title("Study hours and exam score")
ax.set_xlabel("Hours studied")
ax.set_ylabel("Score")
```

![Scatter plot of study hours against exam score](figures/scatter_plot.png)

`alpha` makes points partly transparent, so places where many points overlap look darker. Put the variable you think explains the other on the x axis.

## Lines, labels and annotations

A few calls do most of the work of making a chart readable:

| Call | Effect |
|---|---|
| `ax.axhline(y)`, `ax.axvline(x)` | A reference line across the whole chart, such as a target or an average |
| `label=` on any drawing call, then `ax.legend()` | A legend naming each series |
| `ax.set_xlim(a, b)`, `ax.set_ylim(a, b)` | Fix the range of an axis |
| `ax.text(x, y, "words")` | Write text at a point in data coordinates |
| `color=`, `linestyle="--"`, `marker="o"`, `alpha=` | Color, dashed lines, point markers, transparency |
| `fig.autofmt_xdate()` | Tilt date labels so they do not overlap |

The histogram above used three of them: a dashed red `axvline` for the mean, a `label` for it, and `legend` to show the label.

## Several charts in one figure

`plt.subplots(rows, cols)` returns an array of Axes, one per chart:

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
axes[0].hist(scores, bins=20, edgecolor="white")
axes[0].set_title("Exam scores")
axes[1].scatter(hours, scores, alpha=0.5)
axes[1].set_title("Hours and score")
axes[1].set_xlabel("Hours studied")
fig.tight_layout()
```

![Histogram and scatter plot side by side](figures/subplots.png)

`tight_layout` adjusts the spacing so titles and labels do not overlap. With a grid such as `plt.subplots(2, 2)`, the array has two dimensions and each chart is `axes[row, col]`.

## Plotting straight from pandas

Series and DataFrames have a `plot` method that calls matplotlib for you, using the index as the x axis. A wide table, like the ones from Week 6 (Part C, "Long and wide"), gives one line per column with a legend for free:

```python
enroll = pd.DataFrame({"CS": [120, 131, 140, 152], "Math": [64, 60, 58, 61], "Stats": [30, 37, 45, 52]},
                      index=[2023, 2024, 2025, 2026])
ax = enroll.plot(marker="o", xticks=enroll.index, figsize=(6, 4), title="Majors by year")
ax.set_xlabel("Year")
ax.set_ylabel("Students")
```


`kind="bar"`, `kind="barh"`, `kind="hist"` and `kind="scatter"` give the other chart types. `plot` returns the Axes, so all the `ax.set_...` calls still work, and `ax=` draws into an Axes you created with `plt.subplots`.

## Saving a chart

```python
fig.savefig("figures/scores.png", dpi=150, bbox_inches="tight")
```

`dpi` is the resolution (150 is sharp on screen and in slides). `bbox_inches="tight"` trims the empty border. The folder must already exist. If you only have the Axes, as with pandas `plot`, use `ax.figure.savefig(...)`.

## Choosing a chart

| Question | Chart |
|---|---|
| How does a value change over time? | Line |
| How do categories compare? | Bar (horizontal if names are long) |
| What is the shape of one numeric column? | Histogram |
| How are two numeric columns related? | Scatter |
| How do several groups compare over the same categories? | Grouped bars, or one line per group |

## Exercise: charting CampusBite orders

The owners want to see February and March side by side before they plan April: when orders arrive, how long deliveries take, whether things improved after March 1, and how each restaurant did.

Continue in `week07_campusbite.ipynb`. This exercise reads `data/orders_feb_mar.csv`, which you saved in Step 4 of the Part A exercise, "A reusable CampusBite pipeline". Create a `figures` folder inside `campusbite` for the saved charts.

Step 1. Orders per night by hour. February has 28 nights and March 31, so divide each month's counts by its number of nights before comparing. Dividing a table by a Series matches the Series index to the column names:

```python
import matplotlib.pyplot as plt
from campusbite_utils import DELIVERY_PROMISE_MIN

both = pd.read_csv("data/orders_feb_mar.csv", parse_dates=["placed_at", "delivered_at"])
delivered = both[both["status"] == "delivered"]

counts = delivered.groupby(["hour", "month"]).size().unstack()
per_night = (counts / pd.Series({"Feb": 28, "Mar": 31})).round(1)
print(per_night)

ax = per_night.plot(kind="bar", rot=0, figsize=(7, 4))
ax.set_title("Delivered orders per night by hour")
ax.set_xlabel("Hour the order was placed")
ax.set_ylabel("Orders per night")
ax.figure.savefig("figures/orders_per_hour.png", dpi=150, bbox_inches="tight")
```

Output:

```
month  Feb  Mar
hour           
17     8.2  7.9
18     7.1  7.8
19     8.6  8.6
20     8.0  8.9
21     7.8  7.5
22     3.9  4.3
```

![Grouped bar chart of orders per night by hour](figures/campusbite_orders_per_hour.png)

Step 2. The distribution of delivery times, one histogram per month on the same Axes, with the 40 minute promise marked:

```python
fig, ax = plt.subplots(figsize=(7, 4))
for month in ["Feb", "Mar"]:
    minutes = delivered.loc[delivered["month"] == month, "minutes"].dropna()
    ax.hist(minutes, bins=range(10, 75, 2), alpha=0.5, label=month)
ax.axvline(DELIVERY_PROMISE_MIN, color="black", linestyle="--", label="40 min promise")
ax.set_title("Delivery time distribution")
ax.set_xlabel("Minutes from order to delivery")
ax.set_ylabel("Orders")
ax.legend()
fig.savefig("figures/delivery_minutes.png", dpi=150, bbox_inches="tight")
```

![Overlapping histograms of delivery minutes for February and March](figures/campusbite_delivery_minutes.png)

Step 3. The late share for each day of the two months, with the overall average and the date the new courier started:

```python
daily = delivered.groupby(delivered["placed_at"].dt.date)["late"].mean()

fig, ax = plt.subplots(figsize=(9, 4))
ax.plot(daily.index, daily.values, marker=".")
ax.axhline(daily.mean(), color="gray", linestyle=":", label="two month average")
ax.axvline(pd.Timestamp("2027-03-01"), color="red", linestyle="--", label="new courier starts")
ax.set_title("Share of deliveries that were late, by day")
ax.set_ylabel("Late share")
ax.set_ylim(0, 0.7)
ax.legend()
fig.autofmt_xdate()
fig.savefig("figures/late_by_day.png", dpi=150, bbox_inches="tight")
```

![Daily late share across February and March](figures/campusbite_late_by_day.png)

Step 4. One figure for the owners with two charts: March revenue by restaurant, and each restaurant's late share in both months:

```python
late_by_rest = delivered.pivot_table(index="restaurant", columns="month", values="late", aggfunc="mean")
revenue = delivered[delivered["month"] == "Mar"].groupby("restaurant")["total"].sum().sort_values()

fig, axes = plt.subplots(1, 2, figsize=(12, 4.5))
axes[0].barh(revenue.index, revenue.values, color="seagreen")
axes[0].set_title("March revenue by restaurant")
axes[0].set_xlabel("Revenue ($)")
late_by_rest.loc[revenue.index].plot(kind="barh", ax=axes[1])
axes[1].set_title("Late share by restaurant")
axes[1].set_xlabel("Share of deliveries over 40 minutes")
axes[1].set_ylabel("")
fig.tight_layout()
fig.savefig("figures/restaurants_feb_mar.png", dpi=150, bbox_inches="tight")
```

![Revenue and late share by restaurant](figures/campusbite_restaurants_feb_mar.png)

Things to notice:

- Orders per night barely changed from February to March, at any hour. March averaged about 45 deliveries a night against 43.5, so most of its 178 extra deliveries come from its three extra nights. Taco Tribe did not create a new rush.
- The March histogram sits to the left of February's, with much less of it past the dashed line. A mean drop of two minutes sounds small, but the share of deliveries over 50 minutes fell by more than half, from 8% to 3%. An average cannot show a change in the tail. A histogram can.
- The daily line drops after March 1 but stays noisy. Single days swing between 0.10 and 0.45 because each day has only about 45 deliveries. The step shows up as a change in the level of the whole line, not in any one day.
- `late_by_rest.loc[revenue.index]` puts the right chart's rows in the same order as the left chart, so each restaurant sits at the same height in both. Every restaurant improved, and Curry Corner is still late on half its deliveries.
- Taco Tribe has no February bar, because the pivot table cell is `NaN`. A missing bar is honest. Filling it with 0 would claim Taco Tribe was never late in February.

### Challenge

Build a scatter plot with one point per restaurant and month: average minutes on the x axis and late share on the y axis, with February and March in different colors (call `ax.scatter` once per month with a `label`). Use `ax.text` to write each restaurant's name next to its point. Which restaurant moved the most between the two months?

---

# Part C: Statistical Charts with seaborn

## What seaborn adds

seaborn is built on matplotlib. It draws onto the same Figure and Axes, but it starts from a DataFrame and column names instead of lists of values, and it does the grouping and summarizing for you. A grouped bar chart that took a `groupby`, an `unstack` and a `plot` in Part B is one call in seaborn.

```python
import seaborn as sns

sns.set_theme(style="whitegrid")
tips = sns.load_dataset("tips")
print(tips.head())
print(tips.shape)
```

Output:

```
   total_bill   tip     sex smoker  day    time  size
0       16.99  1.01  Female     No  Sun  Dinner     2
1       10.34  1.66    Male     No  Sun  Dinner     3
2       21.01  3.50    Male     No  Sun  Dinner     3
3       23.68  3.31    Male     No  Sun  Dinner     2
4       24.59  3.61  Female     No  Sun  Dinner     4
(244, 7)
```

`set_theme` changes the look of every chart that follows, including plain matplotlib ones. `load_dataset` downloads small example tables. `tips` holds 244 restaurant bills, with the tip, the day, lunch or dinner, and the size of the party.

Every seaborn function follows the same pattern: `data=` is the DataFrame, and `x=`, `y=` and `hue=` are column names. The table must be long, one row per observation, as in Week 6 (Part C, "Long and wide").

## Distributions: histplot

```python
sns.histplot(data=tips, x="total_bill", hue="time", bins=20, kde=True)
```

![seaborn histogram of total bill by meal](figures/sns_histplot.png)

`hue` splits the data by a column and draws each group in its own color, with a legend. `kde=True` adds a smooth curve that estimates the shape. Dinner bills are more common and spread further to the right.

## Comparing groups: boxplot

A box plot summarizes a numeric column for each group in five numbers:

```python
sns.boxplot(data=tips, x="day", y="total_bill")
```

![Box plot of total bill by day](figures/sns_boxplot.png)

The line in the box is the median, and the box covers the middle half of the values, from the 25th to the 75th percentile. The whiskers reach to the furthest values within 1.5 box lengths, and points beyond them are drawn one by one as possible outliers. These are the same numbers as `describe()` from Week 4 (Part C, "Inspecting a DataFrame"), per group:

```python
tips.groupby("day")["total_bill"].describe().round(2)
```

Output:

```
      count   mean   std   min    25%    50%    75%    max
day                                                       
Thur   62.0  17.68  7.89  7.51  12.44  16.20  20.16  43.11
Fri    19.0  17.15  8.30  5.75  12.10  15.38  21.75  40.17
Sat    87.0  20.44  9.48  3.07  13.90  18.24  24.74  50.81
Sun    76.0  21.41  8.83  7.25  14.99  19.63  25.60  48.17
```

## Averages with uncertainty: barplot

`sns.barplot` groups, averages and draws in one call:

```python
sns.barplot(data=tips, x="day", y="tip")
```

![Bar plot of mean tip by day with error bars](figures/sns_barplot.png)

```python
tips.groupby("day")["tip"].agg(["count", "mean"]).round(2)
```

Output:

```
      count  mean
day              
Thur     62  2.77
Fri      19  2.73
Sat      87  2.99
Sun      76  3.26
```

The bar heights are the group means. The black line on each bar is a 95% confidence interval: a range that shows how much the mean could move if we had a different sample of bills. Friday's line is the longest because it rests on only 19 bills. When two groups' lines overlap a lot, be careful about claiming one is really higher. `errorbar=None` removes the lines, and `estimator="median"` plots medians instead of means.

`sns.countplot(data=tips, x="day", hue="time")` is the counting version, with one bar per group and no `y`.

## Relationships: scatterplot and regplot

```python
sns.scatterplot(data=tips, x="total_bill", y="tip", hue="time", alpha=0.7)
```

![Scatter plot of tip against total bill colored by meal](figures/sns_scatterplot.png)

`hue` colors each point by a column, so a third variable appears on a two-dimensional chart. `size=` and `style=` can add a fourth, but a chart with too many encodings is hard to read. `sns.regplot(data=tips, x="total_bill", y="tip")` draws the points with a straight trend line and its confidence band.

## Grids: heatmap

A heatmap colors each cell of a wide table. A pivot table from Week 6 (Part C, "pivot_table: pivot with a summary") is exactly that kind of table:

```python
table = tips.pivot_table(index="day", columns="size", values="tip", aggfunc="mean")
ax = sns.heatmap(table, annot=True, fmt=".1f", cmap="Blues")
ax.set_title("Average tip by day and party size")
```

![Heatmap of average tip by day and party size](figures/sns_heatmap.png)

`annot=True` writes each value in its cell and `fmt` formats it. `cmap` is the color scale: a single-color scale such as `"Blues"` or `"Reds"` for values that go from low to high. Empty cells, such as Sunday with a party of one, stay blank. `vmin` and `vmax` fix the ends of the color scale, which matters when two heatmaps need to be compared.

## seaborn and matplotlib together

seaborn functions like `histplot`, `boxplot`, `barplot` and `heatmap` draw on one Axes and return it, so everything from Part B still works on the result. `ax=` puts them on an Axes you created, which is how to mix them in one figure:

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
sns.histplot(data=tips, x="tip", ax=axes[0])
sns.boxplot(data=tips, x="smoker", y="tip", ax=axes[1])
axes[0].set_title("All tips")
axes[1].set_title("Tips by smoker")
fig.tight_layout()
```

![seaborn charts placed on matplotlib subplots](figures/sns_on_axes.png)

A few seaborn functions, such as `catplot`, build a whole figure of small charts at once instead. `col=` makes one chart per value of a column, with shared axes:

```python
g = sns.catplot(data=tips, x="day", y="total_bill", kind="box", col="time")
g.savefig("figures/bills_by_time.png", dpi=150)
```

![catplot with one box plot per meal](figures/sns_catplot.png)

Charts like this, the same chart repeated for each group, are called small multiples. They often compare groups better than one crowded chart. `catplot` returns a grid object, not an Axes, so it has its own `savefig`.

Order matters on a categorical axis. `order=` takes a list of categories, which lets you sort the groups by a value instead of alphabetically.

## Exercise: ratings and delivery times by cuisine

The owners believe that Indian food gets lower ratings than the other cuisines and have asked whether Curry Corner should change its menu. Before anyone changes a menu, we will check what the ratings actually depend on. The rating screen changed on March 1: the app now asks right after delivery, instead of the next time the customer opens the app. February ratings came days later and say little about the delivery itself, so the owners asked us to use March only.

Continue in `week07_campusbite.ipynb`, using `both` from Step 1 of the Part B exercise, "Charting CampusBite orders". `cuisine` came from `restaurants.csv` through `join_lookups` in the Part A exercise, "A reusable CampusBite pipeline".

Step 1. Delivery minutes by cuisine, sorted by median, with the promise marked:

```python
import numpy as np
import seaborn as sns

sns.set_theme(style="whitegrid")
march = both[(both["month"] == "Mar") & (both["status"] == "delivered")].copy()
order = march.groupby("cuisine")["minutes"].median().sort_values().index
print(list(order))

fig, ax = plt.subplots(figsize=(8, 4))
sns.boxplot(data=march, x="cuisine", y="minutes", order=order, ax=ax)
ax.axhline(DELIVERY_PROMISE_MIN, color="red", linestyle="--")
ax.set_title("March delivery times by cuisine")
ax.set_xlabel("")
ax.set_ylabel("Minutes")
fig.savefig("figures/minutes_by_cuisine.png", dpi=150, bbox_inches="tight")
```

Output:

```
['Mexican', 'Pizza', 'Salads', 'Mediterranean', 'Asian', 'Indian']
```

![Box plots of March delivery minutes by cuisine](figures/campusbite_minutes_by_cuisine.png)

Step 2. Average rating by cuisine. Most customers do not rate, so keep only rated orders and look at how many there are:

```python
rated = march.dropna(subset=["rating"]).copy()
print(rated.groupby("cuisine")["rating"].agg(["count", "mean"]).round(2).sort_values("mean"))

fig, ax = plt.subplots(figsize=(8, 4))
sns.barplot(data=rated, x="cuisine", y="rating", order=order, ax=ax)
ax.set_title("Average March rating by cuisine")
ax.set_xlabel("")
fig.savefig("figures/rating_by_cuisine.png", dpi=150, bbox_inches="tight")
```

Output:

```
               count  mean
cuisine                   
Asian             62  3.40
Indian            51  3.65
Salads            52  3.71
Mexican           52  3.73
Mediterranean     75  3.89
Pizza             89  3.90
```

![Bar plot of average March rating by cuisine](figures/campusbite_rating_by_cuisine.png)

Step 3. Split each cuisine's ratings by whether the delivery was late. `late` is 1.0 or 0.0, so make a readable label for the legend first:

```python
rated["delivery"] = np.where(rated["late"] == 1, "late", "on time")
print(rated.pivot_table(index="cuisine", columns="delivery", values="rating",
                        aggfunc=["count", "mean"]).round(2))

fig, ax = plt.subplots(figsize=(8, 4))
sns.barplot(data=rated, x="cuisine", y="rating", hue="delivery", order=order,
            hue_order=["on time", "late"], ax=ax)
sns.move_legend(ax, "upper left", bbox_to_anchor=(1, 1))
ax.set_title("March rating by cuisine and delivery")
ax.set_xlabel("")
fig.savefig("figures/rating_by_cuisine_late.png", dpi=150, bbox_inches="tight")
```

Output:

```
              count          mean        
delivery       late on time  late on time
cuisine                                  
Asian            26      36  2.81    3.83
Indian           27      24  3.15    4.21
Mediterranean    13      62  3.15    4.05
Mexican           7      45  3.00    3.84
Pizza            10      79  3.40    3.96
Salads            4      48  1.75    3.88
```

![Ratings by cuisine split by late and on time delivery](figures/campusbite_rating_by_cuisine_late.png)

Step 4. Where lateness happens. Build the day by hour late grid from Step 3 of the Week 6 Part C exercise, "Weekly patterns at CampusBite", for each month, and draw the two as heatmaps on one color scale:

```python
days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
fig, axes = plt.subplots(1, 2, figsize=(13, 5))
for ax, month in zip(axes, ["Feb", "Mar"]):
    grid = (delivered[delivered["month"] == month]
            .pivot_table(index="day", columns="hour", values="late", aggfunc="mean")
            .reindex(days))
    sns.heatmap(grid, annot=True, fmt=".2f", cmap="Reds", vmin=0, vmax=0.7, ax=ax)
    ax.set_title(f"{month}: share of deliveries that were late")
    ax.set_ylabel("")
fig.tight_layout()
fig.savefig("figures/late_heatmaps.png", dpi=150, bbox_inches="tight")
```

![February and March late share heatmaps by day and hour](figures/campusbite_late_heatmaps.png)

Things to notice:

- Indian food has the slowest deliveries (Step 1) and the second lowest average rating (Step 2). Taken alone, Step 2 seems to support the owners.
- Step 3 changes the answer. On time Indian orders get the highest average rating of any cuisine, 4.21. Late orders are rated lower in every cuisine, usually by about a point. Indian looks worse overall because more than half of its rated orders were late. The menu is not the problem. The wait is.
- Asian food is the exception worth a closer look: its on time ratings are the lowest on time ratings in the table, so lateness does not explain all of its gap.
- The error bars in Step 3 are long where the counts are small. Four late Salads orders cannot support a claim about anything, and the chart says so without a footnote.
- `vmin=0, vmax=0.7` gave both heatmaps the same color scale, so the same red means the same share on both sides. With separate scales, March's worst cell would look as alarming as February's. The dark 6 PM column of February is gone in March.
- `delivered` came from Step 1 of the Part B exercise and covers both months, while `march` was built in Step 1 here. Check which table a step uses before reading its chart.

### Challenge

Use `sns.lineplot(data=delivered, x="hour", y="late", hue="month", marker="o")` to draw the late share by hour for both months. `lineplot` averages `late` for each hour and draws a shaded confidence band around each line. At which hours do the two bands stop overlapping, and what does that say about where the March improvement came from? Write two sentences for the owners in a Markdown cell.

---

## Reference
- [Matplotlib Tutorial](https://www.w3schools.com/python/matplotlib_intro.asp)
- [Matplotlib quick start guide](https://matplotlib.org/stable/users/explain/quick_start.html)
- [Matplotlib plot types](https://matplotlib.org/stable/plot_types/index.html)
- [How to create plots in pandas](https://pandas.pydata.org/docs/getting_started/intro_tutorials/04_plotting.html)
- [pandas.DataFrame.pipe](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.pipe.html)
- [seaborn tutorial: an introduction](https://seaborn.pydata.org/tutorial/introduction.html)
- [seaborn: visualizing distributions](https://seaborn.pydata.org/tutorial/distributions.html)
- [seaborn: visualizing categorical data](https://seaborn.pydata.org/tutorial/categorical.html)
- [seaborn: statistical estimation and error bars](https://seaborn.pydata.org/tutorial/error_bars.html)
- [seaborn API reference](https://seaborn.pydata.org/api.html)
