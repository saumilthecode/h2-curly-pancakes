# H2 Computing Notes

Singapore–Cambridge **H2 Computing 9569**, first examination 2027.
Grouped by LT and C topic.

> [!tip] Paper 2
> [[Reference Guide]]: what the 2027 booklet prints, and what you still have to memorise.

## LT topics

### LT1 Basic Python

- [[LT1 basic python|LT1a–c Basic Python]]: types, operators, strings, slicing, Boolean

### LT2 Conditional

- [[LT2 Conditionals]]: `if` / `elif` / `else`

### LT3 Functions

- [[LT3a Functional Abstraction]]: black box, parameters, `return`, scope
- [[LT3b Good Abstraction]]: decomposition, reuse, magic numbers

### LT4 Data Verification and Validation

- [[LT4a Data validation and verification|LT4a Data Verification and Validation]]: verification and validation methods, check digits
- [[LT4b Types of Errors and Test Cases|LT4b Types of Error and Test Cases]]: error types, exception handling, test data

### LT5 Iteration

- [[LT5 Iteration]]: `for` and `while`

### LT6 Tuples

- [[LT6 Tuple|LT6 Tuples]]: ordered, immutable

### LT7 Lists

- [[LT7 Lists]]: ordered, mutable

### LT8 Dictionary

- [[LT8 Dictionary]]: key-value lookup

### LT9 Recursion

- [[LT9a Recursion]]: essential features, recursion trees, the call stack
- [[LT9b Recursion (Application)|LT9b Recursion Applications]]: spotting the smaller problem

### LT10 Data Abstraction

- [[LT10a Data Abstraction|LT10a Data Abstraction 1–2]]: ADTs, constructors, accessors, utilities
- [[LT10b Stack]]: LIFO
- [[LT10c Queue]]: FIFO, linear and circular
- [[LT10d Hashing|LT10d Hashing Parts 1–3]]: checksums, hash tables, collisions

### LT11 Search and Binary Tree

- [[LT11a Search|LT11a Linear and Binary Search]]: iterative and recursive search, Big-O
- [[LT11b Binary Tree|LT11b Binary Tree Parts 1–3]]: trees, BSTs, traversals, BFS and DFS
- [[LT11b Lesson Code (List ADT)]]: the lesson's `make_tree` Python

### LT12 Sorting Algorithms

- [[LT12 Sorting Algorithms]]: Big-O, in-place and stable, the comparison table
- [[LT12a Bubble Sort]]: adjacent swaps. Simple, improved, optimised
- [[LT12b Insertion Sort]]: build a sorted prefix
- [[LT12c Selection Sort]]: not named in the y27 syllabus
- [[LT12d Merge Sort]]: divide and merge, always `O(n log n)`
- [[LT12e Quick Sort]]: pivot and partition, in-place and non-in-place

### LT13 OOP

- [[LT13a Pre-OOP]]: a record as a tuple, and why that isn't enough

## C topics

### C2 Data Representations

- [[C2 Data representation|C2a–c Data Representation]]: number bases, ASCII, Unicode, UTF-8

### C3 Computer Networking

- [[C3 Computer Network|C3a Computer Networking]]: network fundamentals, Filius

### C4 Databases

- [[C4-1 Introduction to Database]]: tables, records, fields, primary and foreign keys
- [[C4-2 Basic SQL|C4-2a–e Basic SQL]]: create, insert, query, update, delete
- [[C4-3a Introduction to Relational Database]]: data integrity, redundancy, the three anomalies, dependencies
- [[C4-3b Normalisation]]: 1NF, 2NF, 3NF, table descriptions
- [[C4-3c ER Diagram]]: entities, relationships, linked entities
- [[C4-4 Advanced SQL]]: linked tables, queries across two and three tables

### C5 Python with SQLite

- [[C5a Python with SQLite]]: `sqlite3` from Python: create, insert from CSV, update, delete, fetch
- [[C5b Concept Clarification]]: null keys, auto-increment, deletion denied, quotes, `?`

### C7 Web Application

- [[C7 Airline Database|C7 Part 4.1 Airline Database]]: import from text and CSV, look up a flight

## Back to Basics

- [[BTB1 Pseudocode]]: reading pseudocode and turning it into Python
- [[BTB2 File Handling]]: text and CSV I/O
- [[BTB3 Print Formatting]]: `sep`, `end`, `format()`
- [[BTB4 Random Generator]]: pseudo-random numbers and sampling
