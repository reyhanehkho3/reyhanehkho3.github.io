---
title: Syntax
publish:
date created: 2026-07-21
tags:
  - python
  - syntax
flashcards:
  q-zqgz: { nid: 1797765387932, hash: 4pxnff9u, sync: m6fbs5dw }
  q-7zx8: { nid: 1797765387985, hash: 9u93d66y, sync: fzrusfes }
  q-6t6y: { nid: 1797765388058, hash: 7v7i7rre, sync: 8a3ja2q9 }
  q-bt7v: { nid: 1797765388121, hash: 9h34eprw, sync: r7y76byw }
  q-efqr: { nid: 1797765388174, hash: mxhekpuh, sync: sbykhyf6 }
  q-7vbf: { nid: 1797765388225, hash: qebqpe8u, sync: yycn8dsj }
  q-w25d: { nid: 1797765388283, hash: xiendb3z, sync: ere3g6t5 }
  q-ekns: { nid: 1797765388352, hash: aagaf9uy, sync: x62ift29 }
  q-zpbp: { nid: 1797765388428, hash: p6ghmyza, sync: bjcykzfk }
  q-ip9s: { nid: 1797765388507, hash: x78rezxp, sync: 3yerky5u }
  q-bhhh: { nid: 1797765388551, hash: knue27fm, sync: bda82jg7 }
  q-rn5z: { nid: 1797765388600, hash: 7tkgihin, sync: t4as54jm }
  q-4gzn: { nid: 1797765388654, hash: my5mshvb, sync: uk4j3vq5 }
  q-ebtk: { nid: 1797765388707, hash: b9n2i4a2, sync: mqx3hrsh }
  q-r537: { nid: 1797765388773, hash: jtgw3f4t, sync: djm8baz5 }
  q-ebk6: { nid: 1797765388835, hash: wwkauwxb, sync: jumrujf2 }
  q-mz5y: { nid: 1797765388909, hash: 8pv8dces, sync: pxuyq47y }
---
## Indentation vs. Curly Braces #card
```python
# Other languages:
if (x > 5) {
    doSomething();  // Braces define block
}

# Python:
if x > 5:
    do_something()      # 4 spaces (or 1 tab, but DON'T mix!)
    another_thing()     # Same indentation = same block
print("done")           # Dedented = outside if block
```
^q-zqgz

## For Loop and If Condition #card
```python
if x > 5:
	for i in range(10):
```

```python
# if-elif-else (note: elif, not else if)
if score >= 90:
    grade = "A"
elif score >= 80:    # no "else if" — it's "elif"
    grade = "B"
else:
    grade = "F"

# while
i = 0
while i < 5:
    print(i)
    i += 1   # no i++

# for = foreach
for item in [1, 2, 3]:   # iterates over list elements
    print(item)

# If you need index:
for i, value in enumerate([10, 20, 30]):
    print(f"index {i}: {value}")
```
^q-7zx8

## And, Or, and Not #card
```python
`and`, `or`, `not`
```
^q-6t6y

## Increment #card
We don't have `x++` or `++x`. We have `x += 1` or just `x = x + 1`.
^q-bt7v


## Everything is an Object #card

```python
# You can assign functions to variables
def greet(name):
    return f"Hello {name}"

say_hello = greet   # no parentheses!
print(say_hello("Alice"))  # works
```
^q-efqr

## No `new` or `public/private/static` #card
```python
# Java: MyClass obj = new MyClass();
# Python:
obj = MyClass()   # just call the class

# No access modifiers — everything is "public" by convention.
# _name means "private, don't touch" (just a hint)
```
^q-7vbf


## Functions and Return Values #card
```python
def add(a, b):
    return a + b   # returns int

def do_nothing():
    pass           # pass = no-op (like empty {})

def returns_multiple():
    return 1, 2, 3  # actually returns a TUPLE

x, y, z = returns_multiple()  # tuple unpacking — very common
```

```python
def greet(name: str) -> str:   # "name should be str, returns str"
    return f"Hello {name}"

# These ALL work (Python doesn't care):
greet("Alice")      #  works
greet(123)          #  works (no error!)
greet(["list"])     #  works
```
^q-w25d

## f-strings (Formatted Strings) #card

The `f` Before Strings = f-strings (Formatted Strings). **What it does:** Injects variables directly into strings.

```python
name = "Rex"
age = 3
# Old way (Java-like):
print("My dog " + name + " is " + str(age) + " years old")
# Python f-string (cleaner):
print(f"My dog {name} is {age} years old")
#                           ^^            ^^ variables go in { }
```

```python
x = 5
print(f"{x} squared is {x*x}")           # "5 squared is 25"
print(f"Pi is {3.14159:.2f}")            # "Pi is 3.14" (formatting)
print(f"{'hello'.upper()}")              # "HELLO" (call methods)
```
^q-ekns

## The `enumerate()` Function #card

The `enumerate()` Function. **What it does:** Gives you both index AND value when looping.

```python
# Without enumerate (C/Java style):
items = [10, 20, 30]
i = 0
for value in items:
    print(f"index {i}: {value}")
    i += 1
# With enumerate (Pythonic):
for i, value in enumerate([10, 20, 30]):
 #  ^       ^                     ^
# index  value            list
    print(f"index {i}: {value}")
# Output:
# index 0: 10
# index 1: 20
# index 2: 30

```

```python
# Find index of an item
for i, value in enumerate(my_list):
    if value == target:
        print(f"Found at index {i}")
        break
```
^q-zpbp
## Python Data Types (vs. Java/C) #card

| C/Java concept   | Python equivalent           | Notes                                      |
| ---------------- | --------------------------- | ------------------------------------------ |
| Arrays           | `list` = `[1, 2, 3]`        | Mutable, can mix types `[1, "hello", 3.5]` |
| Fixed arrays     | `tuple` = `(1, 2, 3)`       | **Immutable** — like `final` array         |
| HashMaps / Dicts | `dict` = `{"key": "value"}` | `my_dict["key"]` or `my_dict.get("key")`   |
| `null`           | `None`                      | Capital N. `if x is None:` (not `==`)      |
| `boolean`        | `True`, `False`             | Capital T/F.                               |
Note:

```java
# This creates a reference, not a copy!
a = [1, 2, 3]
b = a        # b points to same list
b.append(4)
print(a)     # [1, 2, 3, 4]  ← a changed!

# To copy: b = a.copy() or b = a[:]
```
^q-ip9s


## List Comprehensions #card
```python
# Java-style:
squares = []
for x in range(10):
    squares.append(x*x)

# Pythonic:
squares = [x*x for x in range(10)]   # read: "make a list of x*x for each x in range"

# With condition:
evens = [x for x in range(20) if x % 2 == 0]
# Reads like English!
```
^q-bhhh


## The `with` Statement (Resource Management) #card

Instead of `try/finally` for files/sockets:
```python
# Java: try-with-resources
# Python:
with open("file.txt", "r") as f:
    content = f.read()
# File automatically closed when block exits — even on error.
```
^q-rn5z


## Classes #card
```python
class Dog:
    # Constructor (__init__ = initialize)
    def __init__(self, name):    # "self" = "this"
        self.name = name         # instance variable
        self._age = 0            # convention: private

    # Method
    def bark(self):
        print(f"{self.name} says woof!")

    # Static method (no self)
    @staticmethod
    def info():
        return "Dogs are mammals"

# Usage:
d = Dog("Rex")
d.bark()          # Rex says woof!
print(Dog.info()) # Dogs are mammals
```

- No interfaces, no abstract classes (unless you import `abc`).
^q-4gzn

## Imports #card
```
import math                    # math.sqrt(25)
from math import sqrt          # sqrt(25) — no prefix
from collections import defaultdict  # very common
import numpy as np             # alias (common for libraries)
```
^q-ebtk

## The 3 Most Confusing Things (With Fixes) #card

| Confusion            | Why                                                                        | Python way                                                                                 |
| -------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **`==` vs `is`**     | `==` checks value, `is` checks identity (memory address)                   | Use `==` for equality. Use `is` only for `None`, `True`, `False`.                          |
| **Mutable defaults** | `def f(lst=[]):` reuses same list!                                         | Use `def f(lst=None):` and create new inside.                                              |
| **Variable scope**   | Functions can read outer vars but can't assign without `global`/`nonlocal` | If you assign to a variable inside a function, it's local. Use `global x` to modify outer. |
^q-r537

## Quick Cheat Sheet for Reading Python Code #card

| What you see                 | What it means                                                |
| ---------------------------- | ------------------------------------------------------------ |
| `if __name__ == "__main__":` | This file is being run directly (not imported)               |
| `*args, **kwargs`            | Variable-length arguments (`*` for list, `**` for dict)      |
| `lambda x: x*2`              | Anonymous function (like arrow functions in JS, but limited) |
| `@decorator`                 | A function that wraps another function (like annotations)    |
| `_` (single underscore)      | Convention: "I don't care about this value"                  |
| `x: int = 5`                 | **Type hint** (optional, not enforced) — just documentation  |
| `raise ValueError("msg")`    | Throws exception                                             |
^q-ebk6
## `*args` and `**kwargs` — Variable Arguments #card
**What they do:** Let your function accept any number of arguments.
```python
# *args = "arguments" (tuple of positional args)
def sum_all(*args):
    total = 0
    for num in args:
        total += num
    return total
print(sum_all(1, 2, 3))        # 6
print(sum_all(10, 20, 30, 40)) # 100
# args is (1,2,3) or (10,20,30,40)
# **kwargs = "keyword arguments" (dict of named args)
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")
print_info(name="Alice", age=30, city="NYC")
# Output:
# name: Alice
# age: 30
# city: NYC
# kwargs is {"name": "Alice", "age": 30, "city": "NYC"}
```

```python
def greet(greeting, *names, **options):
    # greeting = required first param
    # *names = any number of additional args
    # **options = any number of named args
    print(greeting, names, options)

greet("Hello", "Alice", "Bob", excited=True)
# Hello ('Alice', 'Bob') {'excited': True}
```
^q-mz5y
## Simple Example
```python
def main():
    numbers = [1, 2, 3, 4, 5]
    total = 0
    for num in numbers:
        total += num
    print(f"Sum: {total}")

if __name__ == "__main__":
    main()
```



---
[[Python]]