# CPS 285 Programming for Data Science
## Week 10: MongoDB Aggregation and Redis

This week has three parts. Part A lets MongoDB do the grouping and summing, so that only the answer travels to your notebook. Part B introduces Redis, a database that keeps its data in memory and finds a value by its key. Part C uses two Redis structures, queues and leaderboards, and then puts Redis in front of MongoDB as a cache.

---

# Part A: Aggregation in MongoDB

## Summaries inside the database

With `find` you get documents back. Often you want a number instead: copies per publisher, revenue per restaurant, average stars. You could fetch everything and call `groupby` in pandas, but then thousands of documents cross the network to produce five rows. An aggregation does the work on the server and sends back the five rows.

The examples use the `books` collection from Week 9 (Part B, "Inserting documents"), with the change made to Fluent Python in "Updating documents". Your data is still in Atlas:

```python
import os
from dotenv import load_dotenv
from pymongo import MongoClient

load_dotenv()
client = MongoClient(os.environ["MONGODB_URI"])
books = client["library"]["books"]
print(books.count_documents({}))
```

Output:

```
7
```

If you get 0, run the insert and update cells from Week 9 Part B again. If your free cluster is paused, resume it on the Atlas page first.

## A pipeline of stages

An aggregation is a list of stages. Documents enter the first stage, and the output of each stage is the input of the next one. It is the same idea as the method chains of Week 7 (Part A), except that the chain runs on the server.

![Seven books pass through match, group and sort](figures/aggregation_pipeline.png)

| Stage | What it does | In pandas |
|---|---|---|
| `$match` | Keep the documents that fit a filter | a boolean mask |
| `$group` | One output document per group | `groupby` and `agg` |
| `$sort` | Order the documents | `sort_values` |
| `$limit` | Keep the first n | `head` |
| `$set` | Add or change a field | `assign` |
| `$project` | Choose the fields to keep | `df[["a", "b"]]` |
| `$unwind` | One output document per list element | `explode` |

Here is the pipeline from the figure:

```python
pipeline = [
    {"$match": {"copies": {"$gt": 0}}},
    {"$group": {"_id": "$publisher.name", "titles": {"$sum": 1}, "copies": {"$sum": "$copies"}}},
    {"$sort": {"copies": -1}},
]
for doc in books.aggregate(pipeline):
    print(doc)
```

Output:

```
{'_id': "O'Reilly", 'titles': 3, 'copies': 8}
{'_id': 'MIT Press', 'titles': 2, 'copies': 5}
{'_id': 'Wiley', 'titles': 1, 'copies': 1}
```

`$match` takes exactly the filters you know from `find`. Like `find`, `aggregate` returns a cursor that you can read once.

## Grouping

`$group` needs an `_id`, which says what to group by. It has nothing to do with the `_id` of the books. Every other field is a new one, with an accumulator that says how to compute it.

| Accumulator | Result per group |
|---|---|
| `{"$sum": 1}` | Number of documents |
| `{"$sum": "$copies"}` | Total of a field |
| `{"$avg": "$copies"}` | Mean of a field |
| `{"$min": "$year"}`, `{"$max": "$year"}` | Smallest and largest value |
| `{"$first": "$title"}` | Value from the first document |
| `{"$push": "$title"}` | List of all values |

Watch the dollar signs. On the left of a colon, `$sum` is an operator. On the right, `"$copies"` means "the value of the field copies". If you forget the dollar sign in `"_id": "publisher.name"`, you group by the text itself, and all books land in one group.

To summarize the whole collection, use `None` as the group key:

```python
total = {"$group": {"_id": None, "copies": {"$sum": "$copies"}, "newest": {"$max": "$year"}}}
print(list(books.aggregate([total])))
```

Output:

```
[{'_id': None, 'copies': 14, 'newest': 2023}]
```

## Lists: unwind before you group

How many titles do we have per topic? `topics` is a list, and grouping by a list treats the whole list as one key. `$unwind` first makes one copy of the document for each element:

![One book with two topics becomes two documents](figures/unwind.png)

```python
pipeline = [
    {"$unwind": "$topics"},
    {"$group": {"_id": "$topics", "titles": {"$sum": 1}}},
    {"$sort": {"titles": -1, "_id": 1}},
    {"$limit": 4},
]
for doc in books.aggregate(pipeline):
    print(doc)
```

Output:

```
{'_id': 'python', 'titles': 3}
{'_id': 'pandas', 'titles': 2}
{'_id': 'visualization', 'titles': 2}
{'_id': 'algorithms', 'titles': 1}
```

For lists of objects, use a dot after unwinding. The average stars per book:

```python
pipeline = [
    {"$unwind": "$reviews"},
    {"$group": {"_id": "$title", "stars": {"$avg": "$reviews.stars"}, "reviews": {"$sum": 1}}},
    {"$sort": {"stars": -1, "_id": 1}},
]
for doc in books.aggregate(pipeline):
    print(doc)
```

Output:

```
{'_id': 'Fluent Python', 'stars': 4.5, 'reviews': 2}
{'_id': 'Python for Data Analysis', 'stars': 4.5, 'reviews': 2}
{'_id': 'Storytelling with Data', 'stars': 4.5, 'reviews': 2}
{'_id': 'Introduction to Algorithms', 'stars': 3.5, 'reviews': 2}
{'_id': 'Deep Learning', 'stars': 3.0, 'reviews': 1}
```

Two traps come with `$unwind`:

- After it, one document is no longer one book. `{"$sum": 1}` now counts reviews, and summing `copies` would count a book once per review.
- Documents where the list is missing or empty disappear. We have seven books, and two of them have no reviews, so only five are left.

## The order of the stages

Stages run in the order you write them, and the order can change the answer. `$limit` before `$sort` gives you some three books, sorted. `$sort` before `$limit` gives you the top three. (With `find` the order did not matter, because the server always sorts first.)

Put `$match` as early as you can, so that later stages have less to do. A `$match` after `$group` filters the groups:

```python
pipeline = [
    {"$group": {"_id": "$publisher.name", "titles": {"$sum": 1}}},
    {"$match": {"titles": {"$gte": 2}}},
    {"$sort": {"titles": -1}},
]
print(list(books.aggregate(pipeline)))
```

Output:

```
[{'_id': "O'Reilly", 'titles': 3}, {'_id': 'MIT Press', 'titles': 2}]
```

When a pipeline gives a strange result, run it with only the first stage, then the first two, and look at what comes out each time.

## Exercise: CampusBite top dishes and basket size

Two questions from the restaurant owners: which dishes sell best, and how much does a customer spend per order? Both need the items inside the orders, and both can be answered in the database.

Create `week10_campusbite.ipynb` in the `campusbite` folder. You need the `orders` collection from the Week 9 Part B exercise, "Loading CampusBite into Atlas" (Step 2), and the module `db.py` from Step 1 of the same exercise.

Step 1. Unwind the items of the delivered orders and add up what was sold per dish:

```python
from db import get_db

orders = get_db()["orders"]
top_dishes = [
    {"$match": {"status": "delivered"}},
    {"$unwind": "$items"},
    {"$group": {"_id": "$items.name",
                "sold": {"$sum": "$items.qty"},
                "revenue": {"$sum": {"$multiply": ["$items.price", "$items.qty"]}}}},
    {"$sort": {"sold": -1}},
    {"$limit": 5},
]
for dish in orders.aggregate(top_dishes):
    print(dish["_id"], dish["sold"], round(dish["revenue"], 2))
```

Output:

```
Garlic Knots 78 292.5
Mint Lemonade 77 192.5
Hummus Bowl 60 675.0
Pepperoni Slice 58 261.0
Cheese Slice 56 221.2
```

Step 2. A basket is one order, so we group twice: first the items back into orders, then the orders into restaurants. The rows go straight into pandas:

```python
import pandas as pd

baskets = [
    {"$match": {"status": "delivered"}},
    {"$unwind": "$items"},
    {"$group": {"_id": "$_id",
                "restaurant": {"$first": "$restaurant.name"},
                "basket": {"$sum": {"$multiply": ["$items.price", "$items.qty"]}}}},
    {"$group": {"_id": "$restaurant", "orders": {"$sum": 1}, "basket": {"$avg": "$basket"}}},
    {"$sort": {"orders": 1}},
]
df = pd.DataFrame(orders.aggregate(baskets)).set_index("_id")
print(df.round(2))
```

Output:

```
               orders  basket
_id                          
Curry Corner       41   27.35
Green Bowl         45   28.64
Noodle Nook        60   23.98
Pita Palace        71   27.53
Slice Society      78   22.16
```

Step 3. Put the two numbers side by side:

```python
ax = df.plot(kind="barh", subplots=True, layout=(1, 2), sharex=False, sharey=True,
             legend=False, figsize=(9, 3.5), title=["Delivered orders", "Average basket ($)"])
ax[0, 0].set_ylabel("")
ax[0, 0].figure.savefig("figures/orders_and_baskets.png", dpi=150, bbox_inches="tight")
```

![Two bar charts by restaurant: number of delivered orders and average basket](figures/campusbite_orders_and_baskets.png)

Things to notice:

- Slice Society has the most orders and the smallest basket. Green Bowl is close to the opposite. A restaurant that sells slices for $4 needs many orders.
- The first `$group` in Step 2 uses `"$_id"`, the order number, to put each order together again. `$first` carries the restaurant's name along, since it is the same on every item of an order.
- 316 orders stayed on the server. Your notebook received five rows each time.

Now try one change yourself: sort Step 1 by `revenue` instead of `sold`. The best seller by number is not the dish that brings in the most money.

### Challenge

When do people order? Group the delivered orders by hour with `{"$hour": "$placed_at"}` as the group key, and find the number of orders and the average basket for each hour. For the basket, group twice as in Step 2 and carry the hour along with `$first`. Your busiest hour should have 59 orders. Then draw the orders per hour as a bar chart.

---

# Part B: Redis, a Key-Value Store

## What Redis is

Redis stores pairs of a key and a value, like one huge Python dictionary on a server that many programs share. Two decisions make it different from MongoDB:

- The data lives in memory, not on disk. Reading from memory is hundreds of times faster than reading from a disk, so the server answers most requests in well under a millisecond. The network usually takes longer than Redis does.
- You find a value by its key. There are no filters on the contents, so you have to know the key.

![An app uses Redis for data it needs right now and MongoDB for the full record](figures/redis_and_mongodb.png)

Memory is expensive and smaller than disk, so Redis usually works next to another database. It holds the small amount of data that is needed right now, and MongoDB keeps the full history.

| Good for Redis | Better elsewhere |
|---|---|
| Live status, sessions, login codes | The permanent record of orders |
| Counters and leaderboards | Questions that filter on many fields |
| Copies of slow query results | Data larger than memory |

## Creating a free database

Redis Cloud has a free plan that needs no installation. We do this together. The labels may move a little over time:

1. Sign up at [cloud.redis.io](https://cloud.redis.io).
2. Click New database and choose the free 30 MB option.
3. Pick a name such as `cps285`, a cloud vendor and a region near you. Leave the rest as it is and click Create database.
4. On the database page, find the public endpoint. It is a host name, a colon and a port number.
5. Under Default user, click Configure and show the password. The username is `default`.

The free plan allows one database, 30 connections and about 100 requests per second, which is enough for us. A free database can be deleted after about 14 days without any requests, and opening the web page does not count as a request. Keep the code that fills it, so that you can always start over.

Add one line to the `.env` file next to your notebook, the one from Week 9 (Part B, "Keeping the password out of the notebook"):

```
REDIS_URL="redis://default:yourPassword@your-endpoint:12345"
```

The free plan does not encrypt the connection. Use it for practice data only, and do not reuse a password from anywhere else.

## Connecting

Install the driver once in the terminal with `pip install redis`. Then:

```python
import os
from dotenv import load_dotenv
import redis

load_dotenv()
r = redis.from_url(os.environ["REDIS_URL"], decode_responses=True)
print(r.ping())
```

Output:

```
True
```

Redis itself stores bytes. With `decode_responses=True` you get ordinary Python strings back, and without it you get `b'Ana'`. Never name your own file `redis.py`, because `import redis` would then import your file.

| Error | Usual cause |
|---|---|
| `KeyError: 'REDIS_URL'` | The line is missing from `.env`, or `load_dotenv()` was not run again after you added it |
| `AuthenticationError` | Wrong password |
| `ConnectionError` or `TimeoutError` | Wrong host or port, or the network blocks that port |

## Keys and values

`set` stores a value and `get` reads it. A missing key gives `None`:

```python
r.set("book:17:title", "Fluent Python")
print(r.get("book:17:title"))
print(r.get("book:99:title"))
print(r.exists("book:17:title"), r.delete("book:17:title"), r.exists("book:17:title"))
```

Output:

```
Fluent Python
None
1 1 0
```

There are no tables or collections, so the key has to say what the value is. The custom is to join the parts with colons, from general to specific: `book:17:title`, `student:204:cart`. Choose a pattern and keep to it.

## Counters

Numbers come back as strings, but Redis can do arithmetic on them:

```python
r.delete("visits:today")
r.incr("visits:today")
r.incr("visits:today")
r.incrby("visits:today", 10)
visits = r.get("visits:today")
print(repr(visits), int(visits) + 1)
```

Output:

```
'12' 13
```

`incr` creates the key at 0 if it does not exist. It is also safe when many programs count at once, because Redis runs one command at a time. If you read the number, add one in Python and write it back, two visitors arriving together can be counted as one.

## Keys that expire

You can give a key a time to live (TTL), in seconds. When it runs out, Redis deletes the key by itself:

![A key is set for 10 minutes, counts down, and is gone](figures/ttl_timeline.png)

```python
import time

r.set("hold:room204", "Ana", ex=600)
print(r.ttl("hold:room204"))

r.set("code:ana", "4821", ex=1)
print(r.get("code:ana"))
time.sleep(1.5)
print(r.get("code:ana"))
```

Output:

```
600
4821
None
```

Ana holds a study room for 10 minutes, and nobody has to clean up when the time is over. This suits login codes, sessions, and anything that is only true for a while. `ttl` returns -1 for a key that never expires and -2 for a key that does not exist. A plain `set` on an existing key removes its time to live.

## Hashes: small records

A hash holds several named fields under one key, much like a flat dictionary:

```python
r.delete("room:204")
r.hset("room:204", mapping={"building": "Park Library", "seats": 6, "status": "free"})
r.hset("room:204", "status", "taken")
print(r.hget("room:204", "status"))
print(r.hgetall("room:204"))
```

Output:

```
taken
{'building': 'Park Library', 'seats': '6', 'status': 'taken'}
```

You can change one field without touching the others, and count on a field with `hincrby`. All values come back as strings, so `seats` is `'6'`. A hash is flat. A field cannot hold a list or another dictionary, unless you turn it into JSON text first.

## Exercise: live order status at CampusBite

Students refresh the app every few seconds to see where their food is. Each refresh is a request for one order, by number, and the answer is worthless an hour later. That is a job for Redis.

Continue in `week10_campusbite.ipynb`. You need the database and the `REDIS_URL` line from "Creating a free database" above, with `.env` in the `campusbite` folder.

Step 1. Save the connection in a module, as we did with `db.py`. Create `kv.py` in the `campusbite` folder:

```python
"""Connect to the CampusBite Redis database. The address is read from .env."""
import os
from dotenv import load_dotenv
import redis


def get_redis():
    load_dotenv()
    return redis.from_url(os.environ["REDIS_URL"], decode_responses=True)
```

Step 2. A new order comes in. Store it as a hash that disappears after three hours:

```python
from kv import get_redis

r = get_redis()
r.delete("order:9401", "count:cooking", "count:delivering")
r.hset("order:9401", mapping={"customer": "Mei", "restaurant": "Noodle Nook", "status": "placed"})
r.expire("order:9401", 3 * 60 * 60)
print(r.hgetall("order:9401"))
```

Output:

```
{'customer': 'Mei', 'restaurant': 'Noodle Nook', 'status': 'placed'}
```

Step 3. The kitchen and the courier update the status, and we count how often each status is reached:

```python
def set_status(order_id, status):
    r.hset(f"order:{order_id}", "status", status)
    r.incr(f"count:{status}")


for status in ["cooking", "delivering"]:
    set_status(9401, status)
    print(r.hget("order:9401", "status"))

print("Seconds left:", r.ttl("order:9401"))
print("Sent out tonight:", r.get("count:delivering"))
```

Output:

```
cooking
delivering
Seconds left: 10800
Sent out tonight: 1
```

Things to notice:

- `hset` on one field keeps the other fields and the time to live. The clock started in Step 2 keeps running, so your number may be a few seconds lower.
- We never delete the order. MongoDB has the permanent record, and Redis forgets its copy.
- The `delete` in Step 2 resets the example, so that the cell is safe to run again.

Now try one step yourself: use `set_status` to mark the order as delivered, then shorten its time to live to 10 minutes.

### Challenge

A courier logs in with a four digit code that is sent to their phone. Write `send_code(courier_id)`, which makes a random code, stores it for five minutes and returns it, and `check_code(courier_id, code)`, which returns `True` only if the code is right. A code may be used once, so look up what `getdel` does. Test a correct code, the same code a second time, and a wrong one.

---

# Part C: Redis Queues, Leaderboards and Caching

## More than strings

The value behind a key can be a whole data structure, and Redis has commands that work on it directly.

![Four kinds of values: string, hash, list and sorted set](figures/redis_types.png)

| Type | Main commands | Typical use |
|---|---|---|
| String | `set`, `get`, `incr` | Counters, codes, cached text |
| Hash | `hset`, `hget`, `hgetall` | A small record |
| List | `rpush`, `lpop`, `lrange` | A queue of jobs |
| Sorted set | `zincrby`, `zrange`, `zscore` | A leaderboard |

A command only works on its own type. Calling `get` on a hash raises a `ResponseError` that starts with `WRONGTYPE`.

The examples below continue with `r` from Part B ("Connecting") and `books` from Part A.

## Lists as queues

A Redis list is quick at both ends. Add jobs on the right and take them from the left, and the first one in is the first one out:

```python
r.delete("print:jobs")
r.rpush("print:jobs", "essay.pdf", "poster.png", "slides.pdf")
print("Next:", r.lpop("print:jobs"))
print("Waiting:", r.lrange("print:jobs", 0, -1), r.llen("print:jobs"))
```

Output:

```
Next: essay.pdf
Waiting: ['poster.png', 'slides.pdf'] 2
```

`lrange` looks at the queue without removing anything, and -1 means the last element. One program can add jobs while three others take them. Since `lpop` reads and removes in one command, two of them never get the same job.

## Sorted sets as leaderboards

A sorted set holds unique members, each with a score, and keeps them ordered by score at all times. `zincrby` adds to a score:

```python
r.delete("popular")
for title in ["Dune", "Emma", "Dune", "Ulysses", "Emma", "Dune"]:
    r.zincrby("popular", 1, title)

print(r.zrange("popular", 0, 1, desc=True, withscores=True))
print(r.zscore("popular", "Emma"), r.zrevrank("popular", "Emma"))
```

Output:

```
[('Dune', 3.0), ('Emma', 2.0)]
2.0 1
```

`desc=True` puts the highest score first, and positions 0 to 1 are the top two. Scores are floats. `zrevrank` gives the position counted from the top, starting at 0, so Emma is second.

In pandas you would count and sort all the loans each time somebody opens the page. Here every loan is one small update, and the top ten are ready whenever you ask.

## Caching

A cache is a fast copy of something that is slow to get. Suppose the library's home page shows the details of a popular book, and a thousand people open it every minute. The book hardly changes, so asking MongoDB a thousand times is a waste.

The usual pattern is called cache-aside. Look in the cache first. If the value is there, it is a hit. If not, it is a miss, so ask the database and leave a copy in the cache for the next person.

![Cache-aside: a hit returns from Redis, a miss goes to MongoDB, and the function stores a copy](figures/cache_aside.png)

```python
import json


def book_page(title):
    key = f"cache:book:{title}"
    cached = r.get(key)
    if cached:
        return json.loads(cached), "hit"
    book = books.find_one({"title": title}, {"_id": 0, "title": 1, "copies": 1})
    r.set(key, json.dumps(book), ex=300)
    return book, "miss"


r.delete("cache:book:Deep Learning")
print(book_page("Deep Learning"))
print(book_page("Deep Learning"))
```

Output:

```
({'title': 'Deep Learning', 'copies': 2}, 'miss')
({'title': 'Deep Learning', 'copies': 2}, 'hit')
```

Redis stores text, so `json.dumps` packs the dictionary and `json.loads` unpacks it.

## Stale data

A copy can be out of date. Somebody borrows the book, and the page does not know it:

```python
books.update_one({"title": "Deep Learning"}, {"$inc": {"copies": -1}})
print(book_page("Deep Learning"))

r.delete("cache:book:Deep Learning")
print(book_page("Deep Learning"))
```

Output:

```
({'title': 'Deep Learning', 'copies': 2}, 'hit')
({'title': 'Deep Learning', 'copies': 1}, 'miss')
```

There are two remedies, and most systems use both. A time to live limits how old a copy can get. Deleting the key right after a change makes the next request fetch the new version.

How long should the copy live? Ask how much harm an old answer does. Five minutes is fine for a list of popular books. For a bank balance, do not cache at all.

## Exercise: a CampusBite leaderboard and cache

The CampusBite home page gets two new boxes: the busiest restaurants tonight, and the top dishes of the week. The first changes with every order. The second runs a pipeline over all orders, for an answer that hardly changes.

Continue in `week10_campusbite.ipynb`. You need `orders` and the pipeline `top_dishes` from Step 1 of this week's Part A exercise, "CampusBite top dishes and basket size", and `r` from Step 2 of the Part B exercise, "Live order status at CampusBite". If you closed the notebook, run those two cells again.

Step 1. Replay Saturday, February 6, order by order, and keep a leaderboard for that night:

```python
from datetime import datetime

board = "board:2027-02-06"
r.delete(board)
saturday = {"status": "delivered",
            "placed_at": {"$gte": datetime(2027, 2, 6), "$lt": datetime(2027, 2, 7)}}
for order in orders.find(saturday).sort("placed_at", 1):
    r.zincrby(board, 1, order["restaurant"]["name"])

for name, count in r.zrange(board, 0, 2, desc=True, withscores=True):
    print(name, int(count))
```

Output:

```
Slice Society 14
Green Bowl 10
Pita Palace 9
```

![The leaderboard at 7 PM, at 9 PM and at closing time](figures/campusbite_leaderboard.png)

Step 2. Wrap the top dishes query in a cache that lasts ten minutes:

```python
import json


def get_top_dishes():
    cached = r.get("cache:top_dishes")
    if cached:
        print("from Redis")
        return json.loads(cached)
    print("from MongoDB")
    dishes = list(orders.aggregate(top_dishes))
    r.set("cache:top_dishes", json.dumps(dishes), ex=600)
    return dishes
```

Step 3. Ask twice, then clear the cache and ask again:

```python
r.delete("cache:top_dishes")
print(get_top_dishes()[0])
print(get_top_dishes()[0])
r.delete("cache:top_dishes")
print(get_top_dishes()[0])
```

Output:

```
from MongoDB
{'_id': 'Garlic Knots', 'sold': 78, 'revenue': 292.5}
from Redis
{'_id': 'Garlic Knots', 'sold': 78, 'revenue': 292.5}
from MongoDB
{'_id': 'Garlic Knots', 'sold': 78, 'revenue': 292.5}
```

Things to notice:

- The board is never sorted by us. After each `zincrby` the order is already right, so the page can read it at any moment of the evening.
- The date is part of the key, so every night gets its own board and nothing has to be reset.
- `get_top_dishes` returns the same list either way. The rest of the app does not need to know where it came from.
- `json.dumps` works here because the result has only text and numbers. A `datetime` or an `ObjectId` would raise a `TypeError`, so leave such fields out or convert them to text first.

Now try one step yourself: use `zscore` and `zrevrank` to print how many orders Curry Corner had that night and its place on the board.

### Challenge

Menus are opened far more often than they change. Load `menus.json` from the Week 9 course materials into a collection called `menus`, if you did not do so in the Week 9 Part B Challenge. Write `get_menu(restaurant_id)`, which caches one menu for an hour, and `change_price(restaurant_id, item, price)`, which updates MongoDB and then deletes the cached menu. Change the price of Pad Thai (`"R02"`) and show that the next `get_menu` has the new price. Then remove the delete from your function and see what a customer would get. For the update, the filter `{"_id": "R02", "menu.name": "Pad Thai"}` together with `"menu.$.price"` changes the matching list element.

---

# Optional Reading

These sections use `client`, `books` and `r` from the parts above.

## Joining collections: $lookup

`$lookup` brings in documents from another collection, like `merge` with `how="left"` in Week 6 (Part B). The matches arrive as a list in a new field:

```python
library = client["library"]
library["loans"].drop()
library["loans"].insert_many([
    {"student": "Ana", "title": "Fluent Python"},
    {"student": "Ben", "title": "Fluent Python"},
    {"student": "Cy", "title": "Deep Learning"},
])
pipeline = [
    {"$match": {"topics": "python"}},
    {"$lookup": {"from": "loans", "localField": "title", "foreignField": "title", "as": "loans"}},
    {"$project": {"_id": 0, "title": 1, "loans": {"$size": "$loans"}}},
    {"$sort": {"loans": -1, "title": 1}},
]
for doc in books.aggregate(pipeline):
    print(doc)
```

Output:

```
{'title': 'Fluent Python', 'loans': 2}
{'title': 'Python Data Science Handbook', 'loans': 0}
{'title': 'Python for Data Analysis', 'loans': 0}
```

If you need `$lookup` in every query, the design probably wants more embedding. See Week 9 (Part A, "Embed or reference").

## Sets

A Redis set holds unique members without an order. It answers "who is in both?" on the server:

```python
r.delete("event:python", "event:sql")
r.sadd("event:python", "Ana", "Ben", "Cy", "Ana")
r.sadd("event:sql", "Ben", "Cy", "Di")
print(r.scard("event:python"), r.sismember("event:python", "Di"))
print(sorted(r.sinter("event:python", "event:sql")))
```

Output:

```
3 0
['Ben', 'Cy']
```

## Sending commands in batches

Each command is a round trip over the network. If that takes 30 ms, a loop with 1,000 commands spends 30 seconds waiting. A pipeline collects the commands and sends them together:

```python
r.delete("popular")
with r.pipeline() as pipe:
    for title in ["Dune", "Emma", "Dune"]:
        pipe.zincrby("popular", 1, title)
    results = pipe.execute()
print(results)
```

Output:

```
[1.0, 1.0, 2.0]
```

The results come back as a list, one per command. By default the commands also run as one block, with no other client's commands in between. This pipeline has nothing to do with the stages in Part A. They only share the name.

## When memory runs out, or the server stops

Redis keeps its data in memory, so two questions matter in real use.

What happens at a restart? Redis can write snapshots of its data to disk, or a log of every change, and load them when it starts. Snapshots can lose the last few minutes. This is one more reason to keep the permanent record elsewhere.

What happens when memory is full? That is a setting called the eviction policy. Redis can refuse new writes, or remove keys to make room, for example the ones that were not used for the longest time. For a cache, removing old keys is exactly right. For live orders it would be a bug.

---

## Reference
- [Aggregation pipeline (MongoDB)](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/)
- [Aggregation stages](https://www.mongodb.com/docs/manual/reference/mql/aggregation-stages/)
- [$group and its accumulators](https://www.mongodb.com/docs/manual/reference/operator/aggregation/group/)
- [$unwind](https://www.mongodb.com/docs/manual/reference/operator/aggregation/unwind/)
- [Create a free database (Redis Cloud)](https://redis.io/docs/latest/operate/rc/databases/create-database/create-free-database/)
- [Limits of the free plan (Redis Cloud)](https://redis.io/docs/latest/operate/rc/subscriptions/view-essentials-subscription/essentials-plan-details/)
- [redis-py guide](https://redis.io/docs/latest/develop/clients/redis-py/)
- [Redis data types](https://redis.io/docs/latest/develop/data-types/)
- [Redis sorted sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
- [Expiring keys](https://redis.io/docs/latest/commands/expire/)
- [Python MongoDB tutorial (W3Schools)](https://www.w3schools.com/python/python_mongodb_getstarted.asp)
- [MongoDB aggregation (W3Schools)](https://www.w3schools.com/mongodb/mongodb_aggregations_intro.php)
