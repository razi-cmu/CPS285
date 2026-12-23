# CPS 285 Programming for Data Science
## Week 8: Exploratory Data Analysis and Midterm Review

This week has two parts and then the midterm. Part A puts the tools from Weeks 4 to 7 to work on a real dataset: you will explore it from the first look to a written finding. Part B reviews Weeks 1 to 7 with short practice questions, and the answers are at the end of the part.

---

# Part A: Exploratory Data Analysis

## What exploratory analysis is

Exploratory data analysis (EDA) is what you do between getting a dataset and trusting it. You look at the data from several sides, ask small questions, and let each answer suggest the next one. Nothing here needs new libraries. What is new is the order of the work and the habit of doubting a first answer.

| Stage | Question | Tools you already have |
|---|---|---|
| First look | What is one row? How big is it? What is missing? | `shape`, `head`, `isna`, `duplicated` |
| One column | What values are normal? Is anything odd? | `describe`, `value_counts`, histogram |
| Two columns | Do they move together? Do groups differ? | scatter plot, box plot, `groupby` |
| Three columns | Does the pattern hold inside each group? | `hue`, `groupby` with two keys |
| Findings | What can I claim, and how sure am I? | one sentence and one chart |

You will go around this loop more than once. A strange histogram sends you back to the raw rows, and a surprising scatter plot sends you to a third column.

## The dataset

The `penguins` dataset holds real measurements of three penguin species, collected at Palmer Station in Antarctica between 2007 and 2009. seaborn can load it:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="whitegrid")
penguins = sns.load_dataset("penguins")
print(penguins.shape)
print(penguins.iloc[0])
```

Output:

```
(344, 7)
species                 Adelie
island               Torgersen
bill_length_mm            39.1
bill_depth_mm             18.7
flipper_length_mm        181.0
body_mass_g             3750.0
sex                       Male
Name: 0, dtype: object
```

One row is one penguin. The bill is the beak, measured in length and depth, and the flipper is the wing. Before any chart, write down what a row is. Most wrong totals come from being mistaken about that.

## First look: what is missing

```python
print(penguins.isna().sum())
print("Duplicate rows:", penguins.duplicated().sum())
print(penguins[penguins["bill_length_mm"].isna()].T)
```

Output:

```
species               0
island                0
bill_length_mm        2
bill_depth_mm         2
flipper_length_mm     2
body_mass_g           2
sex                  11
dtype: int64
Duplicate rows: 0
                         3       339
species               Adelie  Gentoo
island             Torgersen  Biscoe
bill_length_mm           NaN     NaN
bill_depth_mm            NaN     NaN
flipper_length_mm        NaN     NaN
body_mass_g              NaN     NaN
sex                      NaN     NaN
```

Two penguins have no measurements at all, so they cannot help with any question about size. Nine more are only missing `sex`. Drop the two empty rows and keep the nine, because they are still useful whenever sex is not part of the question:

```python
penguins = penguins.dropna(subset=["body_mass_g"]).copy()
print(penguins.shape)
print(penguins.groupby(["species", "island"]).size().unstack(fill_value=0))
```

Output:

```
(342, 7)
island     Biscoe  Dream  Torgersen
species                            
Adelie         44     56         51
Chinstrap       0     68          0
Gentoo        123      0          0
```

The second table shows how the data was collected. Gentoo penguins were only measured on Biscoe and Chinstraps only on Dream. If we ever compare islands, we will partly be comparing species.

## One column at a time

```python
print(penguins[["flipper_length_mm", "body_mass_g"]].describe().round(1))

fig, ax = plt.subplots(figsize=(6, 4))
ax.hist(penguins["flipper_length_mm"], bins=range(170, 236, 3), edgecolor="white")
ax.set_title("Flipper length of 342 penguins")
ax.set_xlabel("Flipper length (mm)")
ax.set_ylabel("Penguins")
```

Output:

```
       flipper_length_mm  body_mass_g
count              342.0        342.0
mean               200.9       4201.8
std                 14.1        802.0
min                172.0       2700.0
25%                190.0       3550.0
50%                197.0       4050.0
75%                213.0       4750.0
max                231.0       6300.0
```

![Histogram of flipper length with two humps](figures/penguin_hist.png)

`describe` gives a mean of about 201 mm, and nothing in its output looks strange. The histogram shows two humps, near 190 and 215, and the mean falls on the slope between them. Two humps usually mean that two kinds of things are mixed in one column. That is a new question: which groups?

## Comparing groups

```python
fig, ax = plt.subplots(figsize=(6, 4))
sns.boxplot(data=penguins, x="species", y="flipper_length_mm", ax=ax)
ax.set_title("Flipper length by species")
ax.set_xlabel("")
ax.set_ylabel("Flipper length (mm)")
```

![Box plot of flipper length by species](figures/penguin_box.png)

Gentoo penguins form the right hump by themselves. Adelie and Chinstrap overlap and share the left one. An average over all 342 penguins describes no actual species.

## Two numeric columns: correlation

A scatter plot shows whether two numeric columns move together. `corr` puts a number on it, from -1 to 1. Close to 1 means the points rise along a line, close to -1 means they fall along one, and close to 0 means there is no straight-line pattern.

```python
print(round(penguins["flipper_length_mm"].corr(penguins["body_mass_g"]), 2))

fig, ax = plt.subplots(figsize=(6, 4))
sns.scatterplot(data=penguins, x="flipper_length_mm", y="body_mass_g", hue="species", ax=ax)
ax.set_title("Flipper length and body mass")
ax.set_xlabel("Flipper length (mm)")
ax.set_ylabel("Body mass (g)")
```

Output:

```
0.87
```

![Scatter plot of flipper length and body mass by species](figures/penguin_mass.png)

Penguins with longer flippers are heavier, and the pattern holds across all three species. Always draw the scatter plot too, because one odd point or a curve can make the number misleading. Correlation also does not say that one thing causes the other. Here both simply follow from being a bigger bird.

## When groups hide the pattern

Now compare the two bill measurements. First over the whole table, then inside each species:

```python
print("All:", round(penguins["bill_length_mm"].corr(penguins["bill_depth_mm"]), 2))
for species, group in penguins.groupby("species"):
    print(species, round(group["bill_length_mm"].corr(group["bill_depth_mm"]), 2))

fig, axes = plt.subplots(1, 2, figsize=(11, 4), sharey=True)
sns.regplot(data=penguins, x="bill_length_mm", y="bill_depth_mm", ax=axes[0], line_kws={"color": "red"})
sns.scatterplot(data=penguins, x="bill_length_mm", y="bill_depth_mm", hue="species", ax=axes[1])
sns.move_legend(axes[1], "upper left", bbox_to_anchor=(1, 1))
axes[0].set_title("All penguins together")
axes[1].set_title("Colored by species")
for ax in axes:
    ax.set_xlabel("Bill length (mm)")
    ax.set_ylabel("Bill depth (mm)")
fig.tight_layout()
```

Output:

```
All: -0.24
Adelie 0.39
Chinstrap 0.65
Gentoo 0.64
```

![Bill length and depth, first as one group and then colored by species](figures/penguin_bills.png)

Over the whole table, longer bills look shallower. Inside every species, longer bills are deeper. The overall trend is false in the sense that matters: it comes from Gentoo penguins having long, shallow bills, not from how bills grow. A pattern that reverses when you split the data into groups is called Simpson's paradox. The defense is a habit: before you report a relationship, color it by the most obvious grouping column and look again.

## Outliers: investigate before deleting

The box plot in Week 7 (Part C, "Comparing groups: boxplot") marked points further than 1.5 box lengths from the box. The same rule in code gives you the actual rows:

```python
def outliers(df, column):
    q1, q3 = df[column].quantile([0.25, 0.75])
    length = q3 - q1
    return df[(df[column] < q1 - 1.5 * length) | (df[column] > q3 + 1.5 * length)]


print(len(outliers(penguins, "body_mass_g")))
chinstrap = penguins[penguins["species"] == "Chinstrap"]
print(outliers(chinstrap, "body_mass_g")[["species", "sex", "body_mass_g"]])
```

Output:

```
0
       species     sex  body_mass_g
189  Chinstrap    Male       4800.0
190  Chinstrap  Female       2700.0
```

`quantile(0.25)` is the value that a quarter of the data falls below. No penguin is unusual in the full table, but two are unusual for a Chinstrap: a very light female and a very heavy male. Both weights are possible, so they stay. An outlier is a question, not an error. Remove a value only when you know it is wrong, and say so when you do.

## Writing down a finding

An analysis ends in sentences. A useful finding has a claim, the evidence and a limit:

> Gentoo penguins are the heaviest of the three species, averaging 5,076 g against about 3,711 g for the other two. The sample covers three islands over three years, and Gentoos were measured on only one of them.

Compare that with "there is a strong relationship between species and mass", which gives the reader nothing to check or use. Put a number in every finding, name the group it is about, and mention the thing most likely to prove you wrong.

## Exercise: did free delivery Tuesdays work?

In April the owners tried something new: delivery was free every Tuesday, starting April 6. Tuesday orders went up and they are happy. They want to keep the offer in May. We will explore April and check whether the offer was as good as it looks.

Download `orders_apr.csv` from this week's course materials and put it in `campusbite/data/`. Create `week08_campusbite.ipynb` in the `campusbite` folder. You need `pipeline.py` and `data/orders_mar_full.csv` from the Week 7 Part A exercise, "A reusable CampusBite pipeline" (Steps 1 and 3, in `week07_campusbite.ipynb`).

Step 1. Run the pipeline on April and take a first look at one column, the subtotal:

```python
import pandas as pd
import matplotlib.pyplot as plt
import pipeline
from campusbite_utils import SERVICE_FEE

apr = pipeline.run("data/orders_apr.csv", "data/orders_apr_full.csv")
print(apr["subtotal"].describe().round(2))
print(apr.sort_values("subtotal", ascending=False)[["order_id", "day", "restaurant", "subtotal"]].head(3))
```

Output:

```
data/orders_apr.csv: 1538 orders -> data/orders_apr_full.csv
count    1538.00
mean       24.15
std        27.29
min         2.50
25%        11.25
50%        19.25
75%        32.94
max       864.00
Name: subtotal, dtype: float64
     order_id        day     restaurant  subtotal
609      8398    Tuesday  Slice Society    864.00
98       7887     Friday  Slice Society    111.75
714      8503  Wednesday    Noodle Nook     93.75
```

The largest order is almost eight times the second largest. We asked the owners: it is real, a catering order for a campus event that would have been placed on any day. Keep it in the April file, but leave it out of a question about ordinary Tuesdays.

Step 2. Stack March and April, and count delivered orders per night for each day of the week. The two months do not have the same number of each day, so count the nights as well:

```python
mar = pd.read_csv("data/orders_mar_full.csv", parse_dates=["placed_at", "delivered_at"])
both = pd.concat([mar.assign(month="Mar"), apr.assign(month="Apr")], ignore_index=True)
orders = both[(both["status"] == "delivered") & (both["subtotal"] < 500)].copy()
orders["date"] = orders["placed_at"].dt.date

days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
by_day = orders.groupby(["day", "month"]).agg(orders=("order_id", "count"), nights=("date", "nunique"))
per_night = (by_day["orders"] / by_day["nights"]).unstack().reindex(days)[["Mar", "Apr"]].round(1)
print(per_night)

ax = per_night.plot(kind="bar", rot=0, figsize=(8, 4))
ax.set_title("Delivered orders per night by day")
ax.set_xlabel("")
ax.set_ylabel("Orders per night")
ax.figure.savefig("figures/orders_by_day.png", dpi=150, bbox_inches="tight")
```

Output:

```
month       Mar   Apr
day                  
Monday     41.8  36.0
Tuesday    41.6  60.0
Wednesday  41.4  43.2
Thursday   45.5  45.4
Friday     47.2  49.0
Saturday   49.8  49.8
Sunday     50.8  51.8
```

![Orders per night by day of the week for March and April](figures/campusbite_orders_by_day.png)

Step 3. The owners are right about the count. Now look at what those orders were worth. CampusBite earns the commission, the delivery fee and the service fee on each order. Compare Tuesdays with all other days, so that a change in April as a whole is not mistaken for an effect of the offer:

```python
orders["income"] = orders["commission"] + orders["delivery_fee"] + SERVICE_FEE
orders["day_type"] = orders["day"].where(orders["day"] == "Tuesday", "other days")

summary = orders.groupby(["day_type", "month"]).agg(
    orders=("order_id", "count"),
    nights=("date", "nunique"),
    median_subtotal=("subtotal", "median"),
    late_share=("late", "mean"),
    income=("income", "sum"),
)
summary["income_per_order"] = summary["income"] / summary["orders"]
summary["income_per_night"] = summary["income"] / summary["nights"]
print(summary.drop(columns="income").round(2).T)
```

Output:

```
day_type         Tuesday         other days         
month                Apr     Mar        Apr      Mar
orders            240.00  208.00    1195.00  1189.00
nights              4.00    5.00      26.00    26.00
median_subtotal    12.50   22.50      21.75    22.25
late_share          0.44    0.23       0.26     0.24
income_per_order    4.72    9.45       9.47     9.28
income_per_night  283.29  393.00     435.32   424.20
```

Step 4. Put the two sides of the story in one figure, then write your finding in a Markdown cell with a claim, the evidence and a limit:

```python
tuesday = summary.loc["Tuesday"].loc[["Mar", "Apr"]]
fig, axes = plt.subplots(1, 2, figsize=(9, 4))
axes[0].bar(tuesday.index, tuesday["orders"] / tuesday["nights"], color="steelblue")
axes[0].set_title("Orders per Tuesday")
axes[1].bar(tuesday.index, tuesday["income_per_night"], color="seagreen")
axes[1].set_title("CampusBite income per Tuesday ($)")
fig.tight_layout()
fig.savefig("figures/free_tuesdays.png", dpi=150, bbox_inches="tight")
```

![Orders per Tuesday went up while income per Tuesday went down](figures/campusbite_free_tuesdays.png)

Things to notice:

- Orders per Tuesday rose from about 42 to 60, while other days barely moved. The offer did bring in orders.
- Income per Tuesday fell from $393 to $283, a drop of 28%, while other days rose about 3%. Each free delivery order earned $4.72 instead of $9.45. The lost delivery fee is only part of it: the median basket also fell from $22.50 to $12.50, so the commission shrank too. With no fee to spread over a bigger order, a single small item is worth ordering.
- The late share on Tuesdays went from 23% to 44%, while other days stayed near 25%. More orders with the same couriers means longer waits, and Week 7 (Part C exercise, "Ratings and delivery times by cuisine", Step 3) showed what waiting does to ratings.
- Other days are the comparison group. Without them, someone could say that April was simply a slower month.
- The limits: April had only four Tuesdays, and an offer may pay off later by bringing new customers who stay. Mondays dropped from 42 to 36 orders. Perhaps some customers waited a day for free delivery, but four Mondays are too few to tell.
- One row changed the story. With the catering order left in, that single order would have added about $106 of income to the April Tuesdays. We left it out because of what it is, not because it was inconvenient, and the finding should say so.

### Challenge

How many orders would a free delivery Tuesday need to earn as much as a March Tuesday? Use `income_per_order` and `income_per_night` from `summary`. Then suppose the owners offered free delivery only on subtotals of $20 or more. Filter the April Tuesday orders to see how many already qualify, and write one sentence recommending what to try in May.

---

# Part B: Midterm Review

## What the midterm covers

The midterm covers Weeks 1 to 7. Use this table to find your weak spots: if you cannot do what the last column says without looking, go back to that week's notes and redo its exercise.

| Week | Topics | You should be able to |
|---|---|---|
| 1 | Types, variables, conditions, loops | Trace a loop by hand and give its output |
| 2 | Functions, strings, lists, dictionaries | Write a function that returns a value; count with a dictionary |
| 3 | Searching, sorting, Big O, files, exceptions | State the Big O of a loop; catch a specific error |
| 4 | JSON, NumPy, pandas basics | Reach a nested value; use a boolean mask; flatten records |
| 5 | Filtering, new columns, cleaning | Combine conditions; fix types, text and missing values |
| 6 | groupby, merge, reshape | Predict the rows a join returns; build a pivot table |
| 7 | Pipelines, matplotlib, seaborn | Write a step as a function; pick and label the right chart |

Each topic below ends with practice questions. Answer on paper before you run anything, because predicting what code does is a different skill from running it.

## Python core (Weeks 1 and 2)

These pairs are easy to mix up:

| Easy to confuse | The difference |
|---|---|
| `print(x)` and `return x` | `print` shows a value; only `return` hands it back to the caller |
| `b = a` and `b = a.copy()` | The first is a second name for the same list; the second is a new list |
| `nums.sort()` and `sorted(nums)` | The first changes the list and returns `None`; the second returns a new list |
| `d["key"]` and `d.get("key", 0)` | The first raises `KeyError` when the key is missing; the second gives the default |
| `=` and `==` | Assign a value; compare two values |

Question 1. What does this print?

```python
def add_bonus(scores, bonus=5):
    for i in range(len(scores)):
        scores[i] += bonus


a = [70, 80, 90]
b = a
result = add_bonus(b)
print(a[:2], result)
```

Question 2. Write a function `word_counts(text)` that returns a dictionary with how often each word appears, ignoring case and outer spaces. `word_counts(" The cat saw the dog ")` should give 2 for `"the"`.

## Algorithms, files and errors (Week 3)

Count how the work grows with the input. One loop over n items is O(n), a loop inside a loop is O(n²), and halving the list at each step is O(log n). Binary search needs sorted data, and sorting costs O(n log n), so for a single lookup in unsorted data a linear search is cheaper.

Question 3. What is the Big O of this function? Assume both lists have n items. Then rewrite it to run in O(n).

```python
def in_both(first, second):
    found = []
    for item in first:
        if item in second:
            found.append(item)
    return found
```

Question 4. What does this print?

```python
total = 0
for text in ["12", "n/a", "8"]:
    try:
        total += int(text)
    except ValueError:
        print("skipped", text)
    else:
        print("added", text)
print(total)
```

## JSON, NumPy and pandas (Week 4)

A JSON object becomes a dictionary and a JSON array becomes a list, so you reach a nested value one level at a time. In NumPy, a comparison on an array gives an array of True and False, which can select elements or be averaged into a share.

Question 5. Given this data, write one expression for Ben's city that does not crash when a student has no address, and one that gives the list of all course codes Ana takes.

```python
data = {"students": [
    {"name": "Ana", "address": {"city": "Mount Pleasant"},
     "courses": [{"code": "CPS 285"}, {"code": "STA 282"}]},
    {"name": "Ben", "courses": []},
]}
```

Question 6. `temps = np.array([61, 75, 82, 58, 90])`. Give the value of `temps[temps > 70].mean()` and of `(temps > 70).mean()`, and say in words what each one means.

## Filtering, cleaning, grouping and joining (Weeks 5 and 6)

Questions 7 to 9 use these two tables:

```python
students = pd.DataFrame({
    "name": ["Ana", "Ben", "Cy", "Di", "Eli"],
    "major": ["CS", "Math", "CS", "Stats", "Math"],
    "gpa": [3.7, 3.2, None, 3.5, 2.8],
})
advisors = pd.DataFrame({
    "major": ["CS", "Math", "Physics"],
    "advisor": ["Dr. Lee", "Dr. Roy", "Dr. Kim"],
})
```

Three rules to have ready:

- Combine masks with `&`, `|` and `~`, and put each condition in parentheses. `and` and `or` do not work on columns.
- `size` counts rows and `count` counts non-missing values. `mean` skips missing values.
- A left join keeps every row of the left table, and an inner join keeps only matching keys. A duplicated key on the right repeats rows on the left, which `validate="many_to_one"` catches.

Question 7. This line fails. Fix it.

```python
students[students["gpa"] > 3 and students["major"] == "CS"]
```

Question 8. For each major, give the number of students, the number with a GPA and the average GPA, in one `groupby` with `agg`. What are the three values for CS?

Question 9. How many rows does `students.merge(advisors, on="major", how=...)` return for `"left"`, `"inner"` and `"outer"`? Which rows have a missing advisor?

## Pipelines and charts (Week 7)

A pipeline step takes a DataFrame and returns a new one, starting with `df.copy()`. Choose a chart from the question: line for change over time, bar for categories, histogram for the shape of one column, scatter for two numeric columns.

Question 10. Write a step `drop_missing_gpa(df)` and use it with `pipe` to get the average GPA by major as a sorted bar chart. Name two things the chart needs before you show it to anyone.

## Answers to the practice questions

Question 1. `[75, 85] None`. `b = a` makes both names point to one list, so changing `b` inside the function changes `a`. The function has no `return`, so `result` is `None`.

Question 2.

```python
def word_counts(text):
    counts = {}
    for word in text.lower().split():
        counts[word] = counts.get(word, 0) + 1
    return counts


print(word_counts(" The cat saw the dog "))
```

Output:

```
{'the': 2, 'cat': 1, 'saw': 1, 'dog': 1}
```

`split()` with no argument already ignores outer spaces. A common slip is putting `return` inside the loop, which stops after the first word.

Question 3. It is O(n²), even though only one loop is visible. `item in second` on a list is a linear search, and it runs once for each of the n items. Checking a set takes about the same time however large the set is, so building one first brings the whole function down to O(n):

```python
def in_both(first, second):
    lookup = set(second)
    found = []
    for item in first:
        if item in lookup:
            found.append(item)
    return found


print(in_both(["Ana", "Ben", "Cy"], ["Cy", "Di", "Ana"]))
```

Output:

```
['Ana', 'Cy']
```

Question 4. It prints `added 12`, `skipped n/a`, `added 8` and then `20`. `else` runs only when the `try` block raised nothing, and the loop carries on after the error.

Question 5.

```python
data = {"students": [
    {"name": "Ana", "address": {"city": "Mount Pleasant"},
     "courses": [{"code": "CPS 285"}, {"code": "STA 282"}]},
    {"name": "Ben", "courses": []},
]}
print(data["students"][1].get("address", {}).get("city"))
print([c["code"] for c in data["students"][0]["courses"]])
```

Output:

```
None
['CPS 285', 'STA 282']
```

The empty dictionary in the first `get` is what lets the second `get` run.

Question 6.

```python
temps = np.array([61, 75, 82, 58, 90])
print(temps[temps > 70].mean().round(2), (temps > 70).mean())
```

Output:

```
82.33 0.6
```

The first is the average of the temperatures above 70. The second is the share of temperatures above 70, because True counts as 1 and False as 0.

Question 7. Use `&` and parentheses:

```python
print(students[(students["gpa"] > 3) & (students["major"] == "CS")])
```

Output:

```
  name major  gpa
0  Ana    CS  3.7
```

Cy is not in the result, because a comparison with a missing value is False.

Question 8.

```python
print(students.groupby("major").agg(students=("name", "size"), with_gpa=("gpa", "count"), avg_gpa=("gpa", "mean")))
```

Output:

```
       students  with_gpa  avg_gpa
major                             
CS            2         1      3.7
Math          2         2      3.0
Stats         1         1      3.5
```

For CS the values are 2, 1 and 3.7. The average rests on one student, which the counts make visible.

Question 9.

```python
for how in ["left", "inner", "outer"]:
    print(how, len(students.merge(advisors, on="major", how=how)))
```

Output:

```
left 5
inner 4
outer 6
```

Left keeps all five students. Inner loses Di, because Stats has no advisor. Outer keeps the five students and adds a row for Physics, which has an advisor but no students. Di has a missing advisor in the left and outer results.

Question 10.

```python
def drop_missing_gpa(df):
    return df.dropna(subset=["gpa"]).copy()


avg = students.pipe(drop_missing_gpa).groupby("major")["gpa"].mean().sort_values()
ax = avg.plot(kind="bar", rot=0, title="Average GPA by major")
ax.set_ylabel("GPA")
```

It needs a title and labeled axes. The bars must also start at zero, which pandas does by default.

## Exercise: a CampusBite practice run

This exercise mixes all seven weeks, one step per block of topics. Close your notes, give yourself about ten minutes per step, and read the code only after you have your own version. Continue in `week08_campusbite.ipynb`.

Step 1 (Weeks 1 to 3). A restaurant sent its evening sales as text. Write `parse_sale(line)`, which returns the cleaned name and the amount, or lets Python raise `ValueError` for a bad amount. Total the sales per restaurant in a dictionary, skip bad lines with a message, and print the totals from highest to lowest:

```python
sales = ["Pita Palace: 24.50", " noodle nook:18.00", "PITA PALACE:oops", "Taco Tribe : 31.25", "Noodle Nook: 22.75"]


def parse_sale(line):
    """Return (name, amount) from 'name: amount'. Raise ValueError if the amount is broken."""
    name, amount = line.split(":")
    return name.strip().title(), float(amount)


totals = {}
for line in sales:
    try:
        name, amount = parse_sale(line)
    except ValueError as e:
        print("Skipped:", e)
        continue
    totals[name] = totals.get(name, 0) + amount

for name, amount in sorted(totals.items(), key=lambda pair: pair[1], reverse=True):
    print(f"{name:<14}{amount:>8.2f}")
```

Output:

```
Skipped: could not convert string to float: 'oops'
Noodle Nook      40.75
Taco Tribe       31.25
Pita Palace      24.50
```

Step 2 (Week 4). These two orders have the nested shape of the app feed from Week 4. Make a table with one row per item that also carries the order id and the restaurant, and compute the total of each order:

```python
app_orders = [
    {"id": 9401, "restaurant": "Taco Tribe", "items": [
        {"name": "Fish Taco", "price": 3.75, "qty": 3}, {"name": "Horchata", "price": 2.50, "qty": 1}]},
    {"id": 9402, "restaurant": "Green Bowl", "items": [{"name": "Kale Caesar", "price": 9.50, "qty": 2}]},
]
items = pd.json_normalize(app_orders, record_path="items", meta=["id", "restaurant"])
items["line_total"] = items["price"] * items["qty"]
print(items)
print(items.groupby("id")["line_total"].sum())
```

Output:

```
          name  price  qty    id  restaurant  line_total
0    Fish Taco   3.75    3  9401  Taco Tribe       11.25
1     Horchata   2.50    1  9401  Taco Tribe        2.50
2  Kale Caesar   9.50    2  9402  Green Bowl       19.00
id
9401    13.75
9402    19.00
Name: line_total, dtype: float64
```

Step 3 (Weeks 5 and 6). From the clean April table that Step 1 of the Part A exercise, "Did free delivery Tuesdays work?", saved, keep delivered orders that were paid by card and have a subtotal under $500. Then show the number of orders and the late share for each cuisine, with the highest late share first:

```python
apr = pd.read_csv("data/orders_apr_full.csv", parse_dates=["placed_at", "delivered_at"])
card = apr[(apr["status"] == "delivered") & (apr["payment_method"] == "card") & (apr["subtotal"] < 500)]
by_cuisine = card.groupby("cuisine").agg(orders=("order_id", "count"), late_share=("late", "mean"))
print(by_cuisine.sort_values("late_share", ascending=False).round(2))
```

Output:

```
               orders  late_share
cuisine                          
Indian            121        0.60
Asian             144        0.42
Mediterranean     150        0.29
Mexican            92        0.26
Salads             86        0.14
Pizza             189        0.13
```

Step 4 (Weeks 6 and 7). Count April's delivered orders per customer, join the names from `customers.csv` (in `data/` since the Week 6 Part B exercise, "Joining CampusBite lookup tables"), and draw the five most frequent customers as horizontal bars:

```python
customers = pd.read_csv("data/customers.csv")
delivered = apr[apr["status"] == "delivered"]
counts = delivered.groupby("customer_id").size().reset_index(name="orders")
top = (counts.merge(customers[["customer_id", "name"]], on="customer_id", how="left", validate="one_to_one")
       .sort_values("orders", ascending=False)
       .head(5))
print(top)

fig, ax = plt.subplots(figsize=(6, 3.5))
ax.barh(top["name"], top["orders"], color="steelblue")
ax.invert_yaxis()
ax.set_title("Most frequent customers in April")
ax.set_xlabel("Delivered orders")
fig.savefig("figures/top_customers.png", dpi=150, bbox_inches="tight")
```

Output:

```
   customer_id  orders   name
44        C045      42  Sofia
20        C021      42    Leo
1         C002      39  Priya
40        C041      39    Wes
34        C035      38  Tariq
```

![Horizontal bar chart of the five most frequent customers](figures/campusbite_top_customers.png)

Things to notice:

- In Step 1, `parse_sale` does not handle the error itself. It lets `ValueError` rise, and the loop decides what to do with it. That keeps the function reusable, as with `parse_row` in Step 2 of the Week 3 Part C exercise, "Loading CampusBite orders from a file".
- `record_path` in Step 2 names the list that becomes rows, and `meta` names the outer fields to repeat on each row.
- In Step 3 the mask comes before the `groupby`. Grouping first and filtering afterwards would answer a different question.
- `validate="one_to_one"` in Step 4 works because `counts` has one row per customer. Joining the names before counting would need `many_to_one`.
- `invert_yaxis` puts the first row at the top, since `barh` draws from the bottom up.

### Challenge

Write three midterm questions of your own from CampusBite code: one that asks for the output of a loop, one with a bug to fix in a pandas line, and one that asks which join to use. Trade with a classmate, answer each other's on paper, and then run the code to settle any disagreement.

---

## Reference
- [Exploratory data analysis (Wikipedia)](https://en.wikipedia.org/wiki/Exploratory_data_analysis)
- [Palmer Penguins dataset](https://allisonhorst.github.io/palmerpenguins/)
- [Simpson's paradox (Wikipedia)](https://en.wikipedia.org/wiki/Simpson%27s_paradox)
- [pandas.DataFrame.corr](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html)
- [How to calculate summary statistics](https://pandas.pydata.org/docs/getting_started/intro_tutorials/06_calculate_statistics.html)
- [seaborn: visualizing statistical relationships](https://seaborn.pydata.org/tutorial/relational.html)
- [Python Tutorial](https://www.w3schools.com/python/)
- [Pandas Tutorial](https://www.w3schools.com/python/pandas/default.asp)
- [Pandas exercises](https://www.w3schools.com/python/pandas/pandas_exercises.asp)
- [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)
