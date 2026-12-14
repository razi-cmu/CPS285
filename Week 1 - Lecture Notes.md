# CPS 285 Programming for Data Science
## Week 1: Getting Started with Python for Data Science

This week has three parts. Part A introduces the course and gets everyone's environment working. Part B covers the building blocks of Python: values, types, variables and operators. Part C gives our programs the ability to make decisions and repeat work through conditionals and loops.

Each part includes an Exercise on our running case study, CampusBite, a fictional food delivery startup in a college town. Students act as its first data team. We start this week with a single order and keep extending the same project every week.

---

# Part A: Course Introduction and Environment Setup

## What data science actually involves

Data science is the practice of turning raw data into decisions. In real projects the modeling step gets most of the attention, but most of the time goes into getting data, cleaning it and understanding it. A simple way to picture the workflow:

1. Collect: read data from files, APIs and databases.
2. Clean: fix missing values, wrong types and inconsistent formats.
3. Explore: summarize, group and visualize to find patterns.
4. Model: apply statistics or machine learning where it makes sense.
5. Communicate: present results so someone can act on them.

Every one of these steps is easier, faster and more repeatable when it is written as code. Spreadsheets work until the data gets large, messy or changes every day. A script can be rerun on next month's data in seconds, and anyone can read exactly what was done. That reproducibility is the main reason this course is about programming rather than point and click tools.

## Why Python

Python has become the default language for data work for a few practical reasons:

- The syntax is readable, so code doubles as documentation.
- The ecosystem is huge. We will use NumPy and pandas for tabular data, matplotlib and seaborn for plots, pymongo and redis for NoSQL stores, DuckDB and Polars for fast analytics, and PySpark for distributed processing.
- It runs everywhere, from a laptop to a cloud cluster.
- It is the language most data teams already use, so the skills transfer directly to internships and jobs.

## How the course is organized

The course moves from general programming to data at scale:

| Weeks | Focus |
|---|---|
| 1 to 3 | Python foundations and algorithm design |
| 4 to 8 | Schema-free data, NumPy, pandas, transformations, visualization, midterm |
| 9 to 11 | NoSQL: MongoDB, Redis, Parquet and DuckDB |
| 12 to 13 | Big Data: chunking, Polars, Dask, MapReduce, PySpark |
| 14 | Advanced visualization and data storytelling |
| 15 to 16 | Group project presentations and final exam |


### Grading:

| Component | Weight |
|---|---|
| Assignments (5) | 25% |
| Quizzes (5) | 15% |
| Midterm exam | 15% |
| Group project | 20% |
| Final exam | 25% |


## The tools we will use

- Python 3, version 3.12 or newer.
- Visual Studio Code as the editor.
- The Python and Jupyter extensions for VS Code.
- Jupyter notebooks (.ipynb files), which mix code, output and written notes in one document.

## Setting up the environment

Step 1. Install Python from python.org. On Windows, tick "Add python.exe to PATH" on the first screen of the installer. On macOS, use the python.org installer or Homebrew.

Check the install in a terminal:

```bash
python --version      # Windows
python3 --version     # macOS and Linux
```

Step 2. Install VS Code from code.visualstudio.com, then open the Extensions panel (Ctrl+Shift+X, or Cmd+Shift+X on a Mac) and install the Python and Jupyter extensions from Microsoft.

Step 3. Create a course folder, for example `cps285`, and open it in VS Code with File > Open Folder.

Step 4. Create a virtual environment. A virtual environment is a private copy of Python for one project, so packages installed for this course do not clash with anything else on the machine. Open the VS Code terminal (Ctrl+`) inside the course folder:

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

The prompt should now start with `(.venv)`. If PowerShell refuses to run the script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and try again.

Step 5. Install the packages notebooks need, plus the two we will use from Week 4 onward:

```bash
pip install ipykernel numpy pandas
```

Step 6. Create a notebook. Use Ctrl+Shift+P, type "Create: New Jupyter Notebook", and save it as `week01.ipynb`. Click "Select Kernel" in the top right and choose the `.venv` environment.

Step 7. Verify everything in the first cell:

```python
import sys
print(sys.version)
print(sys.executable)   # should point inside .venv
```

If the path printed by `sys.executable` contains `.venv`, the setup is correct.

## Working in a notebook

- A notebook is made of cells. Code cells run Python; Markdown cells hold headings and explanations.
- Shift+Enter runs the current cell and moves to the next one.
- The last expression in a cell is displayed automatically, so you often do not need `print`.
- Variables live in the kernel's memory, not in the file. If you run cells out of order, the notebook can show results that would not happen on a fresh run.
- Before submitting any notebook, use Restart and Run All. If it runs cleanly from top to bottom, it is ready.

## Common setup problems

| Symptom | Likely cause | Fix |
|---|---|---|
| `python` is not recognized | Python not on PATH | Reinstall with the PATH option ticked, or use `py` on Windows |
| Notebook asks to install ipykernel | Kernel package missing in the venv | Activate `.venv` and run `pip install ipykernel` |
| `ModuleNotFoundError: No module named 'pandas'` | Notebook is using a different Python | Select the `.venv` kernel in the top right |
| Activate script blocked on Windows | PowerShell execution policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |

## Exercise: meet CampusBite

CampusBite connects students with local restaurants. Customers order through an app, restaurants prepare the food and couriers deliver it. Right now the owners track everything in spreadsheets and cannot answer simple questions, like how much they earned yesterday or how often deliveries are late. We are their new data team.

Today we only set up the project so it is ready for next time.

1. Inside the course folder, create a subfolder named `campusbite`.
2. Create a notebook named `week01_campusbite.ipynb` inside it and select the `.venv` kernel.
3. Add a Markdown cell that describes the business:

```markdown
# CampusBite Data Project

CampusBite is a food delivery service for our college town.
Customers order from local restaurants and couriers deliver the food.

Our job: turn CampusBite's order data into answers the owners can act on.
```

4. Add a code cell that confirms the environment:

```python
import sys

print("CampusBite data notebook")
print("Python version:", sys.version.split()[0])
```

5. Restart and Run All to make sure the notebook runs cleanly from the top.

This notebook is where the work happens for the rest of the week. Every new part adds a section to it.

### Challenge

Add a second Markdown cell titled "Questions the owners want answered". List three questions CampusBite's owners might ask, such as "Which restaurant brings in the most money?", and for each one write the data you would need to answer it.

---

# Part B: Python Basics

## First lines of code

```python
print("Hello, data!")
# Anything after a hash is a comment and Python ignores it.
```

`print` displays a value. Comments explain why the code does something; good comments save your future self a lot of time.

## Values and types

Every value in Python has a type. The type decides what you can do with it.

| Type | Example | Typical use in data work |
|---|---|---|
| `int` | `42`, `-7` | Counts, IDs, years |
| `float` | `3.14`, `2.5e6` | Measurements, prices, averages |
| `str` | `"Detroit"`, `'A+'` | Names, categories, raw text |
| `bool` | `True`, `False` | Flags and filter conditions |
| `NoneType` | `None` | A missing or unknown value |

Use `type()` to check:

```python
type(42)        # int
type(42.0)      # float
type("42")      # str
type(None)      # NoneType
```

Notice that `42`, `42.0` and `"42"` look similar but are three different things. A huge share of real data cleaning is exactly this problem: numbers that arrived as text.

## Variables

A variable is a name that refers to a value. The `=` sign means "assign", not "equals".

```python
city = "Mount Pleasant"
population = 21688
avg_temp_f = 47.3
is_college_town = True
```

Naming rules and habits:

- Names can contain letters, digits and underscores, but cannot start with a digit.
- Names are case sensitive, so `Total` and `total` are different.
- Use snake_case and descriptive names: `avg_temp_f` is better than `x`.
- Avoid names that shadow built-ins, such as `list`, `sum` or `type`.

Python is dynamically typed. A variable can point to a value of one type and later to a value of another:

```python
reading = 72        # int
reading = "N/A"     # now a str
```

This flexibility is convenient but it is also where many bugs come from, so check types when results look odd.

## Arithmetic

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `7 + 2` | `9` |
| `-` | Subtraction | `7 - 2` | `5` |
| `*` | Multiplication | `7 * 2` | `14` |
| `/` | Division (always float) | `7 / 2` | `3.5` |
| `//` | Floor division | `7 // 2` | `3` |
| `%` | Remainder | `7 % 2` | `1` |
| `**` | Power | `7 ** 2` | `49` |

Precedence follows the usual math rules: `**` first, then `*`, `/`, `//`, `%`, then `+` and `-`. Use parentheses whenever there is any doubt.

Shorthand updates are common in loops:

```python
count = 0
count += 1     # same as count = count + 1
```

A note on floats. Computers store decimals in binary, so some values cannot be represented exactly:

```python
0.1 + 0.2            # 0.30000000000000004
round(0.1 + 0.2, 2)  # 0.3
```

This is normal and not a Python bug. When comparing floats, round them or check whether they are close enough.

## Strings

Strings can use single or double quotes. We will go much deeper in Week 2, but two things are useful right away.

Concatenation and repetition:

```python
first = "Data"
second = "Science"
first + " " + second   # 'Data Science'
"-" * 10               # '----------'
```

f-strings, the cleanest way to build output:

```python
name = "Ana"
score = 91.456
print(f"{name} scored {score:.1f} points")   # Ana scored 91.5 points
```

The `:.1f` part formats the number with one decimal place.

## Converting between types

```python
int("42")       # 42
float("3.5")    # 3.5
str(100)        # '100'
int(3.9)        # 3, truncates rather than rounds
bool(0)         # False
bool("")        # False, empty values are falsy
```

`input()` always returns a string, so convert before doing math:

```python
hours = float(input("Hours studied: "))
print(hours * 2)
```

Conversions fail loudly when the text is not a valid number:

```python
int("forty two")   # ValueError
```

## Reading error messages

Errors are information, not failure. Read the last line of the traceback first; it names the error type and gives a hint.

| Error | Example | What it means |
|---|---|---|
| `SyntaxError` | `print("hi"` | Python cannot parse the line |
| `NameError` | `print(totl)` | A name was used before it was defined, or it is misspelled |
| `TypeError` | `"Age: " + 21` | An operation was applied to the wrong type |
| `ValueError` | `int("3.5")` | The type is right but the value is not usable |
| `ZeroDivisionError` | `10 / 0` | Division by zero |

The fix for the `TypeError` above is `"Age: " + str(21)`, or better, `f"Age: {21}"`.

## Exercise: price a CampusBite order

Jordan orders two falafel wraps and a drink from Pita Palace. CampusBite charges 6% sales tax, a flat service fee and a delivery fee, and Jordan adds a 15% tip on the subtotal. We will compute the receipt and how long delivery took, using only variables, arithmetic and f-strings.

Constants that do not change go at the top in capital letters, which is the Python convention for values we treat as fixed.

```python
TAX_RATE = 0.06
SERVICE_FEE = 2.49

customer = "Jordan"
restaurant = "Pita Palace"

wrap_price = 9.75
wrap_qty = 2
drink_price = 2.50
drink_qty = 1
delivery_fee = 3.99
tip_percent = 15

subtotal = wrap_price * wrap_qty + drink_price * drink_qty
tax = subtotal * TAX_RATE
tip = subtotal * tip_percent / 100
total = subtotal + tax + delivery_fee + SERVICE_FEE + tip

print(f"CampusBite receipt for {customer}")
print(restaurant)
print("-" * 22)
print(f"{'Subtotal':<14}{subtotal:>8.2f}")
print(f"{'Tax':<14}{tax:>8.2f}")
print(f"{'Delivery fee':<14}{delivery_fee:>8.2f}")
print(f"{'Service fee':<14}{SERVICE_FEE:>8.2f}")
print(f"{'Tip':<14}{tip:>8.2f}")
print("-" * 22)
print(f"{'Total':<14}{total:>8.2f}")
placed_hour, placed_minute = 18, 42
delivered_hour, delivered_minute = 19, 19

placed = placed_hour * 60 + placed_minute
delivered = delivered_hour * 60 + delivered_minute
delivery_minutes = delivered - placed

print(f"Delivered in {delivery_minutes} minutes")
```

Output:

```
CampusBite receipt for Jordan
Pita Palace
----------------------
Subtotal         22.00
Tax               1.32
Delivery fee      3.99
Service fee       2.49
Tip               3.30
----------------------
Total            33.10
Delivered in 37 minutes
```

Things to notice:

- `:<14` left-aligns a label in 14 characters and `:>8.2f` right-aligns a number in 8 characters with two decimals. That is how the receipt lines up.
- Converting clock times to minutes since midnight turns a time difference into plain subtraction. We will do this properly with datetime objects later, but the idea stays the same.
- Notice how much is repeated for each item. In Week 2 we will store items in a list and write a function for the pricing, so this block shrinks a lot.

### Challenge

CampusBite is running a promotion: students get 10% off the subtotal. Add a `STUDENT_DISCOUNT = 0.10` constant, apply the discount before tax and tip are calculated, and add a "Discount" line to the receipt. Then answer in a Markdown cell: should the tip be based on the subtotal before or after the discount? Change the code to match your answer.

---

# Part C: Loops and Conditional Statements

## Comparisons and booleans

Comparisons produce `True` or `False`:

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `<`, `<=` | Less than, less than or equal |
| `>`, `>=` | Greater than, greater than or equal |

Combine conditions with `and`, `or` and `not`:

```python
age = 22
has_id = True
age >= 21 and has_id      # True
not has_id                # False
18 <= age < 25            # True, chained comparison
```

A classic mistake is using `=` (assignment) where `==` (comparison) is needed. Python raises a SyntaxError in an `if` line, which is helpful.

Every value has a truth value. Zero, empty strings, empty collections and `None` are falsy; almost everything else is truthy.

## if, elif, else

```python
aqi = 135

if aqi <= 50:
    category = "Good"
elif aqi <= 100:
    category = "Moderate"
elif aqi <= 150:
    category = "Unhealthy for sensitive groups"
else:
    category = "Unhealthy"

print(f"AQI {aqi}: {category}")
```

Points to notice:

- The colon at the end of each header line is required.
- Indentation (four spaces) defines the block. Python has no braces, so indentation is the structure.
- Python checks conditions from top to bottom and runs only the first block that matches. That is why the second condition can simply be `aqi <= 100` instead of `50 < aqi <= 100`.
- `else` is optional and catches everything left over.


## for loops

A `for` loop repeats a block once for each item in a sequence.

```python
for i in range(5):
    print(i)          # 0, 1, 2, 3, 4
```

`range(start, stop, step)` stops before `stop`:

```python
range(1, 6)       # 1, 2, 3, 4, 5
range(0, 20, 5)   # 0, 5, 10, 15
```

You can loop over any sequence, including strings and lists. Lists get a full treatment in Week 2; for now, a list is just an ordered collection written in square brackets.

```python
for ch in "data":
    print(ch.upper())

temps = [68, 72, 75, 71, 90, 66]
for t in temps:
    print(t)
```

## The accumulator pattern

Most summaries in data science come down to looping over values and updating a running result. Count, sum, minimum and maximum are all the same idea.

```python
temps = [68, 72, 75, 71, 90, 66, 73]

total = 0
hot_days = 0
highest = temps[0]

for t in temps:
    total += t
    if t > 80:
        hot_days += 1
    if t > highest:
        highest = t

mean = total / len(temps)
print(f"Mean: {mean:.1f}, hot days: {hot_days}, max: {highest}")
```

Output:

```
Mean: 73.6, hot days: 1, max: 90
```

## while loops

A `while` loop repeats as long as a condition stays true. Use it when you do not know in advance how many repetitions are needed.

```python
balance = 1000
years = 0
while balance < 2000:
    balance *= 1.05
    years += 1
print(f"Doubles in {years} years")   # Doubles in 15 years
```

Something inside the loop must eventually make the condition false. If not, the loop runs forever. In a notebook, stop a runaway cell with the Interrupt button or by pressing I twice in command mode.

## break and continue

`break` leaves the loop immediately. `continue` skips to the next iteration.

```python
readings = [12, 15, -1, 14, 999, 13]

for r in readings:
    if r == 999:        # sentinel value marking end of data
        break
    if r < 0:           # sensor error, skip it
        continue
    print(r)
```

Output: `12`, `15`, `14`. Sentinel values and error codes like these show up all the time in real datasets, and spotting them is part of data cleaning.

## Nested loops

A loop inside another loop runs the inner loop completely for every pass of the outer one.

```python
for row in range(1, 4):
    for col in range(1, 4):
        print(row * col, end="\t")
    print()
```

Output:

```
1	2	3
2	4	6
3	6	9
```

If the outer loop runs n times and the inner loop runs n times, the body runs n × n times. That growth becomes important when we discuss Big O and when datasets get large.

## Exercise: CampusBite's first daily report

The owners sent us yesterday's evening orders from one restaurant. We have two lists in the same order: the total for each order, and how many minutes delivery took. A cancelled order has a total of 0 and no delivery time (`None`). CampusBite promises delivery within 40 minutes.

We want a line for every order, plus the day's revenue, average delivery time and on-time rate.

```python
DELIVERY_PROMISE_MIN = 40

order_totals = [33.10, 18.45, 52.80, 0, 27.30, 41.95, 12.60, 0, 36.75]
delivery_minutes = [37, 25, 52, None, 41, 33, 28, None, 61]

revenue = 0
completed = 0
cancelled = 0
late = 0
total_minutes = 0

for i in range(len(order_totals)):
    order_no = i + 1
    amount = order_totals[i]
    minutes = delivery_minutes[i]

    if minutes is None:
        cancelled += 1
        print(f"Order {order_no}: cancelled")
        continue

    completed += 1
    revenue += amount
    total_minutes += minutes

    if minutes <= DELIVERY_PROMISE_MIN:
        status = "on time"
    elif minutes <= DELIVERY_PROMISE_MIN + 15:
        status = "late"
        late += 1
    else:
        status = "very late"
        late += 1

    print(f"Order {order_no}: ${amount:.2f}, {minutes} min, {status}")

print()
print(f"Completed orders: {completed}, cancelled: {cancelled}")
print(f"Revenue: ${revenue:.2f}")
print(f"Average delivery: {total_minutes / completed:.1f} min")
print(f"On-time rate: {(completed - late) / completed:.0%}")
```

Output:

```
Order 1: $33.10, 37 min, on time
Order 2: $18.45, 25 min, on time
Order 3: $52.80, 52 min, late
Order 4: cancelled
Order 5: $27.30, 41 min, late
Order 6: $41.95, 33 min, on time
Order 7: $12.60, 28 min, on time
Order 8: cancelled
Order 9: $36.75, 61 min, very late

Completed orders: 7, cancelled: 2
Revenue: $222.95
Average delivery: 39.6 min
On-time rate: 57%
```

Things to notice:

- `range(len(order_totals))` gives us positions 0 to 8, so we can read the same position from both lists. 
- `continue` skips cancelled orders so they do not affect revenue or averages.
- The `elif` chain bins delivery time into categories, the same idea as the AQI example.
- The average looks fine at 39.6 minutes, yet only 57% of orders were on time. An average can hide a problem; the owners need both numbers.

Now a quick while loop. If every order were worth the average, how many orders would CampusBite need to reach a $500 evening?

```python
daily_goal = 500
avg_order = revenue / completed
orders_needed = 0
projected = 0

while projected < daily_goal:
    orders_needed += 1
    projected += avg_order

print(f"Orders needed to reach ${daily_goal}: {orders_needed}")
```

Output: `Orders needed to reach $500: 16`

Save the notebook. Next week this code moves into functions and the orders become dictionaries with customers, restaurants and items.

### Challenge

The owners want to thank their fastest courier. Add code to the daily report loop that finds the fastest completed delivery and its order number, without using `min()`. Print something like `Fastest delivery: order 2 in 25 minutes`. Make sure a cancelled order can never be picked.


## Reference
- [Python Tutorial](https://www.w3schools.com/python/)
- [Python Standard Library](https://docs.python.org/3/library/index.html#library-index)
- [Learn Python](https://www.learnpython.org/)
