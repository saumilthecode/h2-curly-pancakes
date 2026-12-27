> [!summary] Quick View
> The database the web app will use: **flights**, and the **passengers** on them. Same steps as [[C5a Python with SQLite|C5a]].
> New here: importing from a **text file**, and a program where the **user picks a flight**.
> Import the flights **once**, into an **empty** file.

## The Tables

flights (<u>id</u>, origin, destination, distance)
passengers (<u>id</u>, name, <u class="fk">flight_id</u>)

```mermaid
erDiagram
  direction LR
  flights ||--o{ passengers : ""
```

```python
from sqlite3 import *

open('airline.db', 'w').close()         # start from an empty file
db = connect('airline.db')
c = db.cursor()

c.execute('''CREATE TABLE flights (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    origin VARCHAR(20) NOT NULL,
    destination VARCHAR(20) NOT NULL,
    distance INTEGER NOT NULL);''')

c.execute('''CREATE TABLE passengers (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(10) NOT NULL,
    flight_id INTEGER NOT NULL REFERENCES flights(id));''')

db.commit()
db.close()
```

## Import the Data

**From a text file:** read the lines, skip the header, split each line yourself.

```python
from sqlite3 import *

db = connect('airline.db')
c = db.cursor()

f = open('flights.csv')
lines = f.readlines()
f.close()

for line in lines[1:]:                          # skip the header
    o, dest, dist = line.strip().split(',')
    c.execute('''INSERT INTO flights (origin, destination, distance)
              VALUES (?, ?, ?)''', (o, dest, int(dist)))

db.commit()
db.close()
```

**With `csv`:** `reader()` does the splitting.

```python
from sqlite3 import *
from csv import *

db = connect('airline.db')
c = db.cursor()

f = open('passengers.csv')
data = reader(f)
next(data)                                      # skip the header

for name, flight_id in data:
    c.execute('''INSERT INTO passengers (name, flight_id)
              VALUES (?, ?)''', (name, int(flight_id)))

f.close()
db.commit()
db.close()
```

`strip()`, `split()` and `next()` are not in the [[Reference Guide]].

You should end with **12** flights and **7** passengers.

> [!warning] Practice records in the way? Start again from the empty file
> `DELETE FROM flights` empties the table, but `AUTOINCREMENT` never reuses an `id` ([[C5b Concept Clarification#B. Auto-Increment|C5b]]). After 6 practice flights, the import gets ids **7 to 18**, while `passengers.csv` still points to flights 1, 2, 4 and 6. Python doesn't check foreign keys, so there is no error.

> [!note] Named placeholders
> `VALUES (:o, :dest, :dist)` with a dictionary `{'o': 'Shanghai', 'dest': 'Paris', 'dist': 9263}` also works. Just recognise it: class uses `?`.

## Choose a Flight, List Its Passengers

```mermaid
flowchart LR
  A["input flight_id"] --> B["SELECT the flight<br>fetchone()"]
  B -->|"None"| C["No such flight"]
  B -->|"found"| D["SELECT its passengers<br>fetchall()"]
  D -->|"empty list"| E["No passenger"]
  D -->|"records"| F["print each name"]
```

```python
from sqlite3 import *

flight_id = int(input("Choose a Flight ID: "))

db = connect('airline.db')
c = db.cursor()

c.execute('''SELECT origin, destination, distance
          FROM flights WHERE id = ?''', (flight_id,))
flight = c.fetchone()

if flight == None:
    print("Error: No such flight.")
else:
    c.execute('SELECT name FROM passengers WHERE flight_id = ?', (flight_id,))
    passengers = c.fetchall()

    if len(passengers) == 0:
        print("No passenger.")
    else:
        for passenger in passengers:
            print(passenger[0])                 # each record is a tuple

db.close()
```

| Input | Output |
| ----- | ------ |
| `1` | Alice, Bob |
| `3` | No passenger. |
| `99` | Error: No such flight. |

## Exam

> [!tip] Paper 2
> Create, import, then query is the Task 4 pattern. Worked version: [[C5a Python with SQLite#Exam|Specimen Task 4.1–4.2]].

## Common Mistakes

- Running an import cell twice. Every record gets a new `id`, so the duplicates go in with no error.
- No `strip()`, so the last field keeps its `\n`.
- `(flight_id)` without the comma.
- Printing `passenger` instead of `passenger[0]`: you get `('Alice',)`.
- Not handling `None` before using the record.

## Related

- [[C5a Python with SQLite]]
- [[C5b Concept Clarification]]
- [[BTB2 File Handling]]
