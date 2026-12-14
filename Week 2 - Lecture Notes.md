# CPS 285 Programming for Data Science
## Week 2: Functions, Text and Collections

This week has three parts. Part A shows how to package logic into functions so we write it once and reuse it everywhere. Part B covers strings and the text processing tools we need to clean messy values. Part C introduces lists, tuples and dictionaries, the structures that hold collections of data and that pandas and JSON build on later.

---

# Part A: Functions

## Why functions

Last week the receipt code repeated the same arithmetic for every item, and the daily report kept its logic inside one long loop. That works for nine orders. It stops working when the same calculation is needed in three notebooks, or when the tax rate changes and you have to find every place it was used.

A function is a named block of code that takes inputs, does one job and hands back a result. Functions help in four ways:

- You write the logic once and call it as often as you like.
- A good name tells the reader what happens without reading the body.
- A small function can be tested on its own with a few known inputs.
- A fix in one place fixes every caller.

In data work almost every cleaning step and every metric ends up as a function.

## Defining and calling a function

```python
def fahrenheit_to_celsius(temp_f):
    temp_c = (temp_f - 32) * 5 / 9
    return temp_c

fahrenheit_to_celsius(72)     # 22.22222222222222
fahrenheit_to_celsius(32)     # 0.0
```

- `def` starts the definition, followed by the name, the parameters in parentheses and a colon.
- The indented body runs only when the function is called.
- `return` sends a value back to the caller and ends the function right away.
- A parameter (`temp_f`) is the name inside the function. An argument (`72`) is the value passed in.

Defining a function does nothing visible. Nothing happens until you call it.

## return versus print

This is the most common mistake with new functions.

```python
def area_print(width, height):
    print(width * height)

def area_return(width, height):
    return width * height

a = area_print(3, 4)    # shows 12, but a is None
b = area_return(3, 4)   # shows nothing, b is 12
b * 2                   # 24
a * 2                   # TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

`print` shows a value to a person. `return` hands a value to the program so it can be stored, compared or used in more calculations. A function with no `return` statement returns `None`. As a rule, calculation functions return and only the top level of the notebook prints.

## Parameters, arguments and defaults

Arguments can be passed by position or by name:

```python
def describe(name, city, year):
    return f"{name} from {city}, graduating in {year}"

describe("Ana", "Flint", 2027)                    # by position
describe(year=2027, name="Ana", city="Flint")     # by keyword, any order
```

Keyword arguments make calls easier to read when a function takes several numbers. Compare `order_total(22.00, 3.99, 20)` with `order_total(22.00, 3.99, tip_percent=20)`.

A default value makes a parameter optional:

```python
def round_price(value, digits=2):
    return round(value, digits)

round_price(3.14159)       # 3.14
round_price(3.14159, 3)    # 3.142
```

Parameters with defaults must come after the ones without. Never use a mutable value such as an empty list as a default; it is created once and shared between calls. Use `None` and create the list inside the function instead.

## Returning more than one value

A function can return several values separated by commas. Python packs them into a tuple, and the caller can unpack them into separate names.

```python
def min_max(values):
    smallest = values[0]
    largest = values[0]
    for v in values:
        if v < smallest:
            smallest = v
        if v > largest:
            largest = v
    return smallest, largest

low, high = min_max([68, 72, 75, 71, 90, 66])
print(low, high)     # 66 90
```

## Scope

Variables created inside a function are local. They exist only while the function runs and are invisible outside it.

```python
def add_tax(price):
    tax = price * 0.06
    return price + tax

add_tax(10)    # 10.6
tax            # NameError: name 'tax' is not defined
```

A function can read a variable defined at the top level of the notebook, which is how constants like `TAX_RATE` are used. Avoid changing top-level variables from inside a function. If a function needs a value, pass it in; if the caller needs a result, return it. Functions that only depend on their inputs are much easier to test and reuse.

## Docstrings and type hints

A docstring is a string on the first line of the body that explains what the function does. Type hints describe the expected types. Neither changes how the code runs, but both make the function easier to use, and VS Code shows them when you hover over a call.

```python
def bmi(weight_kg: float, height_m: float) -> float:
    """Return body mass index rounded to one decimal place."""
    return round(weight_kg / height_m ** 2, 1)

help(bmi)
```

## Built-in functions worth knowing

| Function | Example | Result |
|---|---|---|
| `len` | `len("data")` | `4` |
| `sum` | `sum([3, 4, 5])` | `12` |
| `min`, `max` | `max([3, 9, 4])` | `9` |
| `round` | `round(3.14159, 2)` | `3.14` |
| `abs` | `abs(-7)` | `7` |
| `sorted` | `sorted([3, 1, 2])` | `[1, 2, 3]` |
| `isinstance` | `isinstance(3.5, float)` | `True` |

Before writing a function, check whether Python already has one. Built-ins are tested, fast and familiar to everyone who reads your code.

## Small anonymous functions: lambda

A `lambda` is a one-line function without a name. It is mostly used when another function needs a short rule, such as a sort key.

```python
words = ["pandas", "sql", "python", "r"]
sorted(words, key=lambda w: len(w))     # ['r', 'sql', 'pandas', 'python']
```

If the logic needs more than one expression or deserves a name, write a normal `def`.

## Exercise: CampusBite pricing functions

Last week we priced Jordan's order with a block of variables and computed delivery time by hand. CampusBite will price thousands of orders, so the logic needs to live in functions. Create `week02_campusbite.ipynb` in the `campusbite` folder and start with the constants and three functions.

```python
TAX_RATE = 0.06
SERVICE_FEE = 2.49
DELIVERY_PROMISE_MIN = 40


def order_total(subtotal, delivery_fee, tip_percent=15):
    """Return the full price of an order, rounded to cents."""
    tax = subtotal * TAX_RATE
    tip = subtotal * tip_percent / 100
    return round(subtotal + tax + delivery_fee + SERVICE_FEE + tip, 2)


def to_minutes(hour, minute):
    """Convert a clock time to minutes since midnight."""
    return hour * 60 + minute


def delivery_status(minutes):
    """Label a delivery time against the 40 minute promise."""
    if minutes <= DELIVERY_PROMISE_MIN:
        return "on time"
    elif minutes <= DELIVERY_PROMISE_MIN + 15:
        return "late"
    return "very late"
```

Now test them against values we already know from Week 1:

```python
jordan_subtotal = 9.75 * 2 + 2.50 * 1
print(order_total(jordan_subtotal, 3.99))                  # 33.1
print(order_total(jordan_subtotal, 3.99, tip_percent=20))  # 34.2
print(order_total(18.40, 2.99, 0))                         # 24.98

minutes = to_minutes(19, 19) - to_minutes(18, 42)
print(minutes, delivery_status(minutes))                   # 37 on time

for m in [25, 41, 61]:
    print(f"{m} min: {delivery_status(m)}")
```

Output:

```
33.1
34.2
24.98
37 on time
25 min: on time
41 min: late
61 min: very late
```

Things to notice:

- Jordan's total matches last week's receipt, so the function is correct for at least one known case. Checking a new function against an answer you already trust is a simple and powerful habit.
- `33.1` prints without the trailing zero because it is a number. Formatting to two decimals belongs in the code that displays it, for example `f"{total:.2f}"`.
- `delivery_status` has no `else`. Each `return` ends the function, so the last line only runs when both conditions failed.
- `tip_percent=15` lets most calls skip the tip, while `tip_percent=20` makes an unusual tip obvious to the reader.

### Challenge

Add a `discount=0` parameter to `order_total` that takes a fraction such as `0.10`. Apply it to the subtotal before tax and tip. Then write `delivery_minutes(placed_hour, placed_minute, delivered_hour, delivered_minute)` that calls `to_minutes` and also works when an order placed at 23:50 is delivered at 00:20 (the answer should be 30, not -1410).

---

# Part B: Strings and Text Processing

## Why text matters

Most real datasets contain text: names, addresses, categories, comments, timestamps stored as strings. Text is also where data is messiest. The same restaurant can appear as "Pita Palace", "pita palace " and "PITA-PALACE", and to a computer those are three different values. Cleaning text is a daily task for any data team.

## Strings are sequences

A string is an ordered sequence of characters, so it supports indexing and slicing. Positions start at 0, and negative positions count from the end.

```python
code = "CPS285"
code[0]       # 'C'
code[-1]      # '5'
code[0:3]     # 'CPS'
code[3:]      # '285'
code[:-1]     # 'CPS28'
code[::-1]    # '582SPC'
len(code)     # 6
```

| Slice | Meaning |
|---|---|
| `s[a:b]` | From position a up to, but not including, b |
| `s[:b]` | From the start up to b |
| `s[a:]` | From a to the end |
| `s[-n:]` | The last n characters |
| `s[::step]` | Every step-th character |

Slicing never raises an error for positions that are out of range; it simply returns what exists. Indexing a single position that does not exist raises an `IndexError`.

## Strings are immutable

You cannot change a string in place. Every string method returns a new string, so assign the result if you want to keep it.

```python
name = "  ana  "
name.strip()          # returns 'ana'
print(name)           # still '  ana  '
name = name.strip()   # now name is 'ana'
```

Forgetting to assign the result is a very common reason why "cleaning did nothing".

## Common string methods

| Method | Example | Result |
|---|---|---|
| `lower()`, `upper()` | `"Data".lower()` | `'data'` |
| `title()` | `"pita palace".title()` | `'Pita Palace'` |
| `capitalize()` | `"pita PALACE".capitalize()` | `'Pita palace'` |
| `strip()` | `"  hi  ".strip()` | `'hi'` |
| `replace(old, new)` | `"a-b-c".replace("-", " ")` | `'a b c'` |
| `startswith`, `endswith` | `"report.csv".endswith(".csv")` | `True` |
| `find(sub)` | `"data science".find("sci")` | `5` |
| `count(sub)` | `"banana".count("a")` | `3` |
| `isdigit()` | `"2027".isdigit()` | `True` |

`strip` also has `lstrip` and `rstrip` versions, and it can remove characters other than spaces: `"$12.50".strip("$")` gives `'12.50'`. `find` returns `-1` when the text is not found. To simply check whether one string contains another, use `in`:

```python
"sci" in "data science"      # True
"Sci" in "data science"      # False, comparisons are case sensitive
```

## split and join

`split` breaks a string into a list of pieces. With no argument it splits on any run of whitespace and drops empty pieces. With an argument it splits on exactly that separator.

```python
"  big   data  ".split()             # ['big', 'data']
"Flint,MI,48502".split(",")          # ['Flint', 'MI', '48502']
"18:42".split(":")                   # ['18', '42']
```

`join` does the opposite. It is called on the separator, which surprises most people at first.

```python
words = ["big", "data"]
" ".join(words)       # 'big data'
"-".join(words)       # 'big-data'
```

Together, `" ".join(text.split())` collapses any amount of extra whitespace into single spaces. It is one of the most useful one-liners in text cleaning.

## Chaining methods

Because each method returns a new string, calls can be chained from left to right:

```python
raw = "  PITA-palace  "
clean = raw.strip().replace("-", " ").title()
print(clean)    # Pita Palace
```

Keep chains short enough to read. If a cleaning rule needs more than three or four steps, put it in a function with a clear name.

## Format specifiers

f-strings from Week 1 accept a format spec after a colon. These cover most reporting needs:

| Spec | Example | Result |
|---|---|---|
| `.2f` | `f"{3.14159:.2f}"` | `'3.14'` |
| `,.2f` | `f"{1234567.8:,.2f}"` | `'1,234,567.80'` |
| `.0%` | `f"{0.571:.0%}"` | `'57%'` |
| `>8` | `f"{'Tax':>8}"` | `'     Tax'` |
| `<8` | `f"{'Tax':<8}"` | `'Tax     '` |
| `03d` | `f"{7:03d}"` | `'007'` |

## Special characters

A backslash starts an escape sequence: `\n` is a new line and `\t` is a tab. Windows paths are full of backslashes, so use a raw string, which ignores escapes, or forward slashes:

```python
print("Name:\tAna\nCity:\tFlint")
path = r"C:\cps285\data\orders.csv"
```

## Exercise: cleaning CampusBite text

The CampusBite app lets restaurants type their own menu item names, and customers type their own addresses. The result is messy. The owners cannot count how many falafel wraps they sell because the same item appears in four spellings. Delivery times also arrive as text like `"18:42"` rather than separate hour and minute numbers.

Add a new section to the notebook with three cleaning functions. `to_minutes` comes from Part A.

```python
def parse_time(text):
    """Turn a time string like '18:42' into minutes since midnight."""
    hour, minute = text.strip().split(":")
    return to_minutes(int(hour), int(minute))


def clean_item_name(raw):
    """Standardize a menu item name: no dashes, single spaces, title case."""
    text = raw.replace("-", " ").replace("_", " ")
    return " ".join(text.split()).title()


def clean_address(raw):
    """Standardize a delivery address and abbreviate common words."""
    words = raw.replace(".", "").replace(",", " ").split()
    cleaned = []
    for word in words:
        word = word.capitalize()
        if word == "Street":
            word = "St"
        elif word == "Avenue":
            word = "Ave"
        elif word == "Apartment":
            word = "Apt"
        cleaned.append(word)
    return " ".join(cleaned)
```

Test them on real examples from the app:

```python
raw_items = ["  falafel WRAP ", "Falafel-wrap", "falafel   wrap", "MINT_LEMONADE"]
for raw in raw_items:
    print(f"{raw!r:20} -> {clean_item_name(raw)}")

raw_addresses = ["412 s. washington street, apartment 3",
                 "  1200 E CAMPUS DR  ",
                 "88 college avenue apt 2nd floor"]
for raw in raw_addresses:
    print(clean_address(raw))

print(parse_time("19:19") - parse_time("18:42"))
```

Output:

```
'  falafel WRAP '    -> Falafel Wrap
'Falafel-wrap'       -> Falafel Wrap
'falafel   wrap'     -> Falafel Wrap
'MINT_LEMONADE'      -> Mint Lemonade
412 S Washington St Apt 3
1200 E Campus Dr
88 College Ave Apt 2nd Floor
37
```

Things to notice:

- Four spellings of one item became one value. Without this step, any count of items sold would be wrong.
- `hour, minute = text.strip().split(":")` splits the string into two pieces and unpacks them in one line. The pieces are still strings, so `int()` converts them before the math.
- `clean_address` uses `capitalize()` on each word instead of `title()` on the whole string. `"2nd".title()` gives `'2Nd'` because `title` capitalizes any letter that follows a digit. Small surprises like this are why every cleaning function needs testing on real examples.
- `{raw!r:20}` prints the original value with its quotes in a 20 character column, so the hidden spaces are visible.

### Challenge

Customers type phone numbers in many forms: `"(989) 555-0142"`, `"989.555.0142"`, `"9895550142"` and `" 989 555 0142 "`. Write `clean_phone(raw)` that keeps only the digits and returns the number in the form `989-555-0142`. If the result does not have exactly 10 digits, return `None` so the bad value is easy to find later.

---

# Part C: Lists, Tuples and Dictionaries

## Lists

A list is an ordered, changeable collection. It can hold any types, though in data work a list usually holds values of one kind.

```python
temps = [68, 72, 75, 71, 90]
temps[0]        # 68
temps[-1]       # 90
temps[1:3]      # [72, 75]
len(temps)      # 5
75 in temps     # True
```

Indexing and slicing work exactly as they do for strings. The difference is that lists are mutable, so they can change in place.

## Changing a list

| Operation | Example | Effect |
|---|---|---|
| `append(x)` | `temps.append(66)` | Adds 66 at the end |
| `insert(i, x)` | `temps.insert(0, 60)` | Adds 60 at position 0 |
| `extend(other)` | `temps.extend([70, 73])` | Adds every item of another list |
| `remove(x)` | `temps.remove(90)` | Removes the first 90 |
| `pop()` | `temps.pop()` | Removes and returns the last item |
| `lst[i] = x` | `temps[0] = 69` | Replaces the item at position 0 |
| `sort()` | `temps.sort()` | Sorts the list in place |

There are two ways to sort. `lst.sort()` changes the list and returns `None`. `sorted(lst)` returns a new sorted list and leaves the original alone. Both accept `reverse=True` and a `key` function.

```python
scores = [88, 92, 75]
ranked = sorted(scores, reverse=True)   # [92, 88, 75], scores unchanged
scores = scores.sort()                  # bug: scores is now None
```

## Building lists with loops and comprehensions

The accumulator pattern from Week 1 often builds a list:

```python
temps_f = [68, 72, 75, 71, 90]
temps_c = []
for t in temps_f:
    temps_c.append(round((t - 32) * 5 / 9, 1))
```

A list comprehension does the same in one readable line:

```python
temps_c = [round((t - 32) * 5 / 9, 1) for t in temps_f]
hot = [t for t in temps_f if t > 80]          # [90]
```

Read it as "this expression, for each item, if this condition". Comprehensions are the plain Python version of the transform and filter steps. Use a regular loop when the logic needs several steps.

## Copies and aliases

Assigning a list to a new name does not copy it. Both names point to the same list.

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)          # [1, 2, 3, 4]

c = a.copy()      # a real, separate copy
c.append(5)
print(a)          # [1, 2, 3, 4]
```

This matters when a function receives a list. If it calls `append` or `sort` on its parameter, the caller's list changes too.

## Tuples

A tuple is an ordered collection that cannot change after it is created. Use one for a small, fixed group of related values, like a coordinate or a record that should not be edited.

```python
point = (42.33, -83.05)
lat, lon = point          # unpacking
point[0]                  # 42.33
point[0] = 0              # TypeError: 'tuple' object does not support item assignment
```

Tuples appear all over Python, often without parentheses. Returning `smallest, largest` in Part A returned a tuple. Two built-ins produce tuples that make loops cleaner:

```python
names = ["Ana", "Ben", "Cy"]
scores = [91, 78, 85]

for i, name in enumerate(names, start=1):
    print(i, name)               # 1 Ana, 2 Ben, 3 Cy

for name, score in zip(names, scores):
    print(f"{name}: {score}")    # Ana: 91, Ben: 78, Cy: 85
```

`enumerate` gives position and value together, and `zip` walks several lists side by side. Both replace the `range(len(...))` pattern from last week.

## Dictionaries

A dictionary maps keys to values. Instead of remembering that position 2 holds the city, you look it up by name.

```python
student = {"name": "Ana", "major": "Data Science", "gpa": 3.7}

student["name"]              # 'Ana'
student["gpa"] = 3.8         # update a value
student["year"] = 2027       # add a new key
"major" in student           # True, checks keys
student.get("email")         # None instead of an error
student.get("email", "n/a")  # 'n/a'
student["email"]             # KeyError: 'email'
```

Keys must be unique and immutable, so strings, numbers and tuples work as keys but lists do not. Values can be anything, including lists and other dictionaries.

Loop over a dictionary with `items()` to get each key and value together:

```python
for key, value in student.items():
    print(f"{key}: {value}")
```

## Counting with a dictionary

Counting how often each value appears is one of the most common tasks in data analysis. A dictionary with `get` handles it in two lines:

```python
majors = ["CS", "Data Science", "CS", "Math", "Data Science", "CS"]

counts = {}
for m in majors:
    counts[m] = counts.get(m, 0) + 1

print(counts)    # {'CS': 3, 'Data Science': 2, 'Math': 1}
```

`counts.get(m, 0)` returns the current count, or 0 the first time a value is seen. 

## Nesting: records as dictionaries

Real records combine these structures. A list of dictionaries, where each dictionary can hold its own lists, is the shape of almost every JSON API response.

```python
course = {
    "code": "CPS 285",
    "credits": 3,
    "topics": ["Python", "pandas", "NoSQL"],
    "instructor": {"name": "Dr. Lee", "office": "PE 210"},
}

course["topics"][1]            # 'pandas'
course["instructor"]["name"]   # 'Dr. Lee'
```

Read nested access from left to right: take the value under `"instructor"`, then from that dictionary take `"name"`. 

## Choosing a structure

| Structure | Ordered | Changeable | Access by | Use it for |
|---|---|---|---|---|
| list | Yes | Yes | Position | A sequence of similar values |
| tuple | Yes | No | Position | A small fixed group of values |
| dict | Insertion order | Yes | Key | A record, or a lookup from key to value |

## Exercise: CampusBite orders as records

Last week the daily report used two parallel lists, `order_totals` and `delivery_minutes`, matched by position. That design breaks easily: sort one list and forget the other, and every order gets the wrong delivery time. It also has nowhere to store the customer, the restaurant or the items.

Now each order becomes a dictionary that keeps everything about it together, with its items as a list of dictionaries. The data below is an evening of orders as the app sends it, messy item names included.

```python
orders = [
    {"id": 101, "customer": "Jordan", "restaurant": "Pita Palace",
     "items": [{"name": "falafel WRAP", "price": 9.75, "qty": 2},
               {"name": "mint_lemonade", "price": 2.50, "qty": 1}],
     "delivery_fee": 3.99, "tip_percent": 15,
     "placed": "18:42", "delivered": "19:19", "status": "delivered"},
    {"id": 102, "customer": "Priya", "restaurant": "Noodle Nook",
     "items": [{"name": "Pad Thai", "price": 12.50, "qty": 1},
               {"name": "spring-rolls", "price": 5.25, "qty": 1}],
     "delivery_fee": 2.99, "tip_percent": 18,
     "placed": "18:50", "delivered": "19:22", "status": "delivered"},
    {"id": 103, "customer": "Marcus", "restaurant": "Pita Palace",
     "items": [{"name": "Falafel Wrap ", "price": 9.75, "qty": 1},
               {"name": "hummus bowl", "price": 11.25, "qty": 1}],
     "delivery_fee": 3.99, "tip_percent": 10,
     "placed": "19:05", "delivered": "19:58", "status": "delivered"},
    {"id": 104, "customer": "Elena", "restaurant": "Slice Society",
     "items": [{"name": "pepperoni slice", "price": 4.50, "qty": 3}],
     "delivery_fee": 1.99, "tip_percent": 15,
     "placed": "19:15", "delivered": None, "status": "cancelled"},
    {"id": 105, "customer": "Sam", "restaurant": "Noodle Nook",
     "items": [{"name": "PAD THAI", "price": 12.50, "qty": 2}],
     "delivery_fee": 2.99, "tip_percent": 20,
     "placed": "19:30", "delivered": "20:34", "status": "delivered"},
    {"id": 106, "customer": "Aisha", "restaurant": "Slice Society",
     "items": [{"name": "Pepperoni  Slice", "price": 4.50, "qty": 2},
               {"name": "garlic knots", "price": 3.75, "qty": 1}],
     "delivery_fee": 1.99, "tip_percent": 15,
     "placed": "19:40", "delivered": "20:08", "status": "delivered"},
]
```

One more small function computes the subtotal from the item list:

```python
def order_subtotal(order):
    """Add up price times quantity for every item in an order."""
    return sum([item["price"] * item["qty"] for item in order["items"]])
```

Now the report. It reuses every function from Parts A and B:

```python
revenue = 0
times = []
item_counts = {}
revenue_by_restaurant = {}

for order in orders:
    if order["status"] == "cancelled":
        print(f"Order {order['id']}: cancelled")
        continue

    total = order_total(order_subtotal(order), order["delivery_fee"], order["tip_percent"])
    minutes = parse_time(order["delivered"]) - parse_time(order["placed"])
    times.append(minutes)
    revenue += total

    name = order["restaurant"]
    revenue_by_restaurant[name] = revenue_by_restaurant.get(name, 0) + total

    for item in order["items"]:
        item_name = clean_item_name(item["name"])
        item_counts[item_name] = item_counts.get(item_name, 0) + item["qty"]

    print(f"Order {order['id']}: {order['customer']:<7} ${total:>6.2f}  "
          f"{minutes} min, {delivery_status(minutes)}")

on_time = [m for m in times if m <= DELIVERY_PROMISE_MIN]

print()
print(f"Completed: {len(times)} of {len(orders)}")
print(f"Revenue: ${revenue:.2f}")
print(f"Average delivery: {sum(times) / len(times):.1f} min")
print(f"On-time rate: {len(on_time) / len(times):.0%}")
print()
for name, amount in revenue_by_restaurant.items():
    print(f"{name:<14}${amount:>7.2f}")
print()
print(item_counts)
```

Output:

```
Order 101: Jordan  $ 33.10  37 min, on time
Order 102: Priya   $ 27.49  32 min, on time
Order 103: Marcus  $ 30.84  53 min, late
Order 104: cancelled
Order 105: Sam     $ 36.98  64 min, very late
Order 106: Aisha   $ 19.91  28 min, on time

Completed: 5 of 6
Revenue: $148.32
Average delivery: 42.8 min
On-time rate: 60%

Pita Palace   $  63.94
Noodle Nook   $  64.47
Slice Society $  19.91

{'Falafel Wrap': 3, 'Mint Lemonade': 1, 'Pad Thai': 3, 'Spring Rolls': 1, 'Hummus Bowl': 1, 'Pepperoni Slice': 2, 'Garlic Knots': 1}
```

Things to notice:

- The loop reads `for order in orders` instead of `for i in range(len(...))`. Each order carries its own data, so nothing can get out of sync.
- `order['id']` inside the f-string uses single quotes because the f-string itself uses double quotes.
- The cancelled order has `None` for its delivery time. Checking `status` first with `continue` keeps that `None` away from `parse_time`.
- `clean_item_name` from Part B is what makes the item counts right. Without it, "falafel WRAP" and "Falafel Wrap " would be counted as two different items.
- Two dictionaries answered two new questions, revenue per restaurant and units per item, with the same counting pattern.
- Noodle Nook brings in the most money but also had the very late delivery. Questions like that come up constantly once data sits in proper records.

### Challenge

The owners want a summary per restaurant, not just revenue. Build a nested dictionary `restaurant_summary` where each restaurant maps to its own dictionary with `"orders"`, `"revenue"` and `"late"` (completed orders that were not on time). Then find the best-selling item from `item_counts` without using `max()`. Two items are tied this evening, so your code should report both.


## Reference
- [Python Functions](https://www.w3schools.com/python/python_functions.asp)
- [Python Strings](https://www.w3schools.com/python/python_strings.asp)
- [Python Dictionaries](https://www.w3schools.com/python/python_dictionaries.asp)
- [Defining Functions (Python Tutorial)](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
- [Data Structures (Python Tutorial)](https://docs.python.org/3/tutorial/datastructures.html)
- [String Methods](https://docs.python.org/3/library/stdtypes.html#string-methods)
- [Learn Python: Functions](https://www.learnpython.org/en/Functions)
