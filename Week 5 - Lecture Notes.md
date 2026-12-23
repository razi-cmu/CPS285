# CPS 285 Programming for Data Science
## Week 5: Filtering, New Columns and Data Cleaning

This week has three parts. Part A is about choosing the columns and rows you need from a DataFrame, which is how most questions about a dataset begin. Part B shows how to add new columns computed from the ones you have: arithmetic, labels, text pieces and dates. Part C is about data cleaning: finding and fixing missing values, duplicates, inconsistent text, wrong types and bad timestamps before any of the numbers can be trusted.

---

# Part A: Selecting and Filtering

## A table to work with

All the examples in this part use one small table of students. It extends the `students` table from Week 4 (Part C, "DataFrames") with a year, an email and a student whose GPA is not known yet.

```python
import pandas as pd

students = pd.DataFrame({
    "name": ["Ana", "Ben", "Cy", "Di", "Eli", "Fay", "Gus", "Hal"],
    "major": ["CS", "Math", "CS", "Stats", "Math", "CS", "Stats", "Data Science"],
    "year": [2, 3, 4, 1, 2, 3, 4, 1],
    "gpa": [3.7, 3.2, 3.9, 3.5, 2.8, 2.6, 3.4, None],
    "credits": [15, 12, 16, 15, 9, 14, 12, 15],
    "email": ["ana@cmich.edu", "ben@gmail.com", "cy@cmich.edu", "di@cmich.edu",
              "eli@yahoo.com", "fay@cmich.edu", "gus@cmich.edu", "hal@cmich.edu"],
})
print(students)
```

Output:

```
  name         major  year  gpa  credits          email
0  Ana            CS     2  3.7       15  ana@cmich.edu
1  Ben          Math     3  3.2       12  ben@gmail.com
2   Cy            CS     4  3.9       16   cy@cmich.edu
3   Di         Stats     1  3.5       15   di@cmich.edu
4  Eli          Math     2  2.8        9  eli@yahoo.com
5  Fay            CS     3  2.6       14  fay@cmich.edu
6  Gus         Stats     4  3.4       12  gus@cmich.edu
7  Hal  Data Science     1  NaN       15  hal@cmich.edu
```

`None` in a number column became `NaN`, exactly as missing keys did in Week 4.

## Choosing columns

Selecting columns by name was already covered in Week 4: one name gives a Series, a list of names gives a DataFrame. 

```python
students.drop(columns=["email"])                   # every column except email
students.select_dtypes("number").columns.tolist()  # ['year', 'gpa', 'credits']
```

`drop` is handy when you want almost everything. `select_dtypes` picks columns by type, which is useful before computing statistics.

None of these change `students` itself. They return a new DataFrame, and you keep it by assigning it to a name.

## Filtering rows with a condition

Filtering in pandas uses the boolean masks. A comparison on a column gives a Series of True and False, and putting it inside square brackets keeps the True rows:

```python
mask = students["gpa"] >= 3.5
mask.tolist()        # [True, False, True, True, False, False, False, False]

students[mask]
```

Output:

```
  name  major  year  gpa  credits          email
0  Ana     CS     2  3.7       15  ana@cmich.edu
2   Cy     CS     4  3.9       16   cy@cmich.edu
3   Di  Stats     1  3.5       15   di@cmich.edu
```

Usually the mask is written straight inside the brackets: `students[students["gpa"] >= 3.5]`. The index labels 0, 2 and 3 are kept from the original table, so each row can be traced back.

Hal's `NaN` is not greater than, less than or equal to anything, so every comparison on it gives False. A missing value quietly drops out of every filter.

## Combining conditions

Conditions combine with `&`, `|` and `~`, with parentheses around each one, just as with NumPy arrays:

```python
students[(students["major"] == "CS") & (students["year"] >= 3)]
```

Output:

```
  name major  year  gpa  credits          email
2   Cy    CS     4  3.9       16   cy@cmich.edu
5  Fay    CS     3  2.6       14  fay@cmich.edu
```

```python
students[(students["gpa"] < 3.0) | (students["credits"] < 12)]
```

Output:

```
  name major  year  gpa  credits          email
4  Eli  Math     2  2.8        9  eli@yahoo.com
5  Fay    CS     3  2.6       14  fay@cmich.edu
```

Forgetting the parentheses is the most common error here. `&` binds more tightly than `==`, so without them Python tries to compute `"CS" & students["year"]` and fails.

## isin and between

Two shortcuts replace long chains of `|` and `&`:

```python
students[students["major"].isin(["Math", "Stats"])]
students[students["gpa"].between(3.0, 3.5)]
```

Output of the second line, with only two columns shown:

```
  name  gpa
1  Ben  3.2
3   Di  3.5
6  Gus  3.4
```

`isin` keeps rows whose value is in a list. `between` includes both ends by default, so 3.5 counts.

## Filtering text

String methods for a whole column live behind `.str`. They are applied to every value at once:

```python
students[students["email"].str.endswith("@cmich.edu")].shape    # (6, 6)
students[~students["email"].str.contains("cmich")][["name", "email"]]
```

Output of the second line:

```
  name          email
1  Ben  ben@gmail.com
4  Eli  eli@yahoo.com
```

`str.contains` takes `case=False` to ignore upper and lower case. If the column has missing values, add `na=False` so they count as no match instead of breaking the mask.

## Filtering on missing values

`isna` and `notna` give masks for missing and present values:

```python
students[students["gpa"].isna()]      # Hal's row
students["gpa"].notna().sum()         # 7 students have a GPA
```

Checking for missing values on purpose is better than letting them drop out of a comparison by accident.

## Rows and columns together with loc

`loc` also accepts a mask for the rows, with the columns after the comma:

```python
students.loc[students["year"] == 4, ["name", "gpa"]]
```

Output:

```
  name  gpa
2   Cy  3.9
6  Gus  3.4
```

This is the clearest way to say "these rows, these columns" in one step.

## query

`query` writes the same filters as a string, which some people find easier to read. Column names are used directly, and `and`, `or` and `not` are allowed inside the string. A Python variable is marked with `@`:

```python
students.query("major == 'CS' and gpa > 3.5")

cutoff = 3.4
students.query("gpa >= @cutoff")[["name", "gpa"]]
```

Output of the last line:

```
  name  gpa
0  Ana  3.7
2   Cy  3.9
3   Di  3.5
6  Gus  3.4
```

Use whichever style is clearer for the filter at hand. Masks are more common in code you will read online, so it is worth being comfortable with both.

## Counting, sorting and resetting

A filter is usually followed by a count, a share or a sort:

```python
(students["gpa"] >= 3.5).sum()     # 3 students
(students["gpa"] >= 3.5).mean()    # 0.375, Hal counts as False

students[students["major"] == "CS"].sort_values("gpa", ascending=False)[["name", "gpa"]]
```

Output of the last line:

```
  name  gpa
2   Cy  3.9
0  Ana  3.7
5  Fay  2.6
```

The share is 3 of 8, not 3 of 7, because Hal's missing GPA counted as not 3.5 or more. Decide whether that is what you mean.

After filtering, the index has gaps. `reset_index(drop=True)` numbers the rows 0, 1, 2 again and throws the old labels away. Keep the old labels when you still need to trace rows back to the original table.

## Exercise: finding problem orders at CampusBite

The owners have read last week's numbers and want lists they can act on: which orders were cancelled, which were late, and which late orders a manager should look into first.

Create `week05_campusbite.ipynb` in the `campusbite` folder. This exercise starts from `data/orders_flat.json`, which you saved in Step 4 of the Week 4 Part A exercise, "Reading the CampusBite app feed". `DELIVERY_PROMISE_MIN` comes from `campusbite_utils.py` (Week 3, Part C exercise, "Loading CampusBite orders from a file").

Step 1. Load the flat orders straight into a DataFrame. Week 4 (Part C, "One row per nested record") noted that `pd.read_json` reads a flat list of records directly:

```python
import pandas as pd
from campusbite_utils import DELIVERY_PROMISE_MIN

flat = pd.read_json("data/orders_flat.json")
print(flat.shape)
print(flat[["order_id", "date", "status", "restaurant", "total", "minutes"]].head(3))
```

Output:

```
(316, 11)
   order_id       date     status     restaurant  total  minutes
0      4001 2027-02-01  delivered  Slice Society  24.93     22.0
1      4002 2027-02-01  delivered    Pita Palace  43.82     32.0
2      4003 2027-02-01  delivered  Slice Society  43.54     33.0
```

Step 2. Cancelled orders:

```python
cancelled = flat[flat["status"] == "cancelled"]
print(f"Cancelled: {len(cancelled)} orders, ${cancelled['total'].sum():,.2f} not collected")
print(cancelled["restaurant"].value_counts())
```

Output:

```
Cancelled: 21 orders, $824.17 not collected
restaurant
Pita Palace      7
Noodle Nook      7
Curry Corner     5
Slice Society    2
Name: count, dtype: int64
```

Step 3. Late orders. Filter the delivered orders first, then filter again on minutes:

```python
delivered = flat[flat["status"] == "delivered"]
late = delivered[delivered["minutes"] > DELIVERY_PROMISE_MIN]
print(f"Late: {len(late)} of {len(delivered)} ({len(late) / len(delivered):.0%})")
print(f"Off campus share: late {late['off_campus'].mean():.0%}, all delivered {delivered['off_campus'].mean():.0%}")

cols = ["order_id", "date", "restaurant", "customer", "minutes"]
print(late.sort_values("minutes", ascending=False).loc[:, cols].head(5))
```

Output:

```
Late: 85 of 295 (29%)
Off campus share: late 60%, all delivered 44%
     order_id       date    restaurant customer  minutes
179      4180 2027-02-05  Curry Corner    Grace     65.0
140      4141 2027-02-04   Pita Palace     Ravi     56.0
14       4015 2027-02-01  Curry Corner      Zoe     55.0
53       4054 2027-02-02   Noodle Nook    Grace     55.0
52       4053 2027-02-02  Curry Corner    Arjun     54.0
```

Step 4. A watch list for the manager: off campus orders from the two slowest restaurants that took 50 minutes or more. Save it so the owners can open it in a spreadsheet:

```python
watch = flat[flat["restaurant"].isin(["Curry Corner", "Noodle Nook"])
             & flat["off_campus"]
             & (flat["minutes"] >= 50)]
print(watch[cols])
watch[cols].to_csv("data/watch_list.csv", index=False)
```

Output:

```
     order_id       date    restaurant customer  minutes
12       4013 2027-02-01   Noodle Nook    Diego     53.0
14       4015 2027-02-01  Curry Corner      Zoe     55.0
52       4053 2027-02-02  Curry Corner    Arjun     54.0
53       4054 2027-02-02   Noodle Nook    Grace     55.0
138      4139 2027-02-04   Noodle Nook    Aisha     51.0
152      4153 2027-02-04   Noodle Nook      Zoe     51.0
179      4180 2027-02-05  Curry Corner    Grace     65.0
```

Things to notice:

- The numbers match Week 4 (Part B exercise, "CampusBite delivery stats with NumPy"): 85 late orders out of 295. The filters did in one line each what took a list comprehension and separate arrays last week.
- `off_campus` is already a True or False column, so it works as a mask on its own with no comparison.
- Off campus customers get 44% of deliveries but 60% of the late ones. A filter followed by a share is often enough to spot a pattern like this.
- `pd.read_json` turned the `date` column into real dates (`datetime64`) because of its name. The other columns kept the types they had in the JSON file.
- The cancelled orders still have a `total` because `flatten_order` priced every order. That is the money CampusBite did not collect.

### Challenge

Some customers keep getting late food. Use `value_counts` on the `customer` column of `late` to find everyone with five or more late orders. `value_counts` returns a Series, so you can filter it with a mask like any other. Then use `isin` to select all the delivered orders of those customers and print, for each of them, how many orders they had and what share was late.

---

# Part B: Creating New Columns

## Adding a column

Assigning to a new column name adds it to the table. This part continues with the `students` table from Part A.

```python
students["points"] = students["gpa"] * students["credits"]
students["extra"] = students["credits"] - 15
students[["name", "gpa", "credits", "points", "extra"]]
```

Output:

```
  name  gpa  credits  points  extra
0  Ana  3.7       15    55.5      0
1  Ben  3.2       12    38.4     -3
2   Cy  3.9       16    62.4      1
3   Di  3.5       15    52.5      0
4  Eli  2.8        9    25.2     -6
5  Fay  2.6       14    36.4     -1
6  Gus  3.4       12    40.8     -3
7  Hal  NaN       15     NaN      0
```

Assigning to an existing name replaces that column instead. Arithmetic with `NaN` gives `NaN`, so Hal has no points.

## Columns from conditions

A comparison stored as a column gives a True or False flag. For two labels, `np.where` from Week 4 (Part B, "Indexing, slicing and boolean masks") works on a Series too:

```python
import numpy as np

students["full_time"] = students["credits"] >= 12
students["standing"] = np.where(students["gpa"] >= 3.0, "good", "watch")
students[["name", "gpa", "full_time", "standing"]]
```

Output:

```
  name  gpa  full_time standing
0  Ana  3.7       True     good
1  Ben  3.2       True     good
2   Cy  3.9       True     good
3   Di  3.5       True     good
4  Eli  2.8      False    watch
5  Fay  2.6       True    watch
6  Gus  3.4       True     good
7  Hal  NaN       True    watch
```

Hal is on the watch list only because his GPA is missing, the same comparison trap as in Part A. When a column has missing values, check what the condition does with them.

## Bins with pd.cut

For three or more labels based on ranges, `pd.cut` is cleaner than nested `np.where` calls. `bins` gives the edges and `labels` names each range. Each range includes its right edge:

```python
students["band"] = pd.cut(students["gpa"], bins=[0, 3.0, 3.5, 4.0],
                          labels=["low", "middle", "high"])
students["band"].value_counts(dropna=False)
```

Output:

```
band
middle    3
low       2
high      2
NaN       1
Name: count, dtype: int64
```

Di's 3.5 falls in "middle" because the range (3.0, 3.5] includes 3.5. A missing value stays missing instead of getting a wrong label. Use `np.inf` as the last edge when there is no upper limit.

## Mapping values with map

`map` with a dictionary translates codes into names, one value at a time:

```python
year_names = {1: "first year", 2: "sophomore", 3: "junior", 4: "senior"}
students["level"] = students["year"].map(year_names)
students[["name", "year", "level"]].head(3)
```

Output:

```
  name  year      level
0  Ana     2  sophomore
1  Ben     3     junior
2   Cy     4     senior
```

Any value that is not a key in the dictionary becomes `NaN`, which makes gaps in the mapping easy to find.

## Columns from text

The `.str` methods from Part A also build new columns. `str.split` gives a list in each cell, and `.str[0]` picks an element from each list:

```python
students["user"] = students["email"].str.split("@").str[0]
students["domain"] = students["email"].str.split("@").str[1]
students["code"] = students["major"].str[:3].str.upper()
students[["email", "user", "domain", "code"]].head(3)
```

Output:

```
           email user     domain code
0  ana@cmich.edu  ana  cmich.edu   CS
1  ben@gmail.com  ben  gmail.com  MAT
2   cy@cmich.edu   cy  cmich.edu   CS
```

This is `split` and slicing from Week 2 (Part B, "split and join"), applied to the whole column without a loop.

## Your own functions with apply

When no vectorized tool fits, `apply` calls a function of yours on every value in a column:

```python
def letter(gpa):
    if pd.isna(gpa):
        return "none"
    if gpa >= 3.7:
        return "A"
    if gpa >= 3.0:
        return "B"
    return "C"

students["letter"] = students["gpa"].apply(letter)
```

With `axis=1`, `apply` on a DataFrame passes one whole row at a time, so the function can use several columns. A `lambda` from Week 2 (Part A, "Small anonymous functions: lambda") keeps it short:

```python
students["load"] = students.apply(
    lambda r: r["credits"] / 15 if r["year"] < 4 else r["credits"] / 12, axis=1).round(2)
```

`apply` is a Python loop underneath, so it is much slower than vectorized code on large tables. Reach for it when you need a function you already have, or logic too awkward to vectorize.

## Dates and times

Timestamps read from files are text. `pd.to_datetime` turns them into real dates, and then they can be subtracted and taken apart:

```python
sessions = pd.DataFrame({
    "student": ["Ana", "Ben", "Cy"],
    "start": ["2027-01-12 09:00", "2027-01-12 13:30", "2027-01-13 10:15"],
    "end": ["2027-01-12 10:20", "2027-01-12 15:05", "2027-01-13 10:50"],
})
sessions["start"] = pd.to_datetime(sessions["start"])
sessions["end"] = pd.to_datetime(sessions["end"])

sessions["minutes"] = (sessions["end"] - sessions["start"]).dt.total_seconds() / 60
sessions["hour"] = sessions["start"].dt.hour
sessions["day"] = sessions["start"].dt.day_name()
sessions[["student", "start", "minutes", "hour", "day"]]
```

Output:

```
  student               start  minutes  hour        day
0     Ana 2027-01-12 09:00:00     80.0     9    Tuesday
1     Ben 2027-01-12 13:30:00     95.0    13    Tuesday
2      Cy 2027-01-13 10:15:00     35.0    10  Wednesday
```

Subtracting two dates gives a duration (a `Timedelta`), printed as `0 days 01:20:00`. `.dt.total_seconds()` turns it into a number. The `.dt` accessor works like `.str`, but for dates: `.dt.hour`, `.dt.day_name()`, `.dt.month` and `.dt.date` are common.

## Renaming, dropping and assign

```python
students = students.rename(columns={"gpa": "GPA", "credits": "credit_hours"})
students = students.drop(columns=["points", "code", "load"])
```

`rename` takes a dictionary from old names to new ones. Both return a new table, so assign the result back.

`assign` adds several columns in one call and returns a new table, leaving the original alone:

```python
small = pd.DataFrame({"name": ["Ana", "Ben"], "gpa": [3.7, 3.2], "credits": [15, 12]})
small.assign(points=small["gpa"] * small["credits"], full_time=small["credits"] >= 12)
```

Output:

```
  name  gpa  credits  points  full_time
0  Ana  3.7       15    55.5       True
1  Ben  3.2       12    38.4       True
```

## Adding columns to a filtered table

A filtered table can get new columns like any other:

```python
cs = students[students["major"] == "CS"].copy()
cs["honors"] = cs["GPA"] >= 3.5
```

`.copy()` makes it clear that `cs` is a separate table and that `students` will not change. In pandas 3 a filtered table already behaves this way. With pandas 2, leaving out `.copy()` here shows a `SettingWithCopyWarning`, so the habit is worth keeping.

## Exercise: adding CampusBite columns

In Week 4, `flatten_order` computed the total and delivery minutes one order at a time in a loop. The owners now want those columns built inside a DataFrame straight from the app feed, plus the hour, the day and a delivery label for every order.

Continue in `week05_campusbite.ipynb`. This exercise reads `data/orders.json` from the Week 4 Part A exercise, "Reading the CampusBite app feed", and uses `order_total` and `DELIVERY_PROMISE_MIN` from `campusbite_utils.py` (Week 3, Part C exercise, "Loading CampusBite orders from a file").

Step 1. Build the table with `json_normalize`, as in Step 1 of the Week 4 Part C exercise, "CampusBite tables with pandas". Keep only the columns we need and give the nested ones short names:

```python
import json
import numpy as np
from campusbite_utils import order_total, DELIVERY_PROMISE_MIN

with open("data/orders.json", encoding="utf-8") as f:
    orders = json.load(f)["orders"]

keep = ["order_id", "placed_at", "delivered_at", "status", "restaurant.name",
        "items", "payment.delivery_fee", "payment.tip_percent"]
df = pd.json_normalize(orders)[keep]
df = df.rename(columns={"restaurant.name": "restaurant",
                        "payment.delivery_fee": "delivery_fee",
                        "payment.tip_percent": "tip_percent"})
print(df.shape)
```

Output:

```
(316, 8)
```

Step 2. Money columns. The subtotal comes from the `items` list in each row, so it needs `apply`. The tip is plain arithmetic. For the total, reuse `order_total` row by row so the rules stay in one place:

```python
def items_subtotal(items):
    """Add up price times quantity for one order's item list."""
    return round(sum([item["price"] * item["qty"] for item in items]), 2)

df["subtotal"] = df["items"].apply(items_subtotal)
df["tip"] = (df["subtotal"] * df["tip_percent"] / 100).round(2)
df["total"] = df.apply(lambda r: order_total(r["subtotal"], r["delivery_fee"], r["tip_percent"]), axis=1)
print(df[["order_id", "subtotal", "tip_percent", "tip", "total"]].head(3))
```

Output:

```
   order_id  subtotal  tip_percent   tip  total
0      4001      16.9           15  2.53  24.93
1      4002      28.5           25  7.12  43.82
2      4003      31.5           18  5.67  43.54
```

Check the totals against last week's loop. `flat` is the table you loaded in Step 1 of the Part A exercise, "Finding problem orders at CampusBite", and both tables are in the same order:

```python
(df["total"] == flat["total"]).all()    # True
```

Step 3. Time columns:

```python
df["placed_at"] = pd.to_datetime(df["placed_at"])
df["delivered_at"] = pd.to_datetime(df["delivered_at"])
df["minutes"] = ((df["delivered_at"] - df["placed_at"]).dt.total_seconds() / 60).round(1)
df["hour"] = df["placed_at"].dt.hour
df["day"] = df["placed_at"].dt.day_name()
print(df[["order_id", "placed_at", "minutes", "hour", "day"]].head(3))
```

Output:

```
   order_id           placed_at  minutes  hour     day
0      4001 2027-02-01 17:00:23     22.3    17  Monday
1      4002 2027-02-01 17:22:28     32.3    17  Monday
2      4003 2027-02-01 17:32:47     32.7    17  Monday
```

Step 4. Label every delivery against the promise with `pd.cut`, using the same three labels as `delivery_status` (Week 2, Part A exercise, "CampusBite pricing functions"):

```python
df["delivery"] = pd.cut(df["minutes"],
                        bins=[0, DELIVERY_PROMISE_MIN, DELIVERY_PROMISE_MIN + 15, np.inf],
                        labels=["on time", "late", "very late"])
print(df["delivery"].value_counts(dropna=False))
print(df.loc[df["delivery"] == "very late", ["order_id", "restaurant", "day", "hour", "minutes"]])
```

Output:

```
delivery
on time      207
late          85
NaN           21
very late      3
Name: count, dtype: int64
     order_id    restaurant       day  hour  minutes
53       4054   Noodle Nook   Tuesday    19     55.7
140      4141   Pita Palace  Thursday    19     56.7
179      4180  Curry Corner    Friday    18     64.7
```

Things to notice:

- The 21 cancelled orders have no `delivered_at`, so `to_datetime` gave `NaT` (not a time), the minutes are `NaN` and the label is `NaN`. Nothing crashed and nothing was mislabeled.
- Week 4 counted 210 on-time orders, and this table counts 207. `flatten_order` cut the timestamps to `"HH:MM"`, while this version keeps the seconds. Three orders took 40.2 or 40.3 minutes, which is on time to the minute but late to the second. Small choices like this change the numbers, so write them down.
- `apply` was used only where it was needed: once for a list inside each cell, and once to reuse a function we already trust. Everything else is vectorized.
- `bins` was built from `DELIVERY_PROMISE_MIN`, so if the owners change the promise in `campusbite_utils.py`, the labels follow.

### Challenge

The owners suspect the dinner rush is the problem. Add a `rush` column that is True when `hour` is 18 or 19 (`between` from Part A works on any Series). Then, for delivered orders only, compare the share of late deliveries inside and outside the rush using two masks. Write one sentence for the owners in a Markdown cell.

---

# Part C: Data Cleaning

## Why cleaning comes first

Real data is messy. People type names in different ways, apps send the same record twice, some fields are skipped, and a software update can change a date format halfway through a month. Every one of these problems quietly changes a total, a count or an average.

Cleaning is not a single command. It is a routine: look at the data, find each problem, decide what the right fix is, apply it, and check the result. The decisions matter as much as the code, so write them down next to it.

The examples use a messy version of the students table, the kind you might get from a form:

```python
raw = pd.DataFrame({
    "name": ["Ana", "Ben", "Cy", "Ben", "Di", "Eli", "Fay"],
    "major": ["CS", " math", "cs", " math", "Stats ", "MATH", "Computer Science"],
    "gpa": ["3.7", "3.2", "3.9", "3.2", "n/a", "2.8", None],
    "credits": [15, 12, None, 12, 15, 9, 14],
    "enrolled": ["2025-08-25", "2024-08-26", "2023-08-28", "2024-08-26",
                 "2026-08-24", "25/08/2025", "2024-08-26"],
})
```

## Finding the problems

Start with the tools from Week 4 (Part C, "Inspecting a DataFrame") and add a count of missing values per column:

```python
raw.info()
raw.isna().sum()
raw["major"].value_counts()
```

Output of `info()` (header lines removed) and `value_counts()`:

```
 #   Column    Non-Null Count  Dtype  
---  ------    --------------  -----  
 0   name      7 non-null      str    
 1   major     7 non-null      str    
 2   gpa       6 non-null      str    
 3   credits   6 non-null      float64
 4   enrolled  7 non-null      str    

major
 math               2
CS                  1
cs                  1
Stats               1
MATH                1
Computer Science    1
Name: count, dtype: int64
```

That is already a list of problems. `gpa` is text because of "n/a". `credits` is a float because one value is missing. Three majors are written five different ways, and "Stats " has a space at the end you cannot see. `enrolled` is text.

## Duplicates

`duplicated` marks every row that is an exact copy of an earlier one. `drop_duplicates` removes them:

```python
raw.duplicated().sum()                              # 1, Ben's second row
students = raw.drop_duplicates().copy()
students.shape                                      # (6, 5)
```

`subset` checks only some columns, and `keep` says which copy survives (`"first"`, `"last"` or `False` for none). `raw.drop_duplicates(subset=["name"], keep="last")` keeps one row per name, the latest. Be careful with `subset`: two different people can share a name, while an ID should be unique. `df["id"].is_unique` checks that in one call.

## Missing values: drop or fill

There are two choices for a missing value, and which is right depends on what it means.

```python
raw.dropna().shape                  # (5, 5), any missing value drops the row
raw.dropna(subset=["gpa"]).shape    # (6, 5), only rows with no GPA
```

`fillna` puts a value in each gap. Here the missing credits get the median of the others:

```python
students["credits"] = students["credits"].fillna(students["credits"].median()).astype(int)
```

Cy's credits became 14, the median of the others, and the column could become `int` once nothing was missing. Common choices are 0 when missing really means none, the median for a typical value, or a label such as "unknown" for text. Dropping is safest when a row cannot be used without the value. Each choice changes the averages in a different way, so say which one you made.

## Cleaning text

Inconsistent text is fixed with the `.str` methods. Chaining them works like chaining string methods in Week 2 (Part B, "Chaining methods"):

```python
students["major"] = students["major"].str.strip().str.upper()
students["major"].tolist()
# ['CS', 'MATH', 'CS', 'STATS', 'MATH', 'COMPUTER SCIENCE']
```

`strip` removes the invisible spaces and `upper` makes "cs" and "CS" the same. Some values are different words for the same thing, so `replace` with a dictionary maps them:

```python
students["major"] = students["major"].replace({"COMPUTER SCIENCE": "CS"})
students["major"].value_counts()
```

Output:

```
major
CS       3
MATH     2
STATS    1
Name: count, dtype: int64
```

`str.lower()`, `str.title()` and `str.replace("old", "new")` are the other common fixes.

## Fixing types

`astype` converts a column when every value can be converted. When some cannot, `pd.to_numeric` with `errors="coerce"` turns the bad ones into `NaN` instead of failing:

```python
students["gpa"] = pd.to_numeric(students["gpa"], errors="coerce")
students["gpa"].tolist()    # [3.7, 3.2, 3.9, nan, 2.8, nan]
```

Di's "n/a" became `NaN`, and the column is now `float64`, ready for math. This is the pandas version of the `try` and `except` around `float()` in Week 3 (Part C, "try and except"), for a whole column at once.

## Fixing dates

`pd.to_datetime` needs every value in one format. A single odd value stops it:

```python
pd.to_datetime(students["enrolled"])
# ValueError: time data "25/08/2025" doesn't match format "%Y-%m-%d"
```

Giving the expected `format` and `errors="coerce"` turns anything that does not match into `NaT`:

```python
students["enrolled"] = pd.to_datetime(students["enrolled"], format="%Y-%m-%d", errors="coerce")
```

The format codes are the usual ones: `%Y` four-digit year, `%m` month, `%d` day, `%H` hour (24 hour clock), `%I` hour (12 hour clock), `%M` minute, `%S` second and `%p` AM or PM. If the odd values follow a second format you know, parse them with that format too and fill the gaps, as the exercise below does.

## Impossible values

A value can have the right type and still be wrong. A GPA of 4.8 or -1.0 is a number, but not a possible one:

```python
scores = pd.DataFrame({"name": ["Ana", "Ben", "Cy", "Di"], "gpa": [3.7, 4.8, -1.0, 3.1]})
bad = ~scores["gpa"].between(0, 4)
scores.loc[bad, "gpa"] = np.nan
```

`loc` with a mask on the left of `=` changes only those cells. Setting an impossible value to missing keeps the rest of the row, which is usually better than deleting it.

## Checking the result

End a cleaning step with checks that fail loudly if something is wrong. `assert` from Week 3 (Part A, "Edge cases and testing with assert") works on pandas results:

```python
assert students["major"].isin(["CS", "MATH", "STATS"]).all()
assert not students.duplicated().any()
```

Then save the clean table to a new file. Never overwrite the raw data: if a cleaning decision turns out to be wrong, you want to be able to start again.

## Exercise: cleaning a month of CampusBite orders

The owners have exported all of February from the app's admin dashboard to `orders_feb.csv`. It is the biggest file so far, and nobody has checked it. Before anyone reports on the month, we will find its problems, fix them and save a clean copy.

Download `orders_feb.csv` from this week's course materials and put it in `campusbite/data/`. Continue in `week05_campusbite.ipynb`. Its first lines look like this:

```
order_id,placed_at,delivered_at,status,customer_id,courier_id,restaurant,subtotal,delivery_fee,tip_percent,payment_method,rating
5001,2027-02-01 17:13:30,2027-02-01 17:30:33,delivered,C023,K01,Pita Palace,30.75,3.99,20,apple_pay,4
5002,2027-02-01 17:27:03,2027-02-01 17:56:56,delivered,C034,K06,Slice Society,22.90,1.99,20,card,
```

Step 1. Load and look for problems:

```python
raw = pd.read_csv("data/orders_feb.csv")
print(raw.shape)
print(raw.isna().sum())
print("Duplicate rows:", raw.duplicated().sum())
print(raw["restaurant"].unique())
```

Output:

```
(1331, 12)
order_id             0
placed_at            0
delivered_at        95
status               0
customer_id          0
courier_id          91
restaurant           0
subtotal             0
delivery_fee         0
tip_percent         55
payment_method       0
rating            1017
dtype: int64
Duplicate rows: 23
<StringArray>
[   'Pita Palace',  'Slice Society',    'Noodle Nook',   ' Pita Palace',
     'Green Bowl',   'Curry Corner',    'PITA PALACE',  'Curry Corner ',
   'Pita Palace ',  'SLICE SOCIETY',     'green bowl', ' Slice Society',
  ' Curry Corner',    'noodle nook',     'GREEN BOWL',    'NOODLE NOOK',
   ' Noodle Nook',   'curry corner',   'Noodle Nook ',    'pita palace',
 'Slice Society ',    'Green Bowl ',    ' Green Bowl']
Length: 23, dtype: str
```

Missing delivery times, couriers and ratings are expected: cancelled orders have no delivery, and most customers do not rate. The rest are real problems. The app sent 23 orders twice, five restaurants appear under 23 spellings, and 55 orders have no tip.

Step 2. Remove the duplicates, fix the names and fill the tips. The owners confirmed that an empty tip means the customer skipped the tip screen, so the right value is 0, not the median:

```python
orders = raw.drop_duplicates().copy()
orders["restaurant"] = orders["restaurant"].str.strip().str.title()
orders["tip_percent"] = orders["tip_percent"].fillna(0).astype(int)

print(orders.shape, orders["order_id"].is_unique)
print(orders["restaurant"].value_counts())
```

Output:

```
(1308, 12) True
restaurant
Slice Society    329
Pita Palace      306
Noodle Nook      278
Curry Corner     225
Green Bowl       170
Name: count, dtype: int64
```

`str.strip().str.title()` does for a whole column what `clean_item_name` did for one string in the Week 2 Part B exercise, "Cleaning CampusBite text".

Step 3. Parse the timestamps. Any `placed_at` that does not match the app's format becomes `NaT`, so we can see it:

```python
placed = pd.to_datetime(orders["placed_at"], format="%Y-%m-%d %H:%M:%S", errors="coerce")
print(orders.loc[placed.isna(), ["order_id", "placed_at"]])
```

Output:

```
      order_id            placed_at
41        5042  02/01/2027 10:25 PM
49        5050  02/02/2027 05:52 PM
63        5063  02/02/2027 07:31 PM
547       5537  02/12/2027 08:27 PM
659       5647  02/14/2027 09:53 PM
1231      6210  02/27/2027 05:27 PM
```

Six orders came from an older version of the app that wrote US style dates. They are not wrong, just different, so parse them with their own format and fill the gaps:

```python
old_app = pd.to_datetime(orders["placed_at"], format="%m/%d/%Y %I:%M %p", errors="coerce")
orders["placed_at"] = placed.fillna(old_app)
orders["delivered_at"] = pd.to_datetime(orders["delivered_at"], format="%Y-%m-%d %H:%M:%S")
print(orders[["placed_at", "delivered_at"]].isna().sum())
```

Output:

```
placed_at        0
delivered_at    93
dtype: int64
```

Step 4. Compute delivery minutes, look for impossible values, then save:

```python
orders["minutes"] = (orders["delivered_at"] - orders["placed_at"]).dt.total_seconds() / 60
bad = orders["minutes"] < 0
print(orders.loc[bad, ["order_id", "placed_at", "delivered_at", "minutes"]])

orders.loc[bad, ["delivered_at", "minutes"]] = None
print(orders["minutes"].describe().round(1))
orders.to_csv("data/orders_feb_clean.csv", index=False)
```

Output:

```
      order_id           placed_at        delivered_at  minutes
47        5048 2027-02-02 17:34:55 2027-02-02 16:45:55    -49.0
94        5094 2027-02-03 17:40:33 2027-02-03 17:37:33     -3.0
213       5211 2027-02-05 21:00:49 2027-02-05 20:45:49    -15.0
722       5709 2027-02-16 18:06:43 2027-02-16 17:22:43    -44.0
1127      6106 2027-02-24 21:42:16 2027-02-24 21:13:16    -29.0
count    1210.0
mean       35.9
std         9.6
min        13.7
25%        29.0
50%        35.8
75%        42.2
max        71.3
Name: minutes, dtype: float64
```

Things to notice:

- 1,331 rows became 1,308 orders, and no order was thrown away for a fixable problem. Removing exact duplicates was safe because `is_unique` confirmed one row per `order_id` afterwards.
- Five deliveries finished before they started. The orders are real, so the rows stay, but their delivery times are set to missing. Left in, they would have pulled the average delivery time down.
- Filling tips with 0 lowers the average tip, and filling with the median would have raised it. The owners' answer about what an empty tip means decided it, not the code.
- `delivered_at` was parsed without `errors="coerce"`. Every value matched, so it was safe, and if one had not, the error would have told us.
- `raw` was never changed, and the clean table went to a new file. If a decision turns out to be wrong, rerun from Step 1.

### Challenge

The `status` column should agree with the other columns. Write masks that find delivered orders with no `courier_id`, cancelled orders that do have a `courier_id` or `delivered_at`, and delivered orders with no `delivered_at`. Count each group and print the order IDs. In a Markdown cell, say which group is explained by your own Step 4 and which ones the owners should ask the app team about.

---

## Reference
- [Pandas Tutorial](https://www.w3schools.com/python/pandas/default.asp)
- [Pandas: Cleaning Data](https://www.w3schools.com/python/pandas/pandas_cleaning.asp)
- [How do I select a subset of a DataFrame?](https://pandas.pydata.org/docs/getting_started/intro_tutorials/03_subset_data.html)
- [How to create new columns derived from existing columns](https://pandas.pydata.org/docs/getting_started/intro_tutorials/05_add_columns.html)
- [How to manipulate textual data](https://pandas.pydata.org/docs/getting_started/intro_tutorials/10_text_data.html)
- [How to handle time series data with ease](https://pandas.pydata.org/docs/getting_started/intro_tutorials/09_timeseries.html)
- [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
- [pandas.to_datetime](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)
- [Python strftime format codes](https://docs.python.org/3/library/datetime.html#format-codes)
