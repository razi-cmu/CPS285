# CPS 285 Programming for Data Science
## Week 9: NoSQL and MongoDB

This week has three parts. Part A explains what NoSQL databases are, how to shape data into documents, and what the group project asks of you. Part B sets up a free MongoDB database in the cloud, then stores and changes documents from Python. Part C is about asking questions: filters, nested fields, lists and sorting.

In each part we go through the ideas first and then write the CampusBite exercise together. The other examples, about books in a campus library, are for you to run on your own. The Optional Reading at the end goes further, and none of the exercises depend on it.

---

# Part A: NoSQL and the Group Project

## Why files are not enough

So far our data has lived in CSV and JSON files. That works for one person analyzing a finished dataset. It breaks down when an app is running:

- Two people save the same file at once, and one of the changes is lost.
- Changing one record means rewriting the whole file.
- Finding one record means reading all of them.
- The file has to fit on one computer, and usually in its memory.

A database is a program that solves these problems. It runs as a server, keeps the data on disk, and answers requests from many clients at the same time.

## Relational databases

The most common kind is the relational database, such as PostgreSQL, MySQL or SQLite. Data lives in tables with fixed columns, tables are linked by keys, and you ask questions in a language called SQL. You already know the ideas from pandas: a table is like a DataFrame, and a SQL join does what `merge` did in Week 6 (Part B, "Joining tables with merge").

The columns and their types form the schema, which you declare before storing anything. That is a strength when every record looks the same, as in payroll or course registration. It gets in the way when records differ, or when one thing you think of as a unit is spread over many tables.

## What NoSQL means

NoSQL is an umbrella name for databases that do not use the relational table model. It is usually read as "not only SQL". Most of them were built in the 2000s for large websites, which needed three things:

- A flexible schema, so that a new feature can add a field without changing old records.
- Storage that matches the objects in the code, so that one page of an app needs one read.
- Growth by adding more ordinary computers and splitting the data among them (scaling out), instead of buying a bigger computer (scaling up).

## Four families

![The four families of NoSQL databases](figures/nosql_families.png)

| Family | One record is | Good for | Examples |
|---|---|---|---|
| Document | A JSON-like document | App data with varied, nested records | MongoDB, Firestore |
| Key-value | A value found by its key | Very fast lookups, sessions, caches | Redis, DynamoDB |
| Wide-column | A row whose columns can differ, grouped by a key | Huge volumes of writes, such as sensor data | Cassandra, HBase |
| Graph | A node or a link between nodes | Friends of friends, routes, fraud rings | Neo4j |

The families differ in what they make easy. A key-value store is extremely fast if you know the key and nearly useless if you do not. A graph database follows links well but is an odd place to keep a sales history.

## What you give up

Flexibility and scale have a price, and it is worth knowing before you choose.

Relational databases are known for transactions: a group of changes either all happen or none do. Moving money between two accounts is the standard example. Many NoSQL systems promise this only within a single record. MongoDB always changes one document as a unit, and it can do transactions over several documents, but they cost more and a good design rarely needs them.

When data is copied to several computers, a read may reach a copy that has not received the latest change yet. If the copies are allowed to disagree for a moment, the system is called eventually consistent. That is fine for a like counter and unacceptable for a bank balance. In a network failure a distributed database has to choose between refusing some requests and giving possibly outdated answers. This is known as the CAP theorem.

Finally, a flexible schema does not remove the schema. It moves the work of checking it from the database into your code.

## Documents

We will use a document database. A document is what Week 4 (Part A, "Schema-free data") called a JSON object: keys and values, where a value can be a list or another object. Here is one book from a campus library:

```python
book = {
    "title": "Python for Data Analysis",
    "authors": ["Wes McKinney"],
    "year": 2022,
    "publisher": {"name": "O'Reilly", "country": "US"},
    "topics": ["python", "pandas"],
    "copies": 4,
    "reviews": [{"student": "Ana", "stars": 5}, {"student": "Ben", "stars": 4}],
}
```

In a relational database the same book needs several tables, because a cell holds one value and a book can have many authors, topics and reviews:

![One book as five linked tables and as one document](figures/tables_vs_document.png)

To show the page for this book, the relational version joins five tables. The document version reads one document. The terms line up like this:

| Relational | MongoDB | pandas |
|---|---|---|
| database | database | a folder of files |
| table | collection | DataFrame |
| row | document | row |
| column | field | column |
| primary key | `_id` | a unique id column |
| join | embedded data, or a second query | `merge` |

## Embed or reference

The main design decision in a document database is what goes inside a document. You can embed related data, as with the reviews above, or store it in its own collection and keep only an id, which is called a reference.

```python
embedded = {"title": "Fluent Python", "publisher": {"name": "O'Reilly", "country": "US"}}

publisher = {"_id": "P01", "name": "O'Reilly", "country": "US"}
referenced = {"title": "Fluent Python", "publisher_id": "P01"}
```

| Question | Embed if | Reference if |
|---|---|---|
| Is it read together with the parent? | Almost always | Rarely |
| How many are there? | A few, with a natural limit | Many, or growing without end |
| Does it change on its own? | Seldom | Often, and every copy must change |
| Is it shared by many parents? | No, or a copy is fine | Yes, and it must stay the same everywhere |

A MongoDB document can be at most 16 MB. Long before that limit, a document that grows forever becomes slow to read, so do not embed a list with no natural end. A book's authors can be embedded. Every loan of that book over twenty years should be a collection of its own.

Start from the questions your app or analysis will ask, then shape documents so that the frequent ones need one read. In a relational design you start from the data, and here you start from its use.


## Exercise: designing a CampusBite order document

CampusBite's app is outgrowing its files. The owners want the orders in a database that the app, the kitchens and the support team can use at the same time. Before opening an account anywhere, we decide what one order looks like as a document.

Create `week09_campusbite.ipynb` in the `campusbite` folder. You need `data/orders.json`, which you downloaded for the Week 4 Part A exercise, "Reading the CampusBite app feed".

Step 1. Load the orders and look at one:

```python
import json

with open("data/orders.json", encoding="utf-8") as f:
    raw_orders = json.load(f)["orders"]

order = raw_orders[0]
print(len(raw_orders))
print(json.dumps(order, indent=2))
```

Output:

```
316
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
    {
      "name": "Pepperoni Slice",
      "price": 4.5,
      "qty": 2
    }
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

Step 2. The order carries a copy of each item's price. A teammate says that this is wasteful, because the menu has the price already, so the order could just refer to the menu. Test the idea: Slice Society raises the Cheese Slice from $3.95 to $4.50, and we add up the February order both ways.

```python
menu_price = {"Cheese Slice": 4.50, "Pepperoni Slice": 4.50}

embedded = sum(i["price"] * i["qty"] for i in order["items"])
referenced = sum(menu_price[i["name"]] * i["qty"] for i in order["items"])
print(f"Price stored in the order: ${embedded:.2f}")
print(f"Price looked up on the menu: ${referenced:.2f}")
```

Output:

```
Price stored in the order: $16.90
Price looked up on the menu: $18.00
```

Step 3. Prepare the order for a database. Use the order number as the unique `_id`, and turn the two time strings into real `datetime` values, so that they can be compared as times. Save this as `documents.py` in the `campusbite` folder:

```python
"""Shape CampusBite records into documents for the database."""
from datetime import datetime


def prepare_order(order):
    """Return a copy of an app order with _id and real datetimes."""
    doc = {"_id": order["order_id"], **order}
    del doc["order_id"]
    for key in ["placed_at", "delivered_at"]:
        if doc.get(key):
            doc[key] = datetime.fromisoformat(doc[key])
    return doc
```

Then check it in the notebook:

```python
from documents import prepare_order

doc = prepare_order(order)
print(list(doc))
print(doc["_id"], repr(doc["placed_at"]))
```

Output:

```
['_id', 'placed_at', 'delivered_at', 'status', 'customer', 'restaurant', 'items', 'payment', 'courier', 'rating']
4001 datetime.datetime(2027, 2, 1, 17, 0, 23)
```

Things to notice:

- The customer, the restaurant, the items and the courier are all read together with the order, and there are only a few of each. That is why they are embedded.
- Looking up the price changes the past. The customer paid the old price, so the copy in the order is correct and not a waste.
- `{"_id": ..., **order}` builds a new dictionary with `_id` first, followed by everything in `order`. The original is not changed.
- A cancelled order has `None` in `delivered_at`, and the `if` leaves it alone.

### Challenge

The app has a "My account" page with the customer's name and their three most recent orders. Write `account_document(customer_id, orders)`, which builds one document for this page with only the order number, restaurant name and time of each recent order. Try it on `"C008"`. Then write two sentences: why three orders are safe to embed, and why all of them would not be.

---

# Part B: MongoDB with Python

## MongoDB and Atlas

MongoDB is the most widely used document database. Its company runs a cloud service called Atlas, which has a free cluster that is more than enough for this course. A cluster is a group of servers that hold copies of the same data. The free one has three servers, 0.5 GB of storage, and runs MongoDB 8.0.

![From a notebook to a document in Atlas](figures/atlas_hierarchy.png)

Your notebook talks to the cluster through a driver, a Python package that turns method calls into database requests. A cluster holds databases, a database holds collections, and a collection holds documents.

## Creating a free cluster

We do this together. The labels may move a little over time, but the steps stay the same:

1. Sign up at [mongodb.com/cloud/atlas/register](https://www.mongodb.com/cloud/atlas/register) and finish the welcome questions.
2. On the Project Overview page, click Create. Choose the free option (M0), a provider and a region near you, and a name such as `cps285`. Click Create.
3. Create a database user with a username and a password. This is not your Atlas login. It is the account your code uses. Letters and digits only will save you trouble later. Copy the password now.
4. Add your current IP address to the access list. Atlas refuses connections from any address that is not on it.
5. On the cluster, click Connect, then Drivers, then Python. Copy the connection string.

Your address changes when you move between home and campus, so you may need to add a new one. If campus addresses keep changing, `0.0.0.0/0` allows every address. Then the password is the only protection, so use it only for practice data. A free cluster is paused after 30 days without a connection, and you can resume it from the Atlas page.

## Keeping the password out of the notebook

The connection string looks like this:

```
mongodb+srv://ana:<password>@cps285.ab1cd.mongodb.net/
```

It contains a password, so it must never appear in a notebook that you share or push to GitHub. Bots search public repositories for exactly this. Put it in a file called `.env` next to your notebook instead:

```
MONGODB_URI="mongodb+srv://ana:myRealPassword@cps285.ab1cd.mongodb.net/"
```

Then add a line with `.env` to the file `.gitignore`, so that git skips it. If a password does leak, change it in Atlas. Deleting the commit is not enough.

If the password contains characters such as `@`, `/` or `:`, they must be escaped, for example `@` as `%40`. `urllib.parse.quote_plus` does this for you.

## Connecting

Install the driver and a small package that reads `.env` files, in the terminal:

```
pip install pymongo python-dotenv
```

```python
import os
from dotenv import load_dotenv
from pymongo import MongoClient

load_dotenv()
client = MongoClient(os.environ["MONGODB_URI"])
print(client.admin.command("ping")["ok"])
```

Output:

```
1.0
```

`load_dotenv` copies the lines of `.env` into the program's environment, and `os.environ` reads them like a dictionary. Creating a `MongoClient` does not wait for the server, so a wrong password shows up only at the first real request. `ping` is a cheap request that tests the connection. Create one client per notebook and reuse it.

| Error | Usual cause |
|---|---|
| `KeyError: 'MONGODB_URI'` | `.env` is missing, misspelled or in another folder |
| `OperationFailure: bad auth` | Wrong username or password, or `<password>` was never replaced |
| `ServerSelectionTimeoutError` | Your IP address is not on the access list, the network blocks MongoDB, or the cluster is paused |

## Databases and collections

```python
db = client["library"]
books = db["books"]
print(books.count_documents({}))
```

Output:

```
0
```

Nothing was created yet. MongoDB makes a database and a collection when the first document goes in. That is convenient, but it also means a typo such as `db["boks"]` gives you an empty collection and no error.

## Inserting documents

`insert_one` stores a dictionary, such as the `book` from Part A:

```python
result = books.insert_one(book)
print(type(result.inserted_id))
print(books.find_one()["title"])
```

Output:

```
<class 'bson.objectid.ObjectId'>
Python for Data Analysis
```

Every document needs an `_id` that is unique in its collection. We gave none, so the driver created an `ObjectId`, a 12-byte value that also contains the creation time. If your records already have a natural unique key, use it as `_id`.

`insert_many` takes a list. These books do not all have the same fields:

```python
more_books = [
    {"title": "Fluent Python", "authors": ["Luciano Ramalho"], "year": 2022,
     "publisher": {"name": "O'Reilly", "country": "US"}, "topics": ["python"],
     "copies": 2, "reviews": [{"student": "Cy", "stars": 5}]},
    {"title": "Introduction to Algorithms", "authors": ["Cormen", "Leiserson", "Rivest", "Stein"], "year": 2022,
     "publisher": {"name": "MIT Press", "country": "US"}, "topics": ["algorithms"],
     "copies": 3, "reviews": [{"student": "Ana", "stars": 2}, {"student": "Di", "stars": 5}]},
    {"title": "Storytelling with Data", "authors": ["Cole Nussbaumer Knaflic"], "year": 2015,
     "publisher": {"name": "Wiley", "country": "US"}, "topics": ["visualization", "communication"],
     "copies": 1, "reviews": [{"student": "Ben", "stars": 5}, {"student": "Di", "stars": 4}]},
    {"title": "Weapons of Math Destruction", "authors": ["Cathy O'Neil"], "year": 2016,
     "publisher": {"name": "Crown", "country": "US"}, "topics": ["ethics"],
     "copies": 0, "ebook": True},
    {"title": "Deep Learning", "authors": ["Goodfellow", "Bengio", "Courville"], "year": 2016,
     "publisher": {"name": "MIT Press", "country": "US"}, "topics": ["machine learning", "math"],
     "copies": 2, "ebook": True, "reviews": [{"student": "Eli", "stars": 3}]},
    {"title": "Python Data Science Handbook", "authors": ["Jake VanderPlas"], "year": 2023,
     "publisher": {"name": "O'Reilly", "country": "US"}, "topics": ["python", "pandas", "visualization"],
     "copies": 3},
]
result = books.insert_many(more_books)
print(len(result.inserted_ids), books.count_documents({}))
```

Output:

```
6 7
```

Run this cell only once. A second run builds the list again without ids, the driver hands out new ones, and you get six duplicate books with no error. Had we set our own `_id` values, the second run would stop with `BulkWriteError` and a duplicate key message. To make loading safe to rerun, choose your own `_id` or empty the collection first.

## Updating documents

`update_one` takes a filter that picks the document and an update that says what to change. The update uses operators, which start with a dollar sign:

| Operator | What it does |
|---|---|
| `$set` | Set a field, adding it if it is missing |
| `$inc` | Add a number to a field |
| `$push` | Append to a list |

```python
result = books.update_one(
    {"title": "Fluent Python"},
    {"$inc": {"copies": -1},
     "$set": {"publisher.city": "Sebastopol"},
     "$push": {"reviews": {"student": "Ben", "stars": 4}}},
)
print(result.matched_count, result.modified_count)
doc = books.find_one({"title": "Fluent Python"})
print(doc["copies"], doc["publisher"], doc["reviews"])
```

Output:

```
1 1
1 {'name': "O'Reilly", 'country': 'US', 'city': 'Sebastopol'} [{'student': 'Cy', 'stars': 5}, {'student': 'Ben', 'stars': 4}]
```

A dot reaches into a nested object, so `"publisher.city"` adds one field and leaves the others alone. `{"$set": {"publisher": {"city": "Sebastopol"}}}` would replace the whole object and lose the name.

With `$inc` the server does the arithmetic. Reading `copies` into Python, subtracting one and writing it back would lose an update when two people borrow at once.

A filter that matches nothing is not an error, so look at the counts:

```python
print(books.update_one({"title": "Fluent Pyhton"}, {"$set": {"copies": 9}}).matched_count)
```

Output:

```
0
```

`update_many` works the same way and changes every match.

## Exercise: loading CampusBite into Atlas

The design is settled. Now we load a week of orders into the cluster and handle one support case.

Continue in `week09_campusbite.ipynb`, using `raw_orders` and `prepare_order` from Steps 1 and 3 of this week's Part A exercise, "Designing a CampusBite order document". You need the cluster and the connection string from "Creating a free cluster" above, with `.env` in the `campusbite` folder.

Step 1. Save the connection in a module, so that no notebook has to repeat it. Create `db.py` in the `campusbite` folder:

```python
"""Connect to the CampusBite database. The address is read from .env."""
import os
from dotenv import load_dotenv
from pymongo import MongoClient


def get_db(name="campusbite"):
    load_dotenv()
    client = MongoClient(os.environ["MONGODB_URI"])
    return client[name]
```

Step 2. Load the orders. `drop` removes the old collection first, so the cell is safe to rerun:

```python
from db import get_db

cb = get_db()
orders = cb["orders"]
orders.drop()
orders.insert_many([prepare_order(o) for o in raw_orders])
print(orders.count_documents({}))
print(orders.count_documents({"status": "cancelled"}), "cancelled")
```

Output:

```
316
21 cancelled
```

In Atlas, click Data Explorer in the sidebar and then the `campusbite` database to see the same documents in the browser.

Step 3. Mei gave order 4275 one star. Support gives a $5 credit and writes down what happened:

```python
result = orders.update_one(
    {"_id": 4275},
    {"$set": {"credit": 5.00}, "$push": {"support_log": "Food was cold, gave $5 credit"}},
)
print(result.matched_count, result.modified_count)

order = orders.find_one({"_id": 4275})
print(order["customer"]["name"], order["rating"], order["credit"], order["support_log"])
```

Output:

```
1 1
Mei 1 5.0 ['Food was cold, gave $5 credit']
```

Things to notice:

- `drop` in Step 2 is safe only because `orders.json` is the original. In a live system it would erase real orders.
- Order 4275 now has two fields that the other 315 do not. Nothing had to be changed to allow it, and `$push` created the list because it did not exist yet.
- Running Step 3 twice sets the same credit again but adds a second line to the log. `$set` can be repeated safely, and `$push` cannot.

### Challenge

Download `menus.json` from this week's course materials and put it in `campusbite/data/`. It holds one document per restaurant, each with its own `_id` and a list called `menu`. Load it into a collection called `menus` and check that it has six documents. Then Taco Tribe (`"R06"`) raises its delivery fee by 50 cents and adds a Samosa Taco for $4.25. Make both changes with one `update_one`, and print the document to check.

---

# Part C: Querying MongoDB

## A collection to work with

The examples use `books` from Part B, which now has seven documents. This helper prints the titles of any result:

```python
def show(cursor):
    for doc in cursor:
        print("-", doc["title"])


print(books.count_documents({}))
```

Output:

```
7
```

## find and find_one

`find_one` returns the first matching document as a dictionary, or `None`. `find` returns a cursor, which hands over the documents as you loop:

```python
print(books.find_one({"title": "Moby Dick"}))
cursor = books.find({"year": 2022})
show(cursor)
print("Second pass:", list(cursor))
```

Output:

```
None
- Python for Data Analysis
- Fluent Python
- Introduction to Algorithms
Second pass: []
```

A cursor fetches documents in batches, so a large result does not have to fit in memory. It can be read only once, like an open file. Use `list(cursor)` when you need the documents again.

## Comparison operators

A plain value in a filter means "equals". For anything else, the value is a small dictionary with an operator:

```python
show(books.find({"year": {"$lt": 2020}, "copies": {"$gte": 1}}))
```

Output:

```
- Storytelling with Data
- Deep Learning
```

Conditions separated by commas must all be true. If you know pandas filters from Week 5 (Part A), this table is mostly translation:

| pandas mask | MongoDB filter |
|---|---|
| `df["year"] == 2022` | `{"year": 2022}` |
| `df["year"] != 2022` | `{"year": {"$ne": 2022}}` |
| `df["copies"] >= 2` | `{"copies": {"$gte": 2}}` |
| `(df["year"] == 2022) & (df["copies"] > 2)` | `{"year": 2022, "copies": {"$gt": 2}}` |
| `df["year"].between(2015, 2020)` | `{"year": {"$gte": 2015, "$lte": 2020}}` |
| `df["year"].isin([2015, 2016])` | `{"year": {"$in": [2015, 2016]}}` |

Put both limits of a range in one dictionary. In `{"year": {"$gte": 2015}, "year": {"$lte": 2020}}` the key appears twice, Python keeps only the last one, and the lower limit disappears without a warning.

`$or` takes a list of filters:

```python
show(books.find({"$or": [{"copies": 0}, {"topics": "math"}]}))
```

Output:

```
- Weapons of Math Destruction
- Deep Learning
```

## Nested fields and lists

Use a dot to reach a nested field, with quotes around the whole path. A plain value compared with a list means "the list contains it":

```python
show(books.find({"publisher.name": "MIT Press"}))
print()
show(books.find({"topics": "visualization"}))
print()
show(books.find({"topics": {"$all": ["python", "pandas"]}}))
```

Output:

```
- Introduction to Algorithms
- Deep Learning

- Storytelling with Data
- Python Data Science Handbook

- Python for Data Analysis
- Python Data Science Handbook
```

## Choosing fields, sorting and limiting

The second argument of `find` is a projection, which lists the fields to return. `_id` comes along unless you turn it off:

```python
for doc in books.find({}, {"title": 1, "copies": 1, "_id": 0}).sort([("copies", -1), ("title", 1)]).limit(3):
    print(doc)
```

Output:

```
{'title': 'Python for Data Analysis', 'copies': 4}
{'title': 'Introduction to Algorithms', 'copies': 3}
{'title': 'Python Data Science Handbook', 'copies': 3}
```

Use 1 for ascending order and -1 for descending. The second key decides the order of the two books with 3 copies. For a single key, `.sort("copies", -1)` is enough. The server always sorts before it limits, whatever order you write them in.

Two shortcuts answer common questions without fetching any documents. `count_documents` counts matches, and `distinct` lists the different values of a field:

```python
print(books.count_documents({"publisher.name": "O'Reilly"}))
print(books.distinct("topics"))
```

Output:

```
3
['algorithms', 'communication', 'ethics', 'machine learning', 'math', 'pandas', 'python', 'visualization']
```

## From a query to pandas

Documents are dictionaries, so `pd.DataFrame` accepts a list of them. For nested fields use `json_normalize`, as in Week 4 (Part C):

```python
import pandas as pd

docs = list(books.find({"copies": {"$gt": 1}}, {"_id": 0, "title": 1, "year": 1, "publisher.name": 1}))
print(pd.json_normalize(docs))
```

Output:

```
                          title  year publisher.name
0      Python for Data Analysis  2022       O'Reilly
1    Introduction to Algorithms  2022      MIT Press
2                 Deep Learning  2016      MIT Press
3  Python Data Science Handbook  2023       O'Reilly
```

Filter and project in the database, then analyze in pandas. Fetching a whole collection to keep ten rows of it wastes time, memory and network traffic.

## Exercise: answering CampusBite support questions

The support team gets questions all evening, and they need answers in seconds. Each one is a query on the orders we loaded.

Continue in `week09_campusbite.ipynb` with `orders` from Step 2 of this week's Part B exercise, "Loading CampusBite into Atlas". If you closed the notebook, run `from db import get_db` and `orders = get_db()["orders"]`. The data is still in Atlas.

Step 1. How many Curry Corner orders were cancelled, and which orders got one star?

```python
print(orders.count_documents({"restaurant.name": "Curry Corner", "status": "cancelled"}))

for doc in orders.find({"rating": {"$lte": 1}}):
    print(doc["_id"], doc["restaurant"]["name"], doc["customer"]["name"])
```

Output:

```
5
4068 Slice Society Ines
4105 Slice Society Ravi
4134 Noodle Nook Tyler
4275 Noodle Nook Mei
```

Step 2. Mei (`"C008"`) calls about a recent order. Show the three newest, with only the fields that support needs:

```python
fields = {"placed_at": 1, "restaurant.name": 1, "status": 1}
for doc in orders.find({"customer.id": "C008"}, fields).sort("placed_at", -1).limit(3):
    print(doc)
```

Output:

```
{'_id': 4305, 'placed_at': datetime.datetime(2027, 2, 7, 21, 16, 31), 'status': 'delivered', 'restaurant': {'name': 'Noodle Nook'}}
{'_id': 4283, 'placed_at': datetime.datetime(2027, 2, 7, 18, 48, 41), 'status': 'delivered', 'restaurant': {'name': 'Pita Palace'}}
{'_id': 4275, 'placed_at': datetime.datetime(2027, 2, 7, 18, 3, 8), 'status': 'delivered', 'restaurant': {'name': 'Noodle Nook'}}
```

Step 3. The kitchens ask what sold on Saturday, February 6. Let the database pick the night, then finish in pandas with one row per item, as with `record_path` in the Week 4 Part C exercise, "CampusBite tables with pandas":

```python
from datetime import datetime
import pandas as pd

saturday = {"status": "delivered",
            "placed_at": {"$gte": datetime(2027, 2, 6), "$lt": datetime(2027, 2, 7)}}
docs = list(orders.find(saturday))
items = pd.json_normalize(docs, record_path="items")
sold = items.groupby("name")["qty"].sum().sort_values().tail(8)
print(len(docs), "orders,", items["qty"].sum(), "items")

ax = sold.plot(kind="barh", title="Most sold items, Saturday, February 6")
ax.set_xlabel("Items sold")
ax.set_ylabel("")
ax.figure.savefig("figures/saturday_items.png", dpi=150, bbox_inches="tight")
```

Output:

```
48 orders, 142 items
```

![Horizontal bar chart of the most sold items on Saturday, February 6](figures/campusbite_saturday_items.png)

Things to notice:

- `"restaurant.name"` is a path in the filter, but the result is a nested dictionary, so Python reads it as `doc["restaurant"]["name"]`.
- Most orders have no rating. The filter on `rating` skips them, so nothing special is needed here.
- The date range uses `$gte` on Saturday and `$lt` on Sunday, which covers the whole day. It works because `prepare_order` stored real datetimes. Compared with the original strings, this filter would match nothing.

### Challenge

Find the delivered orders of Friday, February 5, from Pita Palace or Slice Society, newest first, and return only the customer's name, the restaurant's name and the time. Then load the result into pandas and count the orders per restaurant.

---

# Optional Reading

Everything here builds on the `books` collection, as it is after Part C.

## Types: BSON and dates

MongoDB stores documents as BSON, a binary form of JSON with more types. The most useful addition is a real date. Pass a `datetime`, not a string:

```python
from datetime import datetime

books.insert_one({"title": "Loan test", "due": datetime(2027, 3, 15, 17, 0), "renewals": 0})
print(books.find_one({"title": "Loan test"})["due"])
```

Output:

```
2027-03-15 17:00:00
```

MongoDB treats a `datetime` without a time zone as UTC and gives it back unchanged, so be consistent within a project. NumPy integers such as `np.int64(4)` are not accepted. Convert them with `int()` first.

## Updating or inserting: upsert

With `upsert=True`, an update that finds no match inserts a new document. Running it again changes nothing, which makes it a good way to load data repeatedly:

```python
new = {"title": "The Visual Display of Quantitative Information", "authors": ["Edward Tufte"], "year": 2001,
       "publisher": {"name": "Graphics Press", "country": "US"}, "topics": ["visualization"], "copies": 1}
for attempt in range(2):
    result = books.update_one({"title": new["title"]}, {"$set": new}, upsert=True)
    print(result.matched_count, result.upserted_id is not None)
```

Output:

```
0 True
1 False
```

Two more update operators are worth knowing. `$unset` removes a field, and `$addToSet` appends to a list only if the value is not there yet.

## Deleting documents

`delete_one` removes the first match and `delete_many` removes all of them. Here we take out the two documents we just added:

```python
extra = {"title": {"$in": ["Loan test", new["title"]]}}
print(books.count_documents(extra))
print(books.delete_many(extra).deleted_count)
print(books.count_documents({}))
```

Output:

```
2
2
7
```

`delete_many({})` deletes everything in the collection, because an empty filter matches every document. There is no undo, so run `count_documents` with the same filter first, as above.

## Lists of documents: $elemMatch

Which books did Ana give five stars? The obvious filter is wrong:

```python
show(books.find({"reviews.student": "Ana", "reviews.stars": 5}))
print()
show(books.find({"reviews": {"$elemMatch": {"student": "Ana", "stars": 5}}}))
```

Output:

```
- Python for Data Analysis
- Introduction to Algorithms

- Python for Data Analysis
```

![Two conditions met by different reviews, and by the same review](figures/elem_match.png)

The first filter asks for a review by Ana and a review with five stars. For Introduction to Algorithms these are two different reviews: Ana gave 2 stars and Di gave 5. `$elemMatch` requires one element to meet every condition. Use it whenever two or more conditions are about the same list element.

To practice on the CampusBite orders, find the orders with three or more of the item Garlic Naan. The correct filter finds 6 orders, and the one with two dot paths finds 10.

## Missing fields

Documents need not have the same fields, so "is it there?" is a normal question:

```python
print("No reviews field:")
show(books.find({"reviews": {"$exists": False}}))
print("ebook is not True:", books.count_documents({"ebook": {"$ne": True}}))
print("ebook equals False:", books.count_documents({"ebook": False}))
```

Output:

```
No reviews field:
- Weapons of Math Destruction
- Python Data Science Handbook
ebook is not True: 5
ebook equals False: 0
```

`$ne` also matches documents that do not have the field at all. Here that is what we want, since no book has `ebook: False`. The filter `{"field": None}` is similar: it matches both a stored null and a missing field.

## Text patterns

`$regex` matches part of a text, and `"$options": "i"` ignores case:

```python
show(books.find({"title": {"$regex": "^python", "$options": "i"}}))
```

Output:

```
- Python for Data Analysis
- Python Data Science Handbook
```

`^` means "starts with". Without it, the pattern would also find Fluent Python.

## Indexes

Without help, MongoDB answers a filter by checking every document, which is the linear search from Week 3 (Part B). An index is a sorted structure on one or more fields, so that the server can jump to the matches in O(log n) steps, much like binary search. To see the difference we need more than seven documents:

```python
loans = db["loans"]
loans.drop()
loans.insert_many([{"_id": i, "student": f"S{i % 5000:04d}", "days": i % 21} for i in range(100_000)])


def examined(query):
    stats = loans.find(query).explain()["executionStats"]
    return stats["nReturned"], stats["totalDocsExamined"]


print("Before:", examined({"student": "S0042"}))
loans.create_index("student")
print("After: ", examined({"student": "S0042"}))
loans.drop()
```

Output:

```
Before: (20, 100000)
After:  (20, 20)
```

`explain` reports how a query was run. The answer is the same 20 loans, but the server looked at 20 documents instead of 100,000. Every collection already has an index on `_id`. Add others for fields you filter or sort by often, and not for every field, because each index takes space and must be updated with every write.

---

## Reference
- [What is NoSQL? (MongoDB)](https://www.mongodb.com/nosql-explained)
- [CAP theorem (Wikipedia)](https://en.wikipedia.org/wiki/CAP_theorem)
- [Data modeling in MongoDB](https://www.mongodb.com/docs/manual/data-modeling/)
- [Deploy a free cluster (Atlas)](https://www.mongodb.com/docs/atlas/tutorial/deploy-free-tier-cluster/)
- [Limits of the free cluster (Atlas)](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/)
- [Connect to a cluster (Atlas)](https://www.mongodb.com/docs/atlas/driver-connection/)
- [PyMongo documentation](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)
- [Query documents](https://www.mongodb.com/docs/manual/tutorial/query-documents/)
- [Query an array of embedded documents](https://www.mongodb.com/docs/manual/tutorial/query-array-of-documents/)
- [Update operators](https://www.mongodb.com/docs/manual/reference/mql/update/)
- [Indexes](https://www.mongodb.com/docs/manual/indexes/)
- [Python MongoDB tutorial (W3Schools)](https://www.w3schools.com/python/python_mongodb_getstarted.asp)
- [MongoDB exercises (W3Schools)](https://www.w3schools.com/mongodb/mongodb_exercises.php)
