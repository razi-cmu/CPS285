# CPS 285 Programming for Data Science
## Week 3: Algorithms, Searching and Sorting, Files and Errors

This week has three parts. Part A is about designing an algorithm before writing code: breaking a problem down, writing pseudocode, tracing it by hand and testing the edge cases. Part B looks at two jobs every data tool does constantly, searching and sorting, and introduces Big O as a way to talk about how code scales. Part C makes our programs ready for real data: handling errors with exceptions, organizing code into modules, and reading and writing files.

---

# Part A: Algorithm Design

## What an algorithm is

An algorithm is a precise, finite list of steps that turns an input into an output. A recipe is the usual comparison, but a recipe can say "season to taste". An algorithm cannot. Every step must be clear enough that a computer, which has no taste, can follow it.

A good algorithm has three properties:

- Correct: it gives the right output for every valid input, not just the example you tried.
- Finite: it always stops.
- Unambiguous: each step means exactly one thing.

Efficiency comes after correctness. A fast algorithm that is sometimes wrong is worse than a slow one that is always right.

## From problem to code

Most bugs in data code are not typos. They come from starting to type before the problem is understood. A simple routine helps:

1. Understand the problem. State the input and the output, and work two or three small examples by hand.
2. Decompose it. Split the problem into smaller steps that are each easy to solve.
3. Write pseudocode. Describe the steps in plain, structured English.
4. Translate to Python, one step at a time.
5. Trace it on a small example to check the logic.
6. Test it, especially on the edge cases.

This feels slow at first. It is much faster than debugging a long cell that almost works.

## A worked example: the longest streak

A fitness app records daily step counts. We want the longest run of consecutive days with at least 10,000 steps.

Understand. The input is a list of integers and a goal. The output is one integer. For `[8200, 10400, 12100, 9800, 11000, 10050, 13200, 7600]` the answer is 3 (the three days from 11000 to 13200).

Decompose. We need to walk through the days, know how long the current streak is, and remember the best streak so far.

Pseudocode:

```
set best to 0 and current to 0
for each day's steps:
    if steps reach the goal:
        add 1 to current
        if current is bigger than best, set best to current
    otherwise:
        reset current to 0
return best
```

Pseudocode has no fixed syntax. It only needs to be clear and close enough to code that translation is easy. Python:

```python
def longest_streak(steps, goal=10000):
    best = 0
    current = 0
    for s in steps:
        if s >= goal:
            current += 1
            if current > best:
                best = current
        else:
            current = 0
    return best

steps = [8200, 10400, 12100, 9800, 11000, 10050, 13200, 7600]
longest_streak(steps)    # 3
```

## Tracing by hand

A trace table follows the variables through each step. It is the quickest way to find a logic error without a debugger.

| Step | s | s >= goal | current | best |
|---|---|---|---|---|
| start | | | 0 | 0 |
| 1 | 8200 | False | 0 | 0 |
| 2 | 10400 | True | 1 | 1 |
| 3 | 12100 | True | 2 | 2 |
| 4 | 9800 | False | 0 | 2 |
| 5 | 11000 | True | 1 | 2 |
| 6 | 10050 | True | 2 | 2 |
| 7 | 13200 | True | 3 | 3 |
| 8 | 7600 | False | 0 | 3 |

Notice that the best streak ends on day 7, near the end. A version that only updated `best` when a streak broke would still work here because day 8 breaks it, but it would fail for a list that ends mid streak. Tracing makes you ask exactly that kind of question.

## Edge cases and testing with assert

An edge case is an input at the boundary of what the algorithm expects: an empty list, a single item, all values the same, a value exactly equal to a threshold. Most bugs live there.

`assert` checks that a condition is true and stops with an `AssertionError` if it is not. A few asserts after a function act as small automatic tests:

```python
assert longest_streak([]) == 0                        # no data
assert longest_streak([12000, 11000]) == 2            # streak runs to the end
assert longest_streak([5000, 6000]) == 0              # never reached
assert longest_streak([9000, 10000, 10001]) == 2      # exactly on the goal counts
print("all tests passed")
```

If every assert passes, nothing happens until the final print. Rerun them every time the function changes.

## Comparing two algorithms

The same problem can often be solved in very different ways. Suppose we need to know whether a list of IDs contains a duplicate.

The first idea is to compare every pair:

```python
def has_duplicates_slow(values):
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if values[i] == values[j]:
                return True
    return False
```

For n values this makes up to n × (n - 1) / 2 comparisons. For 10 IDs that is 45. For 100,000 IDs it is almost 5 billion.

The second idea remembers what it has already seen:

```python
def has_duplicates_fast(values):
    seen = set()
    for v in values:
        if v in seen:
            return True
        seen.add(v)
    return False
```

A set is an unordered collection of unique values, written `{1, 2, 3}` or created empty with `set()`. Checking `v in seen` takes about the same time no matter how big the set is, so this version looks at each value once. Both functions give the same answers. Only one of them is usable on real data. 

## Exercise: the busiest hour at CampusBite

The owners want to schedule more couriers when orders peak. Their question: in which hour of the evening do the most orders come in?

Create `week03_campusbite.ipynb` in the `campusbite` folder. Open `week02_campusbite.ipynb` and copy these into the first cells of the new notebook:

- The three constants and the functions `order_total`, `to_minutes` and `delivery_status`, from the Week 2 Part A exercise, "CampusBite pricing functions".
- The function `parse_time`, from the Week 2 Part B exercise, "Cleaning CampusBite text".
- The `orders` list and the function `order_subtotal`, from the Week 2 Part C exercise, "CampusBite orders as records".

Run those cells, then follow the design routine.

Understand. The input is the list of order dicts. The output is the busiest hour and how many orders were placed in it. By hand, the six Week 2 orders were placed at 18:42, 18:50, 19:05, 19:15, 19:30 and 19:40, so the answer is 19 with 4 orders. Two hours could also tie, so the output should allow more than one hour.

Decompose. Turn each placed time into an hour, count orders per hour, then find the largest count and every hour that has it.

Pseudocode:

```
counts = empty dictionary
for each order:
    hour = minutes since midnight of placed time, divided by 60, rounded down
    add 1 to counts[hour]
best_count = 0, best_hours = empty list
for each hour and count:
    if count is bigger than best_count: start a new best_hours list with this hour
    else if count equals best_count: add this hour to best_hours
return best_hours and best_count
```

Python:

```python
def busiest_hour(orders):
    """Return the busiest hours and their order count as (hours, count)."""
    counts = {}
    for order in orders:
        hour = parse_time(order["placed"]) // 60
        counts[hour] = counts.get(hour, 0) + 1

    best_count = 0
    best_hours = []
    for hour, count in counts.items():
        if count > best_count:
            best_count = count
            best_hours = [hour]
        elif count == best_count:
            best_hours.append(hour)
    return best_hours, best_count
```

Test it on the real data and on edge cases:

```python
print(busiest_hour(orders))

assert busiest_hour([]) == ([], 0)
assert busiest_hour([{"placed": "18:05"}]) == ([18], 1)
assert busiest_hour([{"placed": "18:59"}, {"placed": "19:00"}]) == ([18, 19], 1)
print("all tests passed")

hours, count = busiest_hour(orders)
for h in hours:
    print(f"Busiest hour: {h}:00 to {h}:59 with {count} orders")
```

Output:

```
([19], 4)
all tests passed
Busiest hour: 19:00 to 19:59 with 4 orders
```

Things to notice:

- `// 60` turns minutes since midnight into the hour. 18:59 is minute 1139, and 1139 // 60 is 18.
- The hand calculation came first, so we knew the right answer before running anything.
- The third assert is the boundary case: 18:59 and 19:00 belong to different hours and tie at one order each.
- The test dicts only contain `"placed"`. The function never reads any other key, so small fake records are enough to test it.
- Cancelled orders are counted on purpose. Couriers are not needed for them, but the kitchen still received the order. Deciding what to count is part of the design, so write the decision down.

### Challenge

Hours are a rough unit; a rush from 18:45 to 19:15 is split across two of them. Design an algorithm for the busiest 30 minute window: the start time at which the next 30 minutes contain the most orders. Write the pseudocode in a Markdown cell first, trace it on the six orders, then code `busiest_window(orders, width=30)` and test it with at least three asserts.

---

# Part B: Searching, Sorting and Big O

## Why searching and sorting matter

Finding a record and putting records in order sound like small jobs. Every data tool does them constantly: looking up a customer by ID, finding the top ten products, matching rows from two tables, finding the median. How a tool searches and sorts decides whether it answers in milliseconds or minutes once the data grows.

## Linear search

Linear search checks each item in turn until it finds the target or runs out of items.

```python
def linear_search(values, target):
    for i in range(len(values)):
        if values[i] == target:
            return i
    return -1

scores = [12, 25, 31, 47, 58, 63, 77, 84, 91]
linear_search(scores, 63)    # 5
```

It works on any list, sorted or not. The cost is the problem: if the target is last or missing, every item is checked. Python's `in` operator and the list method `index` do exactly this behind the scenes.

## Binary search

If the list is sorted, we can do much better. Check the middle item. If it is too small, the target can only be in the right half; if it is too big, only in the left half. Each step throws away half of what is left.

```python
def binary_search(values, target):
    low = 0
    high = len(values) - 1
    while low <= high:
        mid = (low + high) // 2
        if values[mid] == target:
            return mid
        elif values[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1

binary_search(scores, 63)    # 5
binary_search(scores, 50)    # -1
```

Trace for target 63:

| Step | low | high | mid | values[mid] | Decision |
|---|---|---|---|---|---|
| 1 | 0 | 8 | 4 | 58 | too small, go right |
| 2 | 5 | 8 | 6 | 77 | too big, go left |
| 3 | 5 | 5 | 5 | 63 | found |

Three checks instead of six. With a million sorted items, binary search needs at most 20 checks, because 2 to the power 20 is just over a million. The price is that the data must be sorted first, and it must stay sorted.

## Big O notation

Big O describes how the work an algorithm does grows as the input size n grows. It ignores the speed of the machine and small constant costs and keeps only the shape of the growth.

| Big O | Name | Example |
|---|---|---|
| O(1) | Constant | Indexing a list, looking up a dict key, `x in some_set` |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Linear search, `sum`, one loop over the data |
| O(n log n) | Linearithmic | Good sorting algorithms, including `sorted` |
| O(n²) | Quadratic | Comparing every pair, nested loops over the same data |

What those curves mean in practice:

| n | log n | n log n | n² |
|---|---|---|---|
| 10 | 4 | 40 | 100 |
| 1,000 | 10 | 10,000 | 1,000,000 |
| 1,000,000 | 20 | 20,000,000 | 1,000,000,000,000 |

At a thousand rows almost anything is fast. At a million rows an O(n²) step means a trillion operations, which can take hours. That is why the duplicate check in Part A mattered.

## Reading Big O from code

A few rules cover most cases:

- A single loop over n items is O(n).
- A loop inside a loop over the same items is O(n²).
- Steps that run one after another add up, and only the biggest term is kept: O(n) followed by O(n²) is O(n²).
- Constant factors are dropped: two separate loops over the data are O(2n), which is still O(n).
- Halving the problem at every step gives O(log n).

```python
total = 0
for x in data:            # O(n)
    total += x

for x in data:            # O(n²)
    for y in data:
        if x + y == 100:
            print(x, y)
```

Together this is O(n) + O(n²), so O(n²).

Big O usually describes the worst case. Linear search finds the first item in one step, but we still call it O(n) because that is what we must plan for.

## Measuring time

Big O predicts how code scales. To measure real time, use `time.perf_counter()`:

```python
import time

ids = list(range(1_000_000))
id_set = set(ids)

start = time.perf_counter()
999_999 in ids
print(f"list: {(time.perf_counter() - start) * 1000:.3f} ms")

start = time.perf_counter()
999_999 in id_set
print(f"set:  {(time.perf_counter() - start) * 1000:.5f} ms")
```

On one laptop this printed about 8 ms for the list and 0.002 ms for the set. Your numbers will differ, but the gap of several thousand times will not. Underscores in `1_000_000` are only there to make the number readable. 

## A simple sort: selection sort

Selection sort finds the smallest item, swaps it to the front, then repeats on the rest of the list.

```python
def selection_sort(values):
    data = values.copy()
    n = len(data)
    for i in range(n - 1):
        smallest = i
        for j in range(i + 1, n):
            if data[j] < data[smallest]:
                smallest = j
        data[i], data[smallest] = data[smallest], data[i]
    return data

selection_sort([64, 25, 12, 22, 11])    # [11, 12, 22, 25, 64]
```

| Pass | List after the swap |
|---|---|
| start | 64, 25, 12, 22, 11 |
| 1 | 11, 25, 12, 22, 64 |
| 2 | 11, 12, 25, 22, 64 |
| 3 | 11, 12, 22, 25, 64 |
| 4 | 11, 12, 22, 25, 64 |

The nested loops make it O(n²). It is worth writing once to see how sorting works, and then never using on real data. `data[i], data[smallest] = data[smallest], data[i]` swaps two items using tuple unpacking (Week 2, Part C, "Tuples").

## Sorting in practice

Python's `sorted` and `list.sort` use Timsort, an O(n log n) algorithm that is also very fast on data that is already partly sorted. Use them. What you control is the key:

```python
students = [("Ana", "Math", 91), ("Ben", "CS", 78), ("Cy", "CS", 91), ("Di", "Math", 85)]

sorted(students, key=lambda s: s[2], reverse=True)
# [('Ana', 'Math', 91), ('Cy', 'CS', 91), ('Di', 'Math', 85), ('Ben', 'CS', 78)]

sorted(students, key=lambda s: (s[1], -s[2]))
# [('Cy', 'CS', 91), ('Ben', 'CS', 78), ('Ana', 'Math', 91), ('Di', 'Math', 85)]
```

- A key that returns a tuple sorts by the first value, then breaks ties with the second.
- A minus sign reverses one numeric part of the key while the rest stays ascending.
- Python's sort is stable: items with equal keys keep their original order. Ana stays ahead of Cy in the first result because she came first in the list.


## Exercise: ranking and finding CampusBite orders

The owners want two things: a quick view of the biggest and the slowest orders, and an idea of how fast lookups by order ID will be when they have a year of data.

Continue in `week03_campusbite.ipynb`. This exercise uses the `orders` list, `order_total`, `order_subtotal` and `parse_time` that you copied from Week 2 at the start of the Part A exercise. First give each completed order its total and delivery time, so the sort keys are simple:

```python
completed = [o for o in orders if o["status"] == "delivered"]
for order in completed:
    order["total"] = order_total(order_subtotal(order), order["delivery_fee"], order["tip_percent"])
    order["minutes"] = parse_time(order["delivered"]) - parse_time(order["placed"])

top = sorted(completed, key=lambda o: o["total"], reverse=True)
print("Top 3 orders by total")
for order in top[:3]:
    print(f"  {order['id']}  {order['customer']:<7} ${order['total']:.2f}")

by_restaurant = sorted(completed, key=lambda o: (o["restaurant"], o["minutes"]))
print("By restaurant, fastest first")
for order in by_restaurant:
    print(f"  {order['restaurant']:<14} {order['id']}  {order['minutes']} min")
```

Output:

```
Top 3 orders by total
  105  Sam     $36.98
  101  Jordan  $33.10
  103  Marcus  $30.84
By restaurant, fastest first
  Noodle Nook    102  32 min
  Noodle Nook    105  64 min
  Pita Palace    101  37 min
  Pita Palace    103  53 min
  Slice Society  106  28 min
```

Now the lookup question. CampusBite expects about 200,000 orders a year, with IDs assigned in increasing order, so the list of IDs is already sorted. Add a step counter to both searches and compare them:

```python
def linear_search_steps(values, target):
    steps = 0
    for i in range(len(values)):
        steps += 1
        if values[i] == target:
            return i, steps
    return -1, steps


def binary_search_steps(values, target):
    low, high = 0, len(values) - 1
    steps = 0
    while low <= high:
        steps += 1
        mid = (low + high) // 2
        if values[mid] == target:
            return mid, steps
        elif values[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1, steps


order_ids = list(range(100_001, 300_001))   # a year of order ids, already sorted

for target in [100_001, 187_342, 299_999, 400_000]:
    _, lin = linear_search_steps(order_ids, target)
    pos, binary = binary_search_steps(order_ids, target)
    print(f"{target}: position {pos:>6}, linear {lin:>6} steps, binary {binary:>2} steps")
```

Output:

```
100001: position      0, linear      1 steps, binary 17 steps
187342: position  87341, linear  87342 steps, binary 18 steps
299999: position 199998, linear 199999 steps, binary 17 steps
400000: position     -1, linear 200000 steps, binary 18 steps
```

Things to notice:

- Adding `total` and `minutes` to each dict once makes every later sort a simple key. Computing a value inside a sort key for every comparison is slower and harder to read.
- The tuple key `(o["restaurant"], o["minutes"])` groups by restaurant and orders each group by speed. 
- Linear search wins for the very first ID. Big O is about the worst and typical cases, not every single input.
- A missing ID is the worst case for linear search: it checks all 200,000 IDs to say no. Binary search says no in 18 steps.
- `_` is a common name for a value we must unpack but do not need.
- Binary search only works because the IDs are sorted. If records arrive out of order, sorting once (O(n log n)) and then searching many times is still a good deal.

### Challenge

The owners ask: "what was the first order placed at or after 19:30?" Sort the orders by placed time, then write `first_order_after(sorted_orders, time_text)` using a modified binary search. When the middle order is at or after the target time, remember it and keep searching to the left; otherwise search to the right. Return `None` if no order is late enough, and test it with asserts for a time before the first order, an exact match and a time after the last order.

---

# Part C: Exceptions, Modules and File I/O

## When things go wrong

Real data breaks code. A price column contains "n/a", a file is missing, a time reads "20:75". When Python hits a problem it raises an exception, and if nothing handles it, the program stops with a traceback. In a script that processes a million rows, stopping on row 412 is rarely what we want.

Exceptions you will meet most in data work:

| Exception | Typical cause |
|---|---|
| `ValueError` | Right type, unusable value: `float("n/a")` |
| `TypeError` | Wrong type: `"5" + 3`, or `None` where a string was expected |
| `KeyError` | Missing dict key: `order["tip"]` |
| `IndexError` | Position past the end of a list |
| `ZeroDivisionError` | Average of an empty list |
| `FileNotFoundError` | Wrong path or file name |

## try and except

Put the risky code in a `try` block and say what to do in `except`:

```python
values = ["12.5", "8", "n/a", "", "19.25"]
total = 0
for v in values:
    try:
        total += float(v)
    except ValueError:
        print(f"skipping {v!r}")
print(total)
```

Output:

```
skipping 'n/a'
skipping ''
39.75
```

Always name the exception you expect. A bare `except:` catches everything, including typos in your own code and the interrupt button, and hides the bugs you most need to see.

`as e` gives access to the exception and its message, which is usually worth keeping:

```python
try:
    int("3.5")
except ValueError as e:
    print("Problem:", e)    # Problem: invalid literal for int() with base 10: '3.5'
```

To handle several types the same way, list them in a tuple: `except (ValueError, TypeError):`.

## else and finally

```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("cannot divide by zero")
        return None
    else:
        print("division worked")
        return result
    finally:
        print("done")
```

- `else` runs only if the `try` block raised nothing.
- `finally` runs no matter what, even after a `return`. It is used for cleanup, like closing a connection.

`safe_divide(10, 4)` prints "division worked" and "done" and returns 2.5. `safe_divide(10, 0)` prints "cannot divide by zero" and "done" and returns `None`.

Keep `try` blocks small. Only wrap the line that can fail for a reason you understand, so an unexpected error still shows up.

## Raising your own exceptions

A function can refuse bad input with `raise`. This is better than returning a wrong answer quietly.

```python
def set_gpa(gpa):
    if not 0 <= gpa <= 4:
        raise ValueError(f"GPA must be between 0 and 4, got {gpa}")
    return gpa

set_gpa(4.7)    # ValueError: GPA must be between 0 and 4, got 4.7
```

The caller then decides what to do: stop, skip the record, or log it. A clear message saves whoever reads the error a lot of time.

## Modules and import

A module is a Python file whose functions and variables can be used elsewhere. The standard library ships with Python and has hundreds of them.

```python
import math
from statistics import mean, median
import random as rnd

math.sqrt(49)            # 7.0
math.ceil(4.2)           # 5
mean([3, 7, 8])          # 6
median([3, 7, 8, 10])    # 7.5
rnd.randint(1, 6)        # a random whole number from 1 to 6
```

| Form | What you write afterwards |
|---|---|
| `import math` | `math.sqrt(49)` |
| `from statistics import mean` | `mean(values)` |
| `import random as rnd` | `rnd.choice(items)` |

 Avoid `from module import *`; it fills the notebook with names you cannot trace.

Standard library modules worth knowing now:

| Module | Used for |
|---|---|
| `math` | Square roots, logs, rounding up and down |
| `statistics` | Mean, median, mode, standard deviation |
| `random` | Random numbers, sampling, shuffling |
| `time` | Measuring how long code takes |
| `datetime` | Dates and times |
| `csv` | Reading and writing CSV files |
| `json` | Reading and writing JSON (Week 4) |
| `pathlib` | Working with file and folder paths |


## Writing your own module

Any `.py` file in the same folder as the notebook can be imported by its file name without the extension. If `helpers.py` contains a function `clean_name`, then `from helpers import clean_name` works.

Two things to know when using your own module from a notebook:

- Python reads a module only once per kernel session. After you edit the `.py` file, restart the kernel so the notebook sees the change.
- Top-level code in a module runs on import. Keep modules to constants and function definitions, and put the work in the notebook.

Moving tested functions into a module means every notebook in the project uses the same version, and a fix happens in one place.

## Opening files

`open` returns a file object. The `with` statement closes the file automatically when the block ends, even if an exception happens inside it. Use `with` every time.

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("first line\n")
    f.write("second line\n")

with open("notes.txt", "a", encoding="utf-8") as f:
    f.write("third line\n")
```

| Mode | Meaning |
|---|---|
| `"r"` | Read (the default). The file must exist |
| `"w"` | Write. Creates the file, or empties it if it exists |
| `"a"` | Append to the end. Creates the file if needed |

`"w"` empties an existing file without asking, so double check before writing to a path that holds data you need. `write` does not add a new line; include `\n` yourself. Always give `encoding="utf-8"`, otherwise Windows and macOS may read the same file differently.

## Reading text files

```python
with open("notes.txt", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

Looping over the file object reads one line at a time, so even a very large file never has to fit in memory at once. Each line ends with `\n`, which `strip()` removes. Two other options:

```python
f.read()        # 'first line\nsecond line\nthird line\n', one string
f.readlines()   # ['first line\n', 'second line\n', 'third line\n']
```

Paths are relative to the folder the notebook runs in. `open("data/orders.csv")` looks for a `data` folder next to the notebook. A wrong path raises `FileNotFoundError: [Errno 2] No such file or directory`, which almost always means the file is somewhere else or the name has a typo.

## CSV files with the csv module

A CSV line looks easy to split on commas, but a value such as `"Flint, MI"` contains a comma inside quotes. The `csv` module handles these cases correctly.

```python
import csv

rows = [{"name": "Ana", "major": "CS", "gpa": 3.7},
        {"name": "Ben", "major": "Math", "gpa": 3.2}]

with open("students.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "major", "gpa"])
    writer.writeheader()
    writer.writerows(rows)

with open("students.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row)
```

Output:

```
{'name': 'Ana', 'major': 'CS', 'gpa': '3.7'}
{'name': 'Ben', 'major': 'Math', 'gpa': '3.2'}
```

- `DictReader` uses the header line as keys and gives each row as a dictionary, the same record shape as Week 2.
- Every value comes back as a string. The GPA is `'3.7'`, not `3.7`. Converting types is our job, and it is exactly where bad rows cause errors.
- `newline=""` lets the csv module manage line endings itself. Without it, Windows can show an empty row between every line.
- `csv.reader` gives each row as a plain list instead, with the header as the first row.

From Week 4, `pd.read_csv` does all of this in one line. Knowing what happens underneath makes its options and its error messages much easier to understand.

## Exercise: loading CampusBite orders from a file

The owners have exported an evening of orders from the app to `orders.csv`, one order per row. Some rows are broken. We will load every good order, skip the broken ones with a reason, and save a short report to a text file.

Download `orders.csv` from this week's course materials and put it in `campusbite/data/`. Its first lines look like this:

```
order_id,customer,restaurant,subtotal,delivery_fee,tip_percent,placed,delivered,status
201,Priya,Curry Corner,27.25,3.49,15,17:06,17:31,delivered
202,Jordan,Curry Corner,11.25,3.49,15,17:13,18:08,delivered
```

Step 1. Create a module. In the `campusbite` folder, create a file named `campusbite_utils.py`. Open `week02_campusbite.ipynb` and copy these into it:

- The three constants and the functions `order_total`, `to_minutes` and `delivery_status`, from the Week 2 Part A exercise, "CampusBite pricing functions".
- The function `parse_time`, from the Week 2 Part B exercise, "Cleaning CampusBite text".

Then replace `parse_time` with this stricter version, which refuses impossible times such as 20:75:

```python
def parse_time(text):
    """Turn 'HH:MM' into minutes since midnight. Raise ValueError if invalid."""
    hour, minute = text.strip().split(":")
    hour, minute = int(hour), int(minute)
    if not (0 <= hour <= 23 and 0 <= minute <= 59):
        raise ValueError(f"impossible time: {text}")
    return to_minutes(hour, minute)
```

Step 2. Read the file. Restart the kernel so the notebook sees the new module, then add a cell that imports from it and reads the CSV. `parse_row` turns one row of strings into an order dict, or raises `ValueError` if the row is broken:

```python
import csv
from campusbite_utils import order_total, parse_time, DELIVERY_PROMISE_MIN


def parse_row(row):
    """Turn one CSV row (all strings) into an order dict. Raise ValueError if broken."""
    if None in row.values():
        raise ValueError("row has missing columns")
    order = {
        "id": int(row["order_id"]),
        "subtotal": float(row["subtotal"]),
        "delivery_fee": float(row["delivery_fee"]),
        "tip_percent": int(row["tip_percent"]),
        "placed": parse_time(row["placed"]),
        "status": row["status"],
    }
    if order["status"] == "delivered":
        order["minutes"] = parse_time(row["delivered"]) - order["placed"]
    return order


orders = []
bad_rows = []

with open("data/orders.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        try:
            orders.append(parse_row(row))
        except ValueError as e:
            bad_rows.append((reader.line_num, str(e)))

print(f"Loaded {len(orders)} orders, skipped {len(bad_rows)} bad rows")
for line, reason in bad_rows:
    print(f"  line {line}: {reason}")
```

Output:

```
Loaded 43 orders, skipped 5 bad rows
  line 9: could not convert string to float: 'twelve'
  line 17: invalid literal for int() with base 10: '7O'
  line 25: could not convert string to float: ''
  line 33: impossible time: 20:75
  line 41: row has missing columns
```

Step 3. Write the report to a file:

```python
completed = [o for o in orders if o["status"] == "delivered"]
revenue = sum([order_total(o["subtotal"], o["delivery_fee"], o["tip_percent"]) for o in completed])
on_time = [o for o in completed if o["minutes"] <= DELIVERY_PROMISE_MIN]

with open("daily_report.txt", "w", encoding="utf-8") as f:
    f.write("CampusBite daily report\n")
    f.write(f"Skipped rows: {len(bad_rows)}\n")
    f.write(f"Completed:    {len(completed)} of {len(orders)}\n")
    f.write(f"Revenue:      ${revenue:,.2f}\n")
    f.write(f"On-time rate: {len(on_time) / len(completed):.0%}\n")

with open("daily_report.txt", encoding="utf-8") as f:
    print(f.read())
```

Output, which is also the content of `daily_report.txt`:

```
CampusBite daily report
Skipped rows: 5
Completed:    39 of 43
Revenue:      $1,154.73
On-time rate: 59%
```

Things to notice:

- Five different problems, one `except ValueError`. Python raises `ValueError` itself for text like "twelve" or an empty cell, and we raise the same type for an impossible time and a short row, so one `except` handles them all.
- `reader.line_num` is the line number in the file, counting the header as line 1. The owners can open the CSV and go straight to each broken line.
- The bad rows are reported, not silently dropped. Five out of 48 is more than 10% of the evening, which the owners need to know before trusting the revenue figure.
- The `"w"` mode replaces the previous report each time the cell runs, rather than adding to it.

### Challenge

The owners want to fix the broken rows at the source. Instead of only printing them, write every rejected row to `rejected_rows.csv` with `csv.DictWriter`. Keep the original columns and add two more, `line` and `reason`. Hint: the short row is missing some keys, so pass `restval=""` to `DictWriter` to fill the gaps.


## Reference
- [Python Try Except](https://www.w3schools.com/python/python_try_except.asp)
- [Python Modules](https://www.w3schools.com/python/python_modules.asp)
- [Python File Handling](https://www.w3schools.com/python/python_file_handling.asp)
- [Errors and Exceptions (Python Tutorial)](https://docs.python.org/3/tutorial/errors.html)
- [Modules (Python Tutorial)](https://docs.python.org/3/tutorial/modules.html)
- [Reading and Writing Files (Python Tutorial)](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
- [csv Module](https://docs.python.org/3/library/csv.html)
- [Sorting Techniques](https://docs.python.org/3/howto/sorting.html)
- [Time Complexity of Python Operations](https://wiki.python.org/moin/TimeComplexity)
- [Learn Python: Exception Handling](https://www.learnpython.org/en/Exception_Handling)
