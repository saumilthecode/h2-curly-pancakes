> [!summary] Quick View
> You can build your own data type from a tuple plus functions: a point `(x, y)`, a fraction `(numer, denom)`, a person.
> It works, but the data is **not hidden** and can be **changed by accident**. OOP fixes both.

## Person ADT

One tuple per person, and functions to use it. Function types are in [[LT10a Data Abstraction#ADT Function Types|LT10a]].

```python
def make_person(id, name, hp, dob, email):      # constructor
    return (id, name, hp, dob, email)

def get_id(person):                             # accessors
    return person[0]

def get_name(person):
    return person[1]

def get_hp(person):
    return person[2]

def get_dob(person):
    return person[3]

def get_email(person):
    return person[4]

def set_hp(person, hp):                         # modifier: builds a NEW tuple
    return make_person(get_id(person), get_name(person), hp,
                       get_dob(person), get_email(person))
```

```python
Lily = make_person('C2', 'Lily', '89903552', '21-11-1983', 'lily@example.com')

Lily = set_hp(Lily, '91127654')                 # assign it back
print(get_hp(Lily))                             # 91127654
```

> [!warning] Assign the result back
> A tuple is immutable, so `set_hp(Lily, '91127654')` on its own changes nothing. It returns a new tuple, and you have to keep it.

## What Goes Wrong

**1. No data hiding.** Anyone can print the whole record:

```python
print(Lily)      # ('C2', 'Lily', '91127654', '21-11-1983', 'lily@example.com')
```

**2. Data can be changed by accident.** There is no `set_name`, so a name shouldn't change. Slicing gets around that:

```python
Lily = Lily[:1] + ('Lilly',) + Lily[2:]
print(get_name(Lily))                           # Lilly
```

Nothing makes people use your functions.

## Exam

> [!important] Give two weaknesses of storing a record as a tuple with functions
> 1. The data is **not hidden**: any code can read every field directly, without an accessor.
> 2. The data is **not protected**: any code can rebuild the tuple with wrong values, without a modifier.
>
> In OOP, the data and its methods are kept together in an object, and the data is accessed through those methods (**encapsulation**).

## Common Mistakes

- Calling `set_hp(...)` without assigning it back.
- `person[2]` in the main program instead of `get_hp(person)`.
- Phone numbers as integers. Use strings, or a leading `0` is lost.

## Related

- [[LT10a Data Abstraction]]
- [[LT6 Tuple]]
