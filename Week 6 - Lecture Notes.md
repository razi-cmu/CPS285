# CPS 285 Programming for Data Science
## Week 6: Grouping, Combining and Reshaping Data

This week has three parts. Part A is about splitting a table into groups and summarizing each group, which turns thousands of rows into a short table that answers a question. Part B shows how to combine tables: stacking rows from several files and joining tables that share a key. Part C is about reshaping: moving between long tables, where each row is one measurement, and wide tables, where each row holds many.

---

# Part A: Grouping and Summarizing

## A table to work with

The examples in Parts A, B and C use the `students` table from Week 5 (Part A, "A table to work with"), with the same eight students and Hal's missing GPA.

```python
import pandas as pd
import numpy as np

students = pd.DataFrame({
    "name": ["Ana", "Ben", "Cy", "Di", "Eli", "Fay", "Gus", "Hal"],
    "major": ["CS", "Math", "CS", "Stats", "Math", "CS", "Stats", "Data Science"],
    "year": [2, 3, 4, 1, 2, 3, 4, 1],
    "gpa": [3.7, 3.2, 3.9, 3.5, 2.8, 2.6, 3.4, None],
    "credits": [15, 12, 16, 15, 9, 14, 12, 15],
    "email": ["ana@cmich.edu", "ben@gmail.com", "cy@cmich.edu", "di@cmich.edu",
              "eli@yahoo.com", "fay@cmich.edu", "gus@cmich.edu", "hal@cmich.edu"],
})
```

## Split, apply, combine

In Week 2, we counted values per group with a loop and a dictionary, and Week 5 answered questions like "what is the average GPA of CS students?" with a filter followed by `mean()`. Asking the same question for every major would take one filter per major. Grouping does it in one step, in three stages:

1. Split the rows into groups by the values of a column.
2. Apply a calculation to each group separately.
3. Combine the results into one new table, one row per group.

In pandas this is `groupby`, followed by the column to summarize and the calculation:

```python
students.groupby("major")["gpa"].mean()
```

Output:

```
major
CS              3.40
Data Science     NaN
Math            3.00
Stats           3.45
Name: gpa, dtype: float64
```

The result is a Series whose index is the group labels, sorted alphabetically. `mean` skips missing values inside a group, so Hal's `NaN` did not affect any other major. Data Science has no known GPA at all, so its mean is `NaN`.

The statistics you used on NumPy arrays and Series all work after `groupby`: `sum`, `mean`, `median`, `min`, `max`, `std`, `count`, `nunique`. Sorting the result ranks the groups:

```python
students.groupby("major")["gpa"].mean().round(2).sort_values(ascending=False)
```

Output:

```
major
Stats           3.45
CS              3.40
Math            3.00
Data Science     NaN
Name: gpa, dtype: float64
```

## size and count

Two ways of counting rows per group give different answers when values are missing:

```python
students.groupby("major").size()
```

Output:

```
major
CS              3
Data Science    1
Math            2
Stats           2
dtype: int64
```

```python
students.groupby("major")["gpa"].count()
```

Output:

```
major
CS              3
Data Science    0
Math            2
Stats           2
Name: gpa, dtype: int64
```

`size` counts rows. `count` counts non-missing values in the chosen column. Hal is one Data Science student with zero known GPAs. Use `size` for "how many", and `count` when you want to know how many values a mean was based on.

`value_counts` is a shortcut for `size` on one column, sorted from largest to smallest: `students["major"].value_counts()`.

## Several statistics at once with agg

`agg` takes a list of calculations and returns one column per calculation:

```python
students.groupby("major")["gpa"].agg(["mean", "min", "max", "count"])
```

Output:

```
              mean  min  max  count
major                              
CS            3.40  2.6  3.9      3
Data Science   NaN  NaN  NaN      0
Math          3.00  2.8  3.2      2
Stats         3.45  3.4  3.5      2
```

To summarize different columns in different ways and choose the names of the results, use named aggregation. Each argument is `new_name=(column, calculation)`:

```python
summary = students.groupby("major").agg(
    students=("name", "count"),
    avg_gpa=("gpa", "mean"),
    total_credits=("credits", "sum"),
).round(2)
print(summary)
```

Output:

```
              students  avg_gpa  total_credits
major                                         
CS                   3     3.40             45
Data Science         1      NaN             15
Math                 2     3.00             21
Stats                2     3.45             27
```

Named aggregation is the form you will use most. The result is an ordinary DataFrame for filtering, sorting, and adding columns.

## Grouping by more than one column

A list of columns makes one group for each combination that appears in the data:

```python
students.groupby(["major", "year"])["credits"].sum()
```

Output:

```
major         year
CS            2       15
              3       14
              4       16
Data Science  1       15
Math          2        9
              3       12
Stats         1       15
              4       12
Name: credits, dtype: int64
```

The index now has two levels, major and year. A two-level index is awkward to filter, so it is common to turn the group labels back into ordinary columns with `as_index=False` (or `reset_index()` afterwards):

```python
students.groupby(["major", "year"], as_index=False)["credits"].sum()
```

Output:

```
          major  year  credits
0            CS     2       15
1            CS     3       14
2            CS     4       16
3  Data Science     1       15
4          Math     2        9
5          Math     3       12
6         Stats     1       15
7         Stats     4       12
```

You can also group by a Series that is not a column, such as a condition. Here the groups are True and False:

```python
students.groupby(students["email"].str.endswith("@cmich.edu"))["gpa"].mean()
```

Output:

```
email
False    3.00
True     3.42
Name: gpa, dtype: float64
```

## transform: group results on every row

`agg` returns one row per group. Sometimes you want the group's value next to every original row instead, for example to compare each student with the average of their own major. `transform` does this: it computes the group result and repeats it on every row of that group, so the result lines up with the original table.

```python
students["major_avg"] = students.groupby("major")["gpa"].transform("mean")
students["above_avg"] = students["gpa"] > students["major_avg"]
print(students[["name", "major", "gpa", "major_avg", "above_avg"]].round(2))
```

Output:

```
  name         major  gpa  major_avg  above_avg
0  Ana            CS  3.7       3.40       True
1  Ben          Math  3.2       3.00       True
2   Cy            CS  3.9       3.40       True
3   Di         Stats  3.5       3.45       True
4  Eli          Math  2.8       3.00      False
5  Fay            CS  2.6       3.40      False
6  Gus         Stats  3.4       3.45      False
7  Hal  Data Science  NaN        NaN      False
```

Fay's 2.6 is compared with the CS average of 3.40, and Gus's 3.4 with the Stats average of 3.45. Rule of thumb: `agg` when you want a summary table, `transform` when you want a new column.

## Looking inside the groups

When a result looks wrong, look at one group directly:

```python
g = students.groupby("major")
g.ngroups                  # 4
g.get_group("CS")[["name", "gpa"]]
```

Output:

```
  name  gpa
0  Ana  3.7
2   Cy  3.9
5  Fay  2.6
```

Rows whose group key is missing are left out of every group by default. If Hal's major were `NaN` instead of "Data Science", Hal would vanish from the summary without a warning. `groupby("major", dropna=False)` keeps those rows as their own group, which is a good check after cleaning.

## Exercise: CampusBite revenue by restaurant and hour

Last week we cleaned all of February. Now the owners want the month summarized: how much each restaurant brought in, how reliable each one is, and which hours of the evening are the hardest.

Create `week06_campusbite.ipynb` in the `campusbite` folder. This exercise reads `data/orders_feb_clean.csv`, which you saved in Step 4 of the Week 5 Part C exercise, "Cleaning a month of CampusBite orders". `order_total` and `DELIVERY_PROMISE_MIN` come from `campusbite_utils.py` (Week 3, Part C exercise, "Loading CampusBite orders from a file").

Step 1. Load the clean month and add the columns we need. A CSV file stores dates as text, so `parse_dates` tells `read_csv` which columns to turn back into dates. The total reuses `order_total` row by row, exactly as in Step 2 of the Week 5 Part B exercise, "Adding CampusBite columns". The late flag uses `np.where` (Week 5, Part B, "Columns from conditions") so that orders with no delivery time stay missing instead of counting as on time:

```python
import numpy as np
import pandas as pd
from campusbite_utils import order_total, DELIVERY_PROMISE_MIN

orders = pd.read_csv("data/orders_feb_clean.csv", parse_dates=["placed_at", "delivered_at"])
orders["total"] = orders.apply(lambda r: order_total(r["subtotal"], r["delivery_fee"], r["tip_percent"]), axis=1)
orders["late"] = np.where(orders["minutes"].isna(), np.nan, orders["minutes"] > DELIVERY_PROMISE_MIN)
orders["hour"] = orders["placed_at"].dt.hour

delivered = orders[orders["status"] == "delivered"]
print(orders.shape, delivered.shape)
print(f"Revenue: ${delivered['total'].sum():,.2f}, late: {delivered['late'].mean():.0%}")
```

Output:

```
(1308, 16) (1219, 16)
Revenue: $45,360.53, late: 33%
```

Step 2. One row per restaurant:

```python
by_rest = delivered.groupby("restaurant").agg(
    orders=("order_id", "count"),
    revenue=("total", "sum"),
    avg_order=("total", "mean"),
    avg_minutes=("minutes", "mean"),
    late_share=("late", "mean"),
).round(2).sort_values("revenue", ascending=False)
print(by_rest)
```

Output:

```
               orders   revenue  avg_order  avg_minutes  late_share
restaurant                                                         
Pita Palace       283  11526.52      40.73        35.05        0.30
Slice Society     306  10403.24      34.00        30.85        0.14
Noodle Nook       259   9692.45      37.42        38.88        0.47
Curry Corner      210   7395.73      35.22        43.21        0.60
Green Bowl        161   6342.59      39.39        32.63        0.20
```

Step 3. One row per hour of the evening:

```python
by_hour = delivered.groupby("hour").agg(
    orders=("order_id", "count"),
    revenue=("total", "sum"),
    late_share=("late", "mean"),
).round(2)
print(by_hour)
```

Output:

```
      orders  revenue  late_share
hour                             
17       229  8637.58        0.19
18       200  7678.88        0.51
19       241  8618.59        0.46
20       223  8551.11        0.29
21       218  8096.59        0.26
22       108  3777.78        0.25
```

Step 4. Restaurant and hour together. Small groups give unreliable shares, so keep only the slots with at least 20 orders in the month, then save the restaurant table for the owners:

```python
slots = delivered.groupby(["restaurant", "hour"], as_index=False).agg(
    orders=("order_id", "count"),
    late_share=("late", "mean"),
)
busy = slots[slots["orders"] >= 20]
print(busy.sort_values("late_share", ascending=False).head(5).round(2))
by_rest.to_csv("data/revenue_by_restaurant.csv")
```

Output:

```
      restaurant  hour  orders  late_share
1   Curry Corner    18      38        0.82
2   Curry Corner    19      38        0.79
13   Noodle Nook    18      43        0.69
3   Curry Corner    20      44        0.61
17   Noodle Nook    22      24        0.54
```

Things to notice:

- Pita Palace earns the most with fewer orders than Slice Society, because its average order is almost $7 larger. Order count and revenue rank the restaurants differently.
- Curry Corner is late on 60% of its deliveries over the month, and on about 4 of every 5 orders between 6 and 8 PM. The Week 4 numbers for one week (Part B exercise, "CampusBite delivery stats with NumPy") pointed the same way, and now there are 210 orders behind it.
- The 6 and 7 PM hours are late about half the time, while 5 PM is late less than one time in five. The hour 22 row is smaller because the app stops taking orders at 10:30.
- `late` is 1.0, 0.0 or `NaN`, so its group mean is the share of late orders among those with a known delivery time. Nine delivered orders have no delivery time (Week 5, Part C exercise, Step 4 and the Challenge). They count toward revenue but not toward the late share.
- `index=True` is the default for `to_csv`, which is what we want here: the restaurant names are the index of `by_rest`.

### Challenge

A delivery that is late for Slice Society may be normal for Curry Corner. Use `transform("mean")` on `minutes` grouped by restaurant to add a `rest_avg` column to `delivered` (call `.copy()` on `delivered` first, as in Week 5 Part B, "Renaming, dropping and assign"). Add `vs_avg`, the difference between each order's minutes and its restaurant's average, and list the orders that took 20 or more minutes longer than their own restaurant's average. How many are there, and which restaurants do they come from?

---

# Part B: Combining Tables

## Data in more than one table

Real data rarely arrives in one table. A new batch of rows comes in a second file with the same columns, or the details you need live in a separate table linked by an ID. pandas has two tools for this:

- `pd.concat` stacks tables that have the same columns, one under the other.
- `merge` joins tables side by side by matching the values of a key column.

## Stacking rows with concat

Three students from `students` and two transfer students arrive in separate tables with the same columns:

```python
fall = students[["name", "major", "gpa"]].head(3)
transfers = pd.DataFrame({"name": ["Ivy", "Jae"], "major": ["Math", "Physics"], "gpa": [3.6, 3.1]})

pd.concat([fall, transfers])
```

Output:

```
  name    major  gpa
0  Ana       CS  3.7
1  Ben     Math  3.2
2   Cy       CS  3.9
0  Ivy     Math  3.6
1  Jae  Physics  3.1
```

`concat` takes a list, so any number of tables can be stacked at once. Each table kept its own index, and now 0 and 1 appear twice. `ignore_index=True` numbers the result from 0 again:

```python
pd.concat([fall, transfers], ignore_index=True)
```

Output:

```
  name    major  gpa
0  Ana       CS  3.7
1  Ben     Math  3.2
2   Cy       CS  3.9
3  Ivy     Math  3.6
4  Jae  Physics  3.1
```

Columns are matched by name, not by position. A column missing from one table is filled with `NaN` for its rows:

```python
late_add = pd.DataFrame({"name": ["Kim"], "major": ["CS"], "credits": [12]})
pd.concat([transfers, late_add], ignore_index=True)
```

Output:

```
  name    major  gpa  credits
0  Ivy     Math  3.6      NaN
1  Jae  Physics  3.1      NaN
2  Kim       CS  NaN     12.0
```

A new column full of `NaN` after a concat usually means a column name was spelled differently in one file. Check `columns` before stacking.

Once tables are stacked, you can no longer tell where each row came from. Add a label column first with `assign` (Week 5, Part B, "Renaming, dropping and assign"):

```python
pd.concat([fall.assign(term="fall"), transfers.assign(term="spring")], ignore_index=True)
```

Output:

```
  name    major  gpa    term
0  Ana       CS  3.7    fall
1  Ben     Math  3.2    fall
2   Cy       CS  3.9    fall
3  Ivy     Math  3.6  spring
4  Jae  Physics  3.1  spring
```

## Joining tables with merge

A second table describes each major. It has a major the students table does not have (Physics), and it is missing one the students table has (Data Science):

```python
majors = pd.DataFrame({
    "major": ["CS", "Math", "Stats", "Physics"],
    "department": ["Computer Science", "Mathematics", "Statistics", "Physics"],
    "building": ["Pearce", "Pearce", "Pearce", "Brooks"],
})
s = students[["name", "major", "gpa"]]
s.merge(majors, on="major")
```

Output:

```
  name  major  gpa        department building
0  Ana     CS  3.7  Computer Science   Pearce
1  Ben   Math  3.2       Mathematics   Pearce
2   Cy     CS  3.9  Computer Science   Pearce
3   Di  Stats  3.5        Statistics   Pearce
4  Eli   Math  2.8       Mathematics   Pearce
5  Fay     CS  2.6  Computer Science   Pearce
6  Gus  Stats  3.4        Statistics   Pearce
```

For each student, `merge` found the row of `majors` with the same `major` and copied its columns across. The department is stored once in `majors` but appears on every matching student. This is the same idea as looking up a key in a dictionary (Week 2, Part C), done for a whole column at once.

Hal is gone. By default `merge` does an inner join: it keeps only rows whose key appears in both tables, and "Data Science" is not in `majors`.

## Join types

The `how` argument decides what happens to rows without a match:

| how | Keeps | Unmatched columns |
|---|---|---|
| `"inner"` (default) | Keys found in both tables | None |
| `"left"` | Every row of the left table | `NaN` in the right table's columns |
| `"right"` | Every row of the right table | `NaN` in the left table's columns |
| `"outer"` | Every row of both tables | `NaN` on whichever side is missing |

When you are adding details to a main table, a left join is almost always what you want, because it never loses rows of the main table:

```python
s.merge(majors, on="major", how="left")
```

Output:

```
  name         major  gpa        department building
0  Ana            CS  3.7  Computer Science   Pearce
1  Ben          Math  3.2       Mathematics   Pearce
2   Cy            CS  3.9  Computer Science   Pearce
3   Di         Stats  3.5        Statistics   Pearce
4  Eli          Math  2.8       Mathematics   Pearce
5  Fay            CS  2.6  Computer Science   Pearce
6  Gus         Stats  3.4        Statistics   Pearce
7  Hal  Data Science  NaN               NaN      NaN
```

An outer join with `indicator=True` adds a `_merge` column that says where each row was found. It is the quickest way to see what did not match on either side:

```python
s.merge(majors, on="major", how="outer", indicator=True)
```

Output:

```
  name         major  gpa        department building      _merge
0  Ana            CS  3.7  Computer Science   Pearce        both
1   Cy            CS  3.9  Computer Science   Pearce        both
2  Fay            CS  2.6  Computer Science   Pearce        both
3  Hal  Data Science  NaN               NaN      NaN   left_only
4  Ben          Math  3.2       Mathematics   Pearce        both
5  Eli          Math  2.8       Mathematics   Pearce        both
6  NaN       Physics  NaN           Physics   Brooks  right_only
7   Di         Stats  3.5        Statistics   Pearce        both
8  Gus         Stats  3.4        Statistics   Pearce        both
```

Hal has no department (`left_only`) and Physics has no students (`right_only`). An outer join sorts the result by the key.

## Keys with different names

When the key column has a different name in each table, use `left_on` and `right_on`. Both columns are kept in the result:

```python
advisors = pd.DataFrame({"dept": ["CS", "CS", "Math"], "advisor": ["Dr. Lee", "Dr. Ortiz", "Dr. Kim"]})
s.merge(advisors, left_on="major", right_on="dept", how="left")
```

Output:

```
   name         major  gpa  dept    advisor
0   Ana            CS  3.7    CS    Dr. Lee
1   Ana            CS  3.7    CS  Dr. Ortiz
2   Ben          Math  3.2  Math    Dr. Kim
3    Cy            CS  3.9    CS    Dr. Lee
4    Cy            CS  3.9    CS  Dr. Ortiz
5    Di         Stats  3.5   NaN        NaN
6   Eli          Math  2.8  Math    Dr. Kim
7   Fay            CS  2.6    CS    Dr. Lee
8   Fay            CS  2.6    CS  Dr. Ortiz
9   Gus         Stats  3.4   NaN        NaN
10  Hal  Data Science  NaN   NaN        NaN
```

Drop the extra key afterwards with `drop(columns="dept")`.

## Duplicate keys and validate

The result above has 11 rows, not 8. CS has two advisors, so every CS student matched twice and appears twice. Each match produces a row: a key that appears twice on the right doubles the matching rows on the left.

Sometimes that is what you want (one row per student and advisor pair). Often it is an accident, caused by a duplicate row in a lookup table, and it silently inflates every sum computed afterwards. Always compare the row count before and after a merge, and state what you expect with `validate`:

```python
s.merge(advisors, left_on="major", right_on="dept", validate="many_to_one")
```

Output:

```
MergeError: Merge keys are not unique in right dataset; not a many-to-one merge
```

`"many_to_one"` means many rows on the left may share a key, but each key appears at most once on the right. That is the normal shape when adding details from a lookup table, and if the lookup table has a duplicate, the merge stops with an error instead of quietly multiplying rows. The other options are `"one_to_one"`, `"one_to_many"` and `"many_to_many"`. Checking `is_unique` on the key column (Week 5, Part C, "Duplicates") before the merge catches the same problem.

## Overlapping column names

If both tables have a column with the same name that is not the key, pandas keeps both and adds `_x` and `_y`. `suffixes` gives them clearer names:

```python
grades = pd.DataFrame({"name": ["Ana", "Ben", "Cy"], "gpa": [3.8, 3.2, 3.9]})
s.merge(grades, on="name", suffixes=("_old", "_new"))
```

Output:

```
  name major  gpa_old  gpa_new
0  Ana    CS      3.7      3.8
1  Ben  Math      3.2      3.2
2   Cy    CS      3.9      3.9
```

## Exercise: joining CampusBite lookup tables

The February orders store only IDs for customers and couriers, and only names for restaurants. The owners keep the details in three small tables: what CampusBite charges each restaurant, where each customer lives, and what each courier rides. Joining them to the orders answers questions the orders alone cannot.

Download `restaurants.csv`, `customers.csv` and `couriers.csv` from this week's course materials and put them in `campusbite/data/`. Continue in `week06_campusbite.ipynb`, using the `orders` table from Step 1 of the Part A exercise, "CampusBite revenue by restaurant and hour".

Step 1. Load the three tables and check that each key is unique, so that every merge can be many to one:

```python
restaurants = pd.read_csv("data/restaurants.csv")
customers = pd.read_csv("data/customers.csv")
couriers = pd.read_csv("data/couriers.csv")

for name, table, key in [("restaurants", restaurants, "name"),
                         ("customers", customers, "customer_id"),
                         ("couriers", couriers, "courier_id")]:
    print(f"{name:12} {table.shape}  unique key: {table[key].is_unique}")
print(restaurants)
```

Output:

```
restaurants  (6, 4)  unique key: True
customers    (48, 4)  unique key: True
couriers     (9, 4)  unique key: True
            name        cuisine  commission_pct        street
0    Pita Palace  Mediterranean              15       Main St
1    Noodle Nook          Asian              18    Mission St
2  Slice Society          Pizza              12       Main St
3   Curry Corner         Indian              15  Bluegrass Rd
4     Green Bowl         Salads              20    Mission St
5     Taco Tribe        Mexican              15       Main St
```

Step 2. Add the restaurant details. The key is `restaurant` in the orders and `name` in the lookup table. `commission_pct` is the share of each subtotal that CampusBite keeps, so it tells us what each cuisine actually earns the company:

```python
full = orders.merge(restaurants, left_on="restaurant", right_on="name",
                    how="left", validate="many_to_one").drop(columns="name")
print(full.shape, full["cuisine"].isna().sum())

full["commission"] = (full["subtotal"] * full["commission_pct"] / 100).round(2)
delivered = full[full["status"] == "delivered"]
earned = delivered.groupby(["cuisine", "commission_pct"], as_index=False)["commission"].sum()
print(earned.sort_values("commission", ascending=False))
print(f"CampusBite commission: ${delivered['commission'].sum():,.2f}")
```

Output:

```
(1308, 19) 0
         cuisine  commission_pct  commission
0          Asian              18     1214.29
2  Mediterranean              15     1184.53
4         Salads              20      902.98
3          Pizza              12      886.24
1         Indian              15      751.71
CampusBite commission: $4,939.75
```

Step 3. Add where each customer lives and what each courier rides, then compare delivery times. Selecting only the columns we need before merging keeps `full` from filling up with names and dates:

```python
full = full.merge(customers[["customer_id", "housing"]], on="customer_id",
                  how="left", validate="many_to_one")
full = full.merge(couriers[["courier_id", "vehicle"]], on="courier_id",
                  how="left", validate="many_to_one")
delivered = full[full["status"] == "delivered"]

for col in ["housing", "vehicle"]:
    print(delivered.groupby(col).agg(orders=("order_id", "count"),
                                     avg_minutes=("minutes", "mean"),
                                     late_share=("late", "mean")).round(2))
```

Output:

```
            orders  avg_minutes  late_share
housing                                    
off campus     476        38.99        0.45
on campus      743        33.92        0.25
         orders  avg_minutes  late_share
vehicle                                 
bike        430        35.43        0.32
car         472        35.89        0.33
scooter     317        36.57        0.34
```

Step 4. Check what did not match, then save. An outer merge of the restaurant table with the restaurant names that appear in the orders shows any restaurant with no orders, and any order whose restaurant is missing from the lookup table:

```python
names_in_orders = orders[["restaurant"]].drop_duplicates()
check = restaurants.merge(names_in_orders, left_on="name", right_on="restaurant",
                          how="outer", indicator=True)
print(check[["name", "restaurant", "_merge"]])
full.to_csv("data/orders_feb_full.csv", index=False)
```

Output:

```
            name     restaurant     _merge
0   Curry Corner   Curry Corner       both
1     Green Bowl     Green Bowl       both
2    Noodle Nook    Noodle Nook       both
3    Pita Palace    Pita Palace       both
4  Slice Society  Slice Society       both
5     Taco Tribe            NaN  left_only
```

Things to notice:

- Every merge kept 1,308 rows. With `validate="many_to_one"` and a left join, a merge can only add columns, never rows, so revenue and counts from Part A still hold.
- Asian food brings in the most commission even though Pita Palace has the highest revenue, because Noodle Nook pays 18% and Pita Palace 15%. Revenue and earnings are different questions.
- Off campus customers wait five minutes longer on average and are late almost twice as often. The vehicle makes almost no difference. Joining the lookup tables told us which explanation to drop.
- The 89 cancelled orders have no `courier_id`, so their `vehicle` is `NaN` after the left join. An inner join would have dropped them, and with them the cancelled revenue from Week 5 (Part A exercise, "Finding problem orders at CampusBite").
- Taco Tribe is in the restaurant table but had no February orders. The owners confirmed it joins the app in March. Without the outer merge, nobody would have noticed it.

### Challenge

Build a report with one row per courier from `couriers.csv`: the number of deliveries each one made in February and their average minutes. Group `delivered` by `courier_id`, then merge the result onto `couriers` with a left join, so that every courier appears even with no deliveries. Use `fillna` (Week 5, Part C, "Missing values: drop or fill") to show 0 deliveries where there were none. Which courier has no February deliveries, and does their `hired` date explain it?

---

# Part C: Reshaping Data

## Long and wide

The same data can be laid out in two shapes. A long table has one row per measurement:

```python
scores = pd.DataFrame({
    "name": ["Ana", "Ana", "Ana", "Ben", "Ben", "Ben", "Cy", "Cy"],
    "exam": ["quiz1", "quiz2", "midterm", "quiz1", "quiz2", "midterm", "quiz1", "midterm"],
    "score": [88, 92, 85, 75, 80, 78, 95, 91],
})
```

A wide table has one row per student and one column per exam:

```
exam  quiz1  quiz2  midterm
name                       
Ana    88.0   92.0     85.0
Ben    75.0   80.0     78.0
Cy     95.0    NaN     91.0
```

Neither shape is better. Long tables are easier to filter, group and store, and adding a new exam just adds rows. Wide tables are easier for people to read and compare, and they are what a spreadsheet or report usually shows. Most of the work happens in long form, and the last step turns the answer wide.

## pivot: long to wide

`pivot` takes three arguments: the column whose values become the rows (`index`), the column whose values become the new column names (`columns`), and the column that fills the cells (`values`):

```python
wide = scores.pivot(index="name", columns="exam", values="score")
print(wide)
```

Output:

```
exam  midterm  quiz1  quiz2
name                       
Ana      85.0   88.0   92.0
Ben      78.0   75.0   80.0
Cy       91.0   95.0    NaN
```

Cy never took quiz 2, so that cell is `NaN`, and the column became float. The new columns are sorted alphabetically. Selecting them in a list puts them in a sensible order:

```python
wide = wide[["quiz1", "quiz2", "midterm"]]
wide.mean().round(1)     # quiz1 86.0, quiz2 86.0, midterm 84.7
```

In wide form, a statistic per exam is one call, because each exam is a column.

## melt: wide to long

`melt` is the reverse. `id_vars` lists the columns that identify a row and stay as they are. Every other column is turned into two columns: one holding the old column name and one holding the value:

```python
long = wide.reset_index().melt(id_vars="name", var_name="exam", value_name="score")
print(long)
```

Output:

```
  name     exam  score
0  Ana    quiz1   88.0
1  Ben    quiz1   75.0
2   Cy    quiz1   95.0
3  Ana    quiz2   92.0
4  Ben    quiz2   80.0
5   Cy    quiz2    NaN
6  Ana  midterm   85.0
7  Ben  midterm   78.0
8   Cy  midterm   91.0
```

`reset_index()` was needed first because `name` was the index of `wide`, and `melt` works on columns. The empty cell came back as a row with `NaN`. `dropna()` removes it, giving back the eight original measurements. You will meet wide files often: a spreadsheet with one column per month is a common example, and `melt` is how it becomes a table you can group.

## pivot_table: pivot with a summary

`pivot` requires each index and column pair to appear only once. If Ana has two quiz 1 scores, it fails:

```
ValueError: Index contains duplicate entries, cannot reshape
```

`pivot_table` handles this by combining the duplicates with `aggfunc` (the mean by default). That makes it a groupby on two columns, laid out as a grid:

```python
students.pivot_table(index="major", columns="year", values="credits",
                     aggfunc="sum", fill_value=0, margins=True)
```

Output:

```
year           1   2   3   4  All
major                            
CS             0  15  14  16   45
Data Science  15   0   0   0   15
Math           0   9  12   0   21
Stats         15   0   0  12   27
All           30  24  26  28  108
```

- `aggfunc` takes the same names as `agg`: `"sum"`, `"mean"`, `"count"`, `"median"` and so on.
- `fill_value=0` fills combinations that never appear. Use it only when "none" really means zero, as it does for a sum of credits. For a mean, an empty cell should stay `NaN`.
- `margins=True` adds an `All` row and column with the totals over each row and column.

## crosstab: counting combinations

`pd.crosstab` counts how often each pair of values appears. It takes two Series rather than column names:

```python
pd.crosstab(students["major"], students["year"])
```

Output:

```
year          1  2  3  4
major                   
CS            0  1  1  1
Data Science  1  0  0  0
Math          0  1  1  0
Stats         1  0  0  1
```

`normalize="index"` turns each row into shares that add up to 1, which answers questions like "what share of each major is in year 3 or above?":

```python
pd.crosstab(students["major"], students["year"] >= 3, normalize="index").round(2)
```

Output:

```
year          False  True 
major                     
CS             0.33   0.67
Data Science   1.00   0.00
Math           0.50   0.50
Stats          0.50   0.50
```

## unstack and reindex

A groupby on two columns gives a Series with a two-level index, as in Part A, "Grouping by more than one column". `unstack()` moves the inner level into columns, which gives the same grid as `pivot_table`:

```python
students.groupby(["major", "year"])["credits"].sum().unstack()
```

Output:

```
year             1     2     3     4
major                               
CS             NaN  15.0  14.0  16.0
Data Science  15.0   NaN   NaN   NaN
Math           NaN   9.0  12.0   NaN
Stats         15.0   NaN   NaN  12.0
```

`stack()` goes the other way, from columns back into the index.

Rows and columns of a pivot come out sorted. That is wrong for labels with a natural order, such as day names or months. `reindex` puts the rows in the order you give, and `reindex(columns=[...])` does the same for columns. A label that is not in the table becomes a row of `NaN`, which also shows a gap you might otherwise miss.

## Exercise: weekly patterns at CampusBite

The owners want to plan courier shifts. They need to know how many orders to expect on each night of the week at each hour, and when lateness peaks, in a grid they can read at a glance.

Continue in `week06_campusbite.ipynb`, using the `full` table from Step 3 of the Part B exercise, "Joining CampusBite lookup tables".

Step 1. Add the day of the week (Week 5, Part B, "Dates and times") and count delivered orders for each day and hour:

```python
full["day"] = full["placed_at"].dt.day_name()
delivered = full[full["status"] == "delivered"]

counts = delivered.pivot_table(index="day", columns="hour", values="order_id", aggfunc="count")
print(counts)
```

Output:

```
hour       17  18  19  20  21  22
day                              
Friday     36  32  35  39  30   9
Monday     26  29  24  28  29  22
Saturday   47  35  40  31  27  17
Sunday     36  34  45  39  33  16
Thursday   31  26  28  20  31  14
Tuesday    27  23  35  30  28  22
Wednesday  26  21  34  36  40   8
```

Step 2. The days are in alphabetical order, and the counts are for the whole month. February 2027 starts on a Monday and has 28 days, so every day of the week appears exactly four times. Put the days in order and divide by 4 to get the orders to expect on one night:

```python
days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
per_night = (counts.reindex(days) / 4).round(1)
print(per_night)
```

Output:

```
hour         17   18    19   20    21   22
day                                       
Monday      6.5  7.2   6.0  7.0   7.2  5.5
Tuesday     6.8  5.8   8.8  7.5   7.0  5.5
Wednesday   6.5  5.2   8.5  9.0  10.0  2.0
Thursday    7.8  6.5   7.0  5.0   7.8  3.5
Friday      9.0  8.0   8.8  9.8   7.5  2.2
Saturday   11.8  8.8  10.0  7.8   6.8  4.2
Sunday      9.0  8.5  11.2  9.8   8.2  4.0
```

Step 3. The same grid for the late share, with `margins=True` to see each day and each hour overall:

```python
late_grid = delivered.pivot_table(index="day", columns="hour", values="late",
                                  aggfunc="mean", margins=True, margins_name="All")
print(late_grid.reindex(days + ["All"]).round(2))
```

Output:

```
hour         17    18    19    20    21    22   All
day                                                
Monday     0.12  0.62  0.25  0.25  0.24  0.23  0.29
Tuesday    0.19  0.55  0.66  0.27  0.36  0.14  0.37
Wednesday  0.16  0.48  0.50  0.28  0.23  0.62  0.34
Thursday   0.29  0.48  0.43  0.20  0.16  0.14  0.30
Friday     0.14  0.53  0.35  0.33  0.24  0.44  0.32
Saturday   0.13  0.53  0.35  0.35  0.26  0.18  0.30
Sunday     0.28  0.41  0.58  0.28  0.36  0.31  0.38
All        0.19  0.51  0.46  0.29  0.26  0.25  0.33
```

Step 4. To rank the 42 day and hour slots, melt the grid back to long form and sort it. Save the grid for the owners:

```python
slot_list = per_night.reset_index().melt(id_vars="day", var_name="hour", value_name="orders_per_night")
print(slot_list.sort_values("orders_per_night", ascending=False).head(5))
per_night.to_csv("data/orders_per_night.csv")
```

Output:

```
          day hour  orders_per_night
5    Saturday   17              11.8
20     Sunday   19              11.2
19   Saturday   19              10.0
30  Wednesday   21              10.0
25     Friday   20               9.8
```

Things to notice:

- The busiest slot of the week is Saturday at 5 PM with about 12 orders, while a Monday hour rarely passes 7. A fixed number of couriers every night would be too many on Mondays and too few on weekends.
- The `All` row matches Step 3 of the Part A exercise: 0.51 at 6 PM and 0.46 at 7 PM. A pivot table is a groupby laid out as a grid, so the margins must agree with the one-column groupby.
- Each cell of the late grid rests on only 8 to 47 orders, so a single cell like Wednesday at 10 PM (8 orders in the month, 0.62) can swing a lot. Read the margins first, and trust a single cell only when its count from Step 1 is large.
- `per_night` is wide because people read it. `slot_list` is long because sorting and filtering are easier that way. The same numbers moved between the two shapes twice in four steps.
- `fill_value` was not used. Every day and hour pair had orders, and for a late share an empty cell should stay `NaN`, not become 0.

### Challenge

Build a grid of average revenue per night with one row per restaurant and one column per day of the week, in Monday to Sunday order, using `pivot_table` with `aggfunc="sum"` on `total` divided by 4. Then use `idxmax(axis=1)`, which gives the column name of the largest value in each row, to find each restaurant's best night, and `idxmin(axis=1)` for its quietest. Write one sentence for the owners in a Markdown cell about which restaurant's quietest night stands out.

---

## Reference
- [Pandas Tutorial](https://www.w3schools.com/python/pandas/default.asp)
- [How to calculate summary statistics](https://pandas.pydata.org/docs/getting_started/intro_tutorials/06_calculate_statistics.html)
- [How to reshape the layout of tables](https://pandas.pydata.org/docs/getting_started/intro_tutorials/07_reshape_table_layout.html)
- [How to combine data from multiple tables](https://pandas.pydata.org/docs/getting_started/intro_tutorials/08_combine_dataframes.html)
- [Group by: split-apply-combine](https://pandas.pydata.org/docs/user_guide/groupby.html)
- [Merge, join, concatenate and compare](https://pandas.pydata.org/docs/user_guide/merging.html)
- [Reshaping and pivot tables](https://pandas.pydata.org/docs/user_guide/reshaping.html)
- [pandas.DataFrame.merge](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html)
