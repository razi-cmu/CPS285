# CPS 285 Programming for Data Science
## Week 4: JSON, NumPy and pandas

This week has three parts. Part A is about JSON, the format most apps and web services use to send data, and about what it means for data to have no fixed schema. Part B introduces NumPy, the library that makes numerical work in Python fast. Part C introduces pandas, the main table library for data science.

---

# Part A: JSON and Schema-Free Data

## What JSON is

JSON (JavaScript Object Notation) is a text format for structured data. It started in web browsers, but today almost every web service, phone app and NoSQL database speaks it. When an app asks a server for your order history, the answer comes back as JSON.

```json
{
  "name": "Ana",
  "major": "Data Science",
  "gpa": 3.7,
  "courses": ["CPS 285", "STA 382"],
  "advisor": null,
  "full_time": true
}
```

If that looks familiar, it should. A JSON object is written almost exactly like a Python dictionary, and a JSON array like a list. The differences are small but strict:

- Keys and strings must use double quotes. Single quotes are not valid JSON.
- `true`, `false` and `null` are lowercase.
- No trailing comma after the last item.
- No comments.

## JSON types and Python types

| JSON | Python |
|---|---|
| object `{...}` | `dict` |
| array `[...]` | `list` |
| string `"text"` | `str` |
| number `42`, `3.7` | `int`, `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

JSON has no tuples, sets or dates. A tuple is written as an array, a set cannot be written at all, and dates travel as strings such as `"2027-02-01T18:42:10"`.

## Converting between text and Python

The standard library `json` module does the conversion. `json.loads` reads a JSON string into Python objects, and `json.dumps` writes Python objects out as a JSON string. The `s` stands for string.

```python
import json

text = '{"name": "Ana", "major": "Data Science", "gpa": 3.7, "courses": ["CPS 285", "STA 382"], "advisor": null, "full_time": true}'
student = json.loads(text)

type(student)                              # <class 'dict'>
student["courses"][0]                      # 'CPS 285'
student["advisor"], student["full_time"]   # (None, True)
```

Going the other way:

```python
record = {"id": 7, "tags": ("new", "vip"), "score": None, "active": True}
print(json.dumps(record))
```

Output:

```
{"id": 7, "tags": ["new", "vip"], "score": null, "active": true}
```

The tuple became an array, `None` became `null` and `True` became `true`. Add `indent=2` to `dumps` to get the readable, indented layout shown at the top of this section.

## JSON files

`json.dump` and `json.load` (without the `s`) write to and read from an open file. They use the same `with open(...)` pattern as text files in Week 3 (Part C, "Opening files").

```python
course = {"code": "CPS 285", "credits": 3,
          "instructor": {"name": "Dr. Lee", "office": "PE 210"},
          "students": [{"name": "Ana", "gpa": 3.7}, {"name": "Ben", "gpa": 3.2}]}

with open("course.json", "w", encoding="utf-8") as f:
    json.dump(course, f, indent=2)

with open("course.json", encoding="utf-8") as f:
    loaded = json.load(f)

loaded == course    # True
```

Unlike a CSV file, nothing was lost on the round trip. The numbers are still numbers and the nested dictionary and list are still nested.

## Walking nested data

Nested JSON is read the same way as the nested course dictionary in Week 2 (Part C, "Nesting: records as dictionaries"): one step at a time, from left to right.

```python
loaded["instructor"]["office"]            # 'PE 210'
loaded["students"][1]["name"]             # 'Ben'
[s["gpa"] for s in loaded["students"]]    # [3.7, 3.2]
```

When a path is long or unfamiliar, print the object with `json.dumps(obj, indent=2)` first and read the structure before writing the access code. Most mistakes come from guessing whether a level is a dictionary or a list.

## Schema-free data

A CSV file has a schema: a header row that every line follows. JSON documents do not have to. Two records in the same file can have different keys, and a key can hold a string in one record and a nested object in another. This is what "schema-free" or "flexible schema" means.

```python
people = [
    {"name": "Ana", "email": "ana@school.edu"},
    {"name": "Ben", "phone": "555-0101"},
    {"name": "Cy", "email": "cy@school.edu", "phone": "555-0199",
     "socials": {"github": "cyc"}},
]
```

This flexibility is why apps like JSON. A new feature can add a field without changing every old record. The cost lands on whoever analyzes the data: you can no longer assume a key exists.

`person["email"]` raises `KeyError` for Ben. `dict.get` returns a default instead:

```python
for p in people:
    print(p["name"], p.get("email", "no email"), p.get("socials", {}).get("github"))
```

Output:

```
Ana ana@school.edu None
Ben no email None
Cy cy@school.edu cyc
```

The last call shows a useful trick. `p.get("socials", {})` returns an empty dictionary when the key is missing, so the second `.get` still has something to call on.

Before analyzing schema-free data, survey it. Counting how often each key appears is the dictionary counting pattern from Week 2 (Part C, "Counting with a dictionary"):

```python
key_counts = {}
for p in people:
    for key in p:
        key_counts[key] = key_counts.get(key, 0) + 1

print(key_counts)    # {'name': 3, 'email': 2, 'phone': 2, 'socials': 1}
```

A key that appears in every record is safe to index directly. Anything else needs `.get` or an `in` check.

## JSON from web APIs

A web API is a URL that returns data instead of a web page. The popular `requests` package fetches it, and its `.json()` method does the same job as `json.loads` on the response text:

```python
import requests

response = requests.get("https://api.example.com/v1/orders?date=2027-02-01")
data = response.json()    # the same dicts and lists as json.loads
```

Many APIs return a wrapper object with some information about the request and the records inside a list, such as `{"count": 316, "orders": [...]}`. Look at the top level keys first.

## When JSON goes wrong

Invalid JSON raises `json.JSONDecodeError`, a kind of `ValueError`. The message gives the line and column of the problem.

```python
for bad in ["{'name': 'Ana'}", '{"name": "Ana",}', '{"gpa": 3.7']:
    try:
        json.loads(bad)
    except json.JSONDecodeError as e:
        print(f"{bad!r}: {e}")
```

Output:

```
"{'name': 'Ana'}": Expecting property name enclosed in double quotes: line 1 column 2 (char 1)
'{"name": "Ana",}': Illegal trailing comma before end of object: line 1 column 15 (char 14)
'{"gpa": 3.7': Expecting ',' delimiter: line 1 column 12 (char 11)
```

Writing can fail too. `json.dumps({"tags": {"new", "vip"}})` raises `TypeError: Object of type set is not JSON serializable`. Convert sets to lists, and dates to strings, before saving.

## Exercise: reading the CampusBite app feed

CampusBite's app now has an API, and the owners have exported one week of orders from it to `orders.json`. Unlike last week's CSV, each order is a nested document: the customer, restaurant, items, payment and courier are all objects inside it, and some keys only appear on some orders. We will load the feed, survey its keys and flatten each order into a simple record.

Download `orders.json` from this week's course materials and put it in `campusbite/data/`, next to the `orders.csv` file from Week 3. Create `week04_campusbite.ipynb` in the `campusbite` folder. This week's notebook imports from `campusbite_utils.py`, the module you created in the Week 3 Part C exercise, "Loading CampusBite orders from a file" (Step 1). It must sit in the same `campusbite` folder as the notebook.

Step 1. Load and look:

```python
import json
from campusbite_utils import order_total, parse_time

with open("data/orders.json", encoding="utf-8") as f:
    feed = json.load(f)

print(list(feed.keys()))
print(feed["count"], len(feed["orders"]))

orders = feed["orders"]
print(json.dumps(orders[0], indent=2))
```

Output (first order shortened):

```
['source', 'exported_at', 'count', 'orders']
316 316
{
  "order_id": 4001,
  "placed_at": "2027-02-01T17:00:23",
  "delivered_at": "2027-02-01T17:22:40",
  "status": "delivered",
  "customer": {
    "id": "C008",
    "name": "Mei",
    "dorm": "Birch Hall"
  },
  "restaurant": {
    "id": "R03",
    "name": "Slice Society",
    "cuisine": "Pizza"
  },
  "items": [
    {
      "name": "Cheese Slice",
      "price": 3.95,
      "qty": 2
    },
    ...
  ],
  "payment": {
    "method": "card",
    "delivery_fee": 1.99,
    "tip_percent": 15
  },
  "courier": {
    "id": "K01",
    "name": "Leo",
    "vehicle": "bike"
  },
  "rating": 5
}
```

Step 2. Survey the keys:

```python
key_counts = {}
for order in orders:
    for key in order:
        key_counts[key] = key_counts.get(key, 0) + 1

for key, count in key_counts.items():
    print(f"{key:<13}{count}")
```

Output:

```
order_id     316
placed_at    316
delivered_at 316
status       316
customer     316
restaurant   316
items        316
payment      316
courier      295
rating       64
promo_code   35
note         24
```

Eight keys are in every order. `courier` is missing from the 21 cancelled orders, only 64 customers left a rating, and promo codes and notes are rare. Customers are not uniform either: open a few orders and you will see that students in a residence hall have a `dorm` key, while off campus customers have an `address` object instead.

Step 3. Flatten each order. `flatten_order` keeps only the fields the owners asked about and computes the subtotal, total and delivery minutes. The placed and delivered times are full timestamps, so slicing characters 11 to 16 gives the `"HH:MM"` part that `parse_time` expects.

```python
def flatten_order(order):
    """Turn one nested app order into a flat dict with the fields the owners use."""
    customer = order["customer"]
    pay = order["payment"]
    subtotal = sum([item["price"] * item["qty"] for item in order["items"]])
    row = {
        "order_id": order["order_id"],
        "date": order["placed_at"][:10],
        "status": order["status"],
        "restaurant": order["restaurant"]["name"],
        "customer": customer["name"],
        "off_campus": "address" in customer,
        "n_items": sum([item["qty"] for item in order["items"]]),
        "subtotal": round(subtotal, 2),
        "total": order_total(subtotal, pay["delivery_fee"], pay["tip_percent"]),
        "rating": order.get("rating"),
        "minutes": None,
    }
    if order["delivered_at"] is not None:
        placed = parse_time(order["placed_at"][11:16])
        delivered = parse_time(order["delivered_at"][11:16])
        row["minutes"] = delivered - placed
    return row


rows = [flatten_order(o) for o in orders]
print(rows[0])
print(rows[1])
```

Output:

```
{'order_id': 4001, 'date': '2027-02-01', 'status': 'delivered', 'restaurant': 'Slice Society', 'customer': 'Mei', 'off_campus': False, 'n_items': 4, 'subtotal': 16.9, 'total': 24.93, 'rating': 5, 'minutes': 22}
{'order_id': 4002, 'date': '2027-02-01', 'status': 'delivered', 'restaurant': 'Pita Palace', 'customer': 'Ethan', 'off_campus': True, 'n_items': 5, 'subtotal': 28.5, 'total': 43.82, 'rating': None, 'minutes': 32}
```

Step 4. Save the flat records so the next exercise can start from them:

```python
with open("data/orders_flat.json", "w", encoding="utf-8") as f:
    json.dump(rows, f, indent=2)
```

Things to notice:

- Every key used with square brackets is one the survey showed in all 316 orders. `rating` is not, so it uses `.get`, which gives `None` (saved as `null`).
- `"address" in customer` turns the two customer shapes into one True or False field.
- `delivered_at` is in every order, but it is `null` for cancelled ones. A key that exists with a `null` value and a key that is missing are different situations, and the code handles each one separately.
- No order runs past midnight in this export, so subtracting minutes since midnight is safe here.

### Challenge

Some items carry an `options` list, such as `["extra spicy"]`. Count how often each option was requested across the whole week and print the three most common, with their counts. Remember that most items have no `options` key at all.

---

# Part B: NumPy

## Why NumPy

A Python list can hold anything: numbers, strings, other lists. That flexibility has a price. Each value is a separate Python object, and a loop over a million of them runs one slow Python step at a time.

NumPy (Numerical Python) stores numbers in an array: one block of memory where every value has the same type. Operations on the whole array run in compiled C code. Almost every data library in Python, pandas included, is built on top of it.

The timing approach from Week 3 (Part B, "Measuring time") shows the difference:

```python
import numpy as np
import time

values = list(range(1_000_000))
arr = np.arange(1_000_000)

start = time.perf_counter()
doubled = [v * 2 for v in values]
print(f"list:  {(time.perf_counter() - start) * 1000:.1f} ms")

start = time.perf_counter()
doubled_arr = arr * 2
print(f"array: {(time.perf_counter() - start) * 1000:.1f} ms")
```

On one laptop this printed about 40 ms for the list and 3 ms for the array. `import numpy as np` is the convention everyone uses.

## Creating arrays

```python
a = np.array([12, 25, 31, 47, 58])
a.dtype, a.shape, a.ndim    # (dtype('int64'), (5,), 1)

np.array([1, 2.5, 3])       # array([1. , 2.5, 3. ])
np.array([1, "2", 3])       # array(['1', '2', '3'], dtype='<U21')
```

An array has one type for all its values, its `dtype`. Mixing ints and floats makes everything a float. Mixing in a single string makes everything a string, and arithmetic stops working, so check the `dtype` when an array comes from messy data.

Arrays can also be generated:

| Function | Result |
|---|---|
| `np.arange(0, 10, 2)` | `[0 2 4 6 8]` |
| `np.linspace(0, 1, 5)` | `[0. 0.25 0.5 0.75 1.]` |
| `np.zeros(3)` | `[0. 0. 0.]` |
| `np.ones((2, 3))` | a 2 by 3 array of ones |

`arange` works like `range` but returns an array. `linspace` gives a fixed number of evenly spaced values, end point included.

## Vectorized arithmetic

Arithmetic on arrays happens element by element, with no loop:

```python
prices = np.array([4.50, 12.50, 9.80, 3.20])
qty = np.array([3, 1, 2, 4])

prices * qty                     # array([13.5, 12.5, 19.6, 12.8])
(prices * qty).sum().round(2)    # 58.4
np.round(prices * 1.06, 2)       # array([ 4.77, 13.25, 10.39,  3.39])
```

This style is called vectorization. Two arrays of the same length combine position by position, and a single number is applied to every element, which NumPy calls broadcasting.

Compare that with a list, where `*` means repetition: `[4.50, 12.50] * 2` is `[4.5, 12.5, 4.5, 12.5]`.

## Indexing, slicing and boolean masks

Indexing and slicing work like lists:

```python
temps = np.array([18, 21, 25, 30, 27, 22, 16])
temps[0], temps[-1]    # (18, 16)
temps[2:5]             # array([25, 30, 27])
```

The new idea is the boolean mask. A comparison gives an array of True and False, and using that array as an index keeps only the True positions:

```python
hot = temps > 24
hot                  # array([False, False,  True,  True,  True, False, False])
temps[hot]           # array([25, 30, 27])
hot.sum()            # 3, because True counts as 1
hot.mean()           # 0.428..., the share of hot days
```

Conditions combine with `&` (and), `|` (or) and `~` (not). Each condition needs its own parentheses:

```python
temps[(temps > 20) & (temps < 28)]    # array([21, 25, 27, 22])
```

Python's `and` and `or` do not work here. They expect a single True or False, not an array of them.

`np.where(condition, a, b)` picks from `a` where the condition is True and from `b` elsewhere:

```python
np.where(temps > 24, "hot", "mild")
# array(['mild', 'mild', 'hot', 'hot', 'hot', 'mild', 'mild'], dtype='<U4')
```

## Aggregations

```python
scores = np.array([72, 85, 91, 64, 88, 79, 95, 70])
```

| Call | Result | Meaning |
|---|---|---|
| `scores.sum()` | 644 | Total |
| `scores.mean()` | 80.5 | Average |
| `np.median(scores)` | 82.0 | Middle value |
| `scores.std()` | 10.33 | Standard deviation, the typical distance from the mean |
| `scores.min()`, `scores.max()` | 64, 95 | Smallest and largest |
| `scores.argmax()` | 6 | Position of the largest |
| `np.percentile(scores, [25, 50, 75])` | `[71.5 82. 88.75]` | Values below which 25, 50 and 75 percent fall |

The mean and the median tell different stories when a few values are extreme. A handful of very slow deliveries pulls the mean up but barely moves the median.

## Two-dimensional arrays

A 2D array is a grid of rows and columns. Here, four stores (rows) over three days (columns):

```python
sales = np.array([[12, 15, 9],
                  [20, 18, 25],
                  [7, 11, 10],
                  [14, 16, 13]])

sales.shape       # (4, 3)
sales[1, 2]       # 25, row 1 column 2
sales[:, 0]       # array([12, 20,  7, 14]), the first column
sales[2]          # array([ 7, 11, 10]), the third row
```

The `axis` argument says which direction to aggregate:

```python
sales.sum()           # 170, everything
sales.sum(axis=0)     # array([53, 60, 57]), down the rows: one total per day
sales.sum(axis=1)     # array([36, 63, 28, 43]), across the columns: one total per store
```

`reshape` changes the shape without changing the data, as long as the sizes match: `np.arange(12).reshape(3, 4)` gives a 3 by 4 grid of 0 to 11.

## Random numbers and missing values

NumPy's random generator is used for simulations and test data. Passing a seed makes the results repeatable:

```python
rng = np.random.default_rng(42)
rng.integers(1, 7, size=10)                       # array([1, 5, 4, 3, 3, 6, 1, 5, 2, 1])
rng.normal(loc=30, scale=5, size=4).round(1)      # array([23.5, 30.6, 28.4, 29.9])
```

Missing numbers are stored as `np.nan` (not a number). Any arithmetic with `nan` gives `nan`, so NumPy has versions of the aggregations that skip it:

```python
x = np.array([4.0, np.nan, 5.0, 3.0])
x.mean()               # nan
np.nanmean(x)          # 4.0
np.isnan(x).sum()      # 1
```

## Exercise: CampusBite delivery stats with NumPy

The owners promised 40 minute delivery. They want to know how the week really went: the typical delivery time, how many orders kept the promise, how much money came from late orders, and whether off campus customers wait longer.

Continue in `week04_campusbite.ipynb`. This exercise starts from `data/orders_flat.json`, which you saved in Step 4 of the Part A exercise, "Reading the CampusBite app feed", so it works even after a kernel restart. `DELIVERY_PROMISE_MIN` comes from `campusbite_utils.py` (Week 3, Part C exercise, "Loading CampusBite orders from a file").

Step 1. Build arrays from the delivered orders:

```python
import json
import numpy as np
from campusbite_utils import DELIVERY_PROMISE_MIN

with open("data/orders_flat.json", encoding="utf-8") as f:
    rows = json.load(f)

delivered = [r for r in rows if r["status"] == "delivered"]
minutes = np.array([r["minutes"] for r in delivered])
totals = np.array([r["total"] for r in delivered])
off_campus = np.array([r["off_campus"] for r in delivered])
restaurants = np.array([r["restaurant"] for r in delivered])

print(minutes.size, minutes.dtype, off_campus.dtype)
```

Output:

```
295 int64 bool
```

Step 2. Describe the delivery times:

```python
print(f"Mean:    {minutes.mean():.1f} min")
print(f"Median:  {np.median(minutes):.1f} min")
print(f"Std dev: {minutes.std():.1f} min")
print(f"Range:   {minutes.min()} to {minutes.max()} min")
print("Percentiles 25/50/75/90:", np.percentile(minutes, [25, 50, 75, 90]))
```

Output:

```
Mean:    35.5 min
Median:  36.0 min
Std dev: 9.2 min
Range:   14 to 65 min
Percentiles 25/50/75/90: [28.5 36.  42.  48. ]
```

Step 3. Use masks to answer the owners' questions:

```python
on_time = minutes <= DELIVERY_PROMISE_MIN
print(f"On time: {on_time.sum()} of {on_time.size} ({on_time.mean():.0%})")
print(f"Revenue from late orders: ${totals[~on_time].sum():,.2f} of ${totals.sum():,.2f}")
print(f"Off campus: {minutes[off_campus].mean():.1f} min, on campus: {minutes[~off_campus].mean():.1f} min")

for name in np.unique(restaurants):
    m = minutes[restaurants == name]
    print(f"{name:<14}{m.size:>4} orders  mean {m.mean():5.1f}  on time {(m <= DELIVERY_PROMISE_MIN).mean():.0%}")
```

Output:

```
On time: 210 of 295 (71%)
Revenue from late orders: $3,177.41 of $10,908.44
Off campus: 38.5 min, on campus: 33.2 min
Curry Corner    41 orders  mean  42.6  on time 34%
Green Bowl      45 orders  mean  31.6  on time 84%
Noodle Nook     60 orders  mean  39.5  on time 58%
Pita Palace     71 orders  mean  35.7  on time 76%
Slice Society   78 orders  mean  30.9  on time 88%
```

Things to notice:

- The mean is under 40 minutes, yet almost three orders in ten were late. An average can look fine while a large share of customers are unhappy, which is why the percentiles matter: the 75th percentile is already past the promise.
- `on_time.mean()` is the on-time rate in one call, because True counts as 1.
- One mask, `on_time`, selects from a different array, `totals`. This works because both arrays were built from the same list in the same order, so position 10 in each belongs to the same order.
- `np.unique` returns the sorted distinct names, and `restaurants == name` builds a mask for one restaurant at a time.
- Curry Corner keeps the promise only about a third of the time. That is a conversation for the owners to have with the restaurant, not a number to average away.

### Challenge

`delivery_status` (Week 2, Part A exercise, "CampusBite pricing functions", now in `campusbite_utils.py`) labels one delivery at a time with a loop. Write a vectorized version with two nested `np.where` calls that labels the whole `minutes` array as "on time", "late" or "very late". Count the labels with `np.unique(labels, return_counts=True)`, then check that your result matches `[delivery_status(m) for m in minutes]` for every order.

---

# Part C: pandas and json_normalize

## Why pandas

NumPy arrays are fast but plain: one type per array and positions instead of names. Real datasets have many columns of different types, labeled rows and missing values. pandas adds exactly that on top of NumPy. It is the tool we will use for most of the course.

```python
import pandas as pd
```

pandas has two core objects:

- A Series is one column: a NumPy array with a label (the index) on each value.
- A DataFrame is a table: several Series that share the same index, one per column.

## Series

```python
gpa = pd.Series([3.7, 3.2, 3.9], index=["Ana", "Ben", "Cy"], name="gpa")
print(gpa)
```

Output:

```
Ana    3.7
Ben    3.2
Cy     3.9
Name: gpa, dtype: float64
```

```python
gpa["Ben"]          # 3.2
gpa.mean()          # 3.6
gpa.values          # array([3.7, 3.2, 3.9]), a NumPy array underneath
```

Everything from Part B still applies: vectorized arithmetic, masks and aggregations all work on a Series.

## DataFrames

A DataFrame can be built from a dictionary of columns:

```python
students = pd.DataFrame({
    "name": ["Ana", "Ben", "Cy", "Di", "Eli"],
    "major": ["CS", "Math", "CS", "Stats", "Math"],
    "gpa": [3.7, 3.2, 3.9, 3.5, 2.8],
    "credits": [15, 12, 16, 15, 9],
})
print(students)
```

Output:

```
  name  major  gpa  credits
0  Ana     CS  3.7       15
1  Ben   Math  3.2       12
2   Cy     CS  3.9       16
3   Di  Stats  3.5       15
4  Eli   Math  2.8        9
```

Or from a list of record dictionaries, the shape we have used for CampusBite orders since Week 2. Keys that are missing in some records become `NaN`:

```python
records = [{"name": "Ana", "gpa": 3.7}, {"name": "Ben", "gpa": 3.2, "minor": "Art"}]
print(pd.DataFrame(records))
```

Output:

```
  name  gpa minor
0  Ana  3.7   NaN
1  Ben  3.2   Art
```

The numbers on the left, 0 to 4, are the index. By default it is just the row position.

## Reading a CSV file

`pd.read_csv` does in one line what took a `DictReader` loop in Week 3. Here it reads the `orders.csv` file from the Week 3 Part C exercise, "Loading CampusBite orders from a file", which is in `campusbite/data/`:

```python
orders_csv = pd.read_csv("data/orders.csv")
orders_csv.shape    # (48, 9)
orders_csv.head(3)
```

Output:

```
   order_id customer     restaurant subtotal  delivery_fee  tip_percent placed delivered     status
0       201    Priya   Curry Corner    27.25          3.49           15  17:06     17:31  delivered
1       202   Jordan   Curry Corner    11.25          3.49           15  17:13     18:08  delivered
2       203    Priya  Slice Society    33.00          1.99           15  17:16     18:10  delivered
```

pandas guessed a type for each column, and the result is worth a closer look.

## Inspecting a DataFrame

| Call | What it shows |
|---|---|
| `df.head(n)`, `df.tail(n)` | First or last n rows (5 by default) |
| `df.shape` | (rows, columns) |
| `df.columns` | Column names |
| `df.dtypes` | Type of each column |
| `df.info()` | Columns, non-null counts and types in one view |
| `df.describe()` | Count, mean, std, min, quartiles and max of numeric columns |

```python
orders_csv.info()
```

Output:

```
<class 'pandas.DataFrame'>
RangeIndex: 48 entries, 0 to 47
Data columns (total 9 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   order_id      48 non-null     int64  
 1   customer      48 non-null     str    
 2   restaurant    48 non-null     str    
 3   subtotal      47 non-null     str    
 4   delivery_fee  48 non-null     float64
 5   tip_percent   48 non-null     int64  
 6   placed        47 non-null     str    
 7   delivered     43 non-null     str    
 8   status        47 non-null     str    
dtypes: float64(1), int64(2), str(6)
memory usage: 3.5 KB
```

Run `info()` first on every new dataset. Here it finds the Week 3 bad rows without any code from us. `subtotal` should be a number, but one row says "twelve", so the whole column was read as text. One cell is empty, so only 47 values are non-null. With pandas 2, text columns show the type `object` instead of `str`.

`describe()` summarizes the numeric columns:

```python
students.describe()
```

Output:

```
            gpa    credits
count  5.000000   5.000000
mean   3.420000  13.400000
std    0.432435   2.880972
min    2.800000   9.000000
25%    3.200000  12.000000
50%    3.500000  15.000000
75%    3.700000  15.000000
max    3.900000  16.000000
```

## Selecting columns and rows

```python
students["gpa"]               # one column, a Series
students[["name", "gpa"]]     # a list of names gives a DataFrame
```

Note the double brackets in the second line: the outer pair selects, the inner pair is a Python list of column names.

Rows are selected with `loc` (by index label) and `iloc` (by position):

```python
students.loc[2]                         # the row with label 2, as a Series
students.loc[1:3, ["name", "major"]]    # labels 1 to 3, two columns
students.iloc[0, 2]                     # 3.7, first row, third column
```

Output of the second line:

```
  name  major
1  Ben   Math
2   Cy     CS
3   Di  Stats
```

`loc` slices include the end label, unlike Python slices. With the default index, labels and positions happen to be the same, which hides the difference until the index changes.

## Counting and sorting

```python
students["major"].value_counts()
```

Output:

```
major
CS       2
Math     2
Stats    1
Name: count, dtype: int64
```

`value_counts` replaces the counting dictionary from Week 2. Add `normalize=True` for shares instead of counts, and `dropna=False` to count missing values too.

```python
students.sort_values("gpa", ascending=False).head(3)
students.nlargest(2, "credits")
(students["gpa"] * students["credits"]).sum()    # 234.0
```

`sort_values` does what `sorted` with a key did in Week 3 (Part B, "Sorting in practice"), for a whole table. The last line is vectorized arithmetic between two columns, exactly as with NumPy arrays.

## Nested JSON in a DataFrame

`pd.DataFrame` works well on flat records. On nested ones, it stops at the first level:

```python
courses = [
    {"code": "CPS 285", "credits": 3,
     "instructor": {"name": "Dr. Lee", "office": {"building": "PE", "room": 210}},
     "sections": [{"num": 1, "seats": 40}, {"num": 2, "seats": 35}]},
    {"code": "STA 382", "credits": 3,
     "instructor": {"name": "Dr. Patel"},
     "sections": [{"num": 1, "seats": 60}]},
]
pd.DataFrame(courses)[["code", "instructor"]]
```

Output:

```
      code                                         instructor
0  CPS 285  {'name': 'Dr. Lee', 'office': {'building': 'PE...
1  STA 382                              {'name': 'Dr. Patel'}
```

A whole dictionary sits in each cell. We cannot count, sort or average what is inside it.

## json_normalize

`pd.json_normalize` flattens nested dictionaries into columns. Each path becomes a column name joined with dots:

```python
flat = pd.json_normalize(courses)
flat.columns.tolist()
# ['code', 'credits', 'sections', 'instructor.name', 'instructor.office.building', 'instructor.office.room']

flat[["code", "instructor.name", "instructor.office.room"]]
```

Output:

```
      code instructor.name  instructor.office.room
0  CPS 285         Dr. Lee                   210.0
1  STA 382       Dr. Patel                     NaN
```

Dr. Patel has no office in the data, so that cell is `NaN`. Missing keys are not an error for `json_normalize`, which makes it a good fit for schema-free data. The room became `210.0` because `NaN` is a float, so the whole column had to become float.

Two options control the result:

- `sep="_"` joins names with underscores instead of dots, giving `instructor_name`.
- `max_level=1` stops flattening after one level, leaving `instructor_office` as a dictionary.

## One row per nested record

`sections` is still a list in each cell. A list cannot become columns, because its length changes from course to course. It becomes rows instead. `record_path` names the list to unpack, and `meta` names the parent fields to copy onto each new row:

```python
sections = pd.json_normalize(courses, record_path="sections",
                             meta=["code", ["instructor", "name"]])
print(sections)
```

Output:

```
   num  seats     code instructor.name
0    1     40  CPS 285         Dr. Lee
1    2     35  CPS 285         Dr. Lee
2    1     60  STA 382       Dr. Patel
```

- A nested meta field is written as a list of keys: `["instructor", "name"]`.
- `record_prefix="section_"` renames the unpacked columns to `section_num` and `section_seats`, which helps when a name like `name` would clash with a parent field.
- Unlike flattening, `meta` is strict. Asking for `["instructor", "office", "room"]` raises `KeyError` because Dr. Patel has no office. Add `errors="ignore"` to get `NaN` instead.

For JSON that is already a flat list of records, `pd.read_json("file.json")` reads it straight into a DataFrame. For nested data, load it with `json.load` and use `json_normalize`.

## Exercise: CampusBite tables with pandas

The owners want two tables they can explore: one row per order, and one row per item sold.

Continue in `week04_campusbite.ipynb`. This exercise uses the `orders` list you loaded from `data/orders.json` in Step 1 of the Part A exercise, "Reading the CampusBite app feed". If you restarted the kernel, run that cell again first.

Step 1. One row per order:

```python
import pandas as pd

orders_df = pd.json_normalize(orders)
print(orders_df.shape)
print(orders_df.columns.tolist())
```

Output:

```
(316, 23)
['order_id', 'placed_at', 'delivered_at', 'status', 'items', 'rating', 'customer.id', 'customer.name', 'customer.dorm', 'restaurant.id', 'restaurant.name', 'restaurant.cuisine', 'payment.method', 'payment.delivery_fee', 'payment.tip_percent', 'courier.id', 'courier.name', 'courier.vehicle', 'customer.address.street', 'customer.address.city', 'customer.address.zip', 'promo_code', 'note']
```

```python
orders_df[["order_id", "restaurant.name", "customer.name", "customer.dorm", "rating"]].head()
```

Output:

```
   order_id restaurant.name customer.name customer.dorm  rating
0      4001   Slice Society           Mei    Birch Hall     5.0
1      4002     Pita Palace         Ethan           NaN     NaN
2      4003   Slice Society         Arjun           NaN     NaN
3      4004     Pita Palace          Ines      Oak Hall     5.0
4      4005    Curry Corner         Caleb           NaN     NaN
```

Step 2. Let pandas do the survey from Part A:

```python
orders_df[["customer.dorm", "customer.address.street", "courier.name", "rating", "promo_code", "note"]].info()
```

Output (header lines removed):

```
 #   Column                   Non-Null Count  Dtype  
---  ------                   --------------  -----  
 0   customer.dorm            179 non-null    str    
 1   customer.address.street  137 non-null    str    
 2   courier.name             295 non-null    str    
 3   rating                   64 non-null     float64
 4   promo_code               35 non-null     str    
 5   note                     24 non-null     str    
```

```python
print(orders_df["status"].value_counts())
print(orders_df["payment.method"].value_counts(normalize=True).round(2))
print(orders_df["rating"].describe())
```

Output:

```
status
delivered    295
cancelled     21
Name: count, dtype: int64
payment.method
card           0.53
apple_pay      0.25
campus_cash    0.22
Name: proportion, dtype: float64
count    64.000000
mean      3.859375
std       1.258207
min       1.000000
25%       3.000000
50%       4.000000
75%       5.000000
max       5.000000
Name: rating, dtype: float64
```

Step 3. One row per item:

```python
items_df = pd.json_normalize(orders, record_path="items",
                             meta=["order_id", ["restaurant", "name"]])
print(items_df.shape)
print(items_df.head())
print(items_df["name"].value_counts().head(5))
```

Output:

```
(585, 6)
              name  price  qty options order_id restaurant.name
0     Cheese Slice   3.95    2     NaN     4001   Slice Society
1  Pepperoni Slice   4.50    2     NaN     4001   Slice Society
2     Falafel Wrap   9.75    1     NaN     4002     Pita Palace
3    Mint Lemonade   2.50    3     NaN     4002     Pita Palace
4      Hummus Bowl  11.25    1     NaN     4002     Pita Palace
name
Garlic Knots        44
Mint Lemonade       42
Pepperoni Slice     39
Hummus Bowl         38
Chicken Shawarma    38
Name: count, dtype: int64
```

Things to notice:

- 316 nested orders became 23 columns. Both customer shapes fit in one table: on campus customers have a dorm and `NaN` address columns, off campus customers the other way round.
- `info()` gave the same numbers as the key survey loop in Part A (295 couriers, 64 ratings, 35 promo codes, 24 notes), with no loop.
- `rating` is a float column because of its `NaN` values, as with the room number earlier.
- The `items` column in `orders_df` still holds lists. That is what `record_path` is for: 316 orders became 585 item rows, each carrying its `order_id` so it can be traced back to its order.
- `value_counts` on `name` counts rows, meaning how many orders included the item, not how many units were sold. Garlic Knots were in the most orders.

### Challenge

Save both tables with `to_csv("data/orders_table.csv", index=False)` and `to_csv("data/order_items.csv", index=False)`, then read `order_items.csv` back with `pd.read_csv`. Compare the first non-missing value of the `options` column before and after (use `.dropna().iloc[0]` and `type()`). Explain in a Markdown cell what changed and why a CSV file cannot keep it.

---

## Reference
- [Python JSON](https://www.w3schools.com/python/python_json.asp)
- [json Module](https://docs.python.org/3/library/json.html)
- [NumPy Tutorial](https://www.w3schools.com/python/numpy/default.asp)
- [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)
- [Pandas Tutorial](https://www.w3schools.com/python/pandas/default.asp)
- [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html)
- [pandas.json_normalize](https://pandas.pydata.org/docs/reference/api/pandas.json_normalize.html)
- [Learn Python: Numpy Arrays](https://www.learnpython.org/en/Numpy_Arrays)
- [Learn Python: Pandas Basics](https://www.learnpython.org/en/Pandas_Basics)
