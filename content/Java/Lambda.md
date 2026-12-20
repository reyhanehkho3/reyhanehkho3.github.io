---
title: Lambda
publish: true
date created: 2026-05-28
tags:
  - java
---
## Lambda #card

- It can be used in the methods that need functions as parameter.

> [!example] Example
> ```java
> numbers.sort((a,b) -> a.compareTo(b));
> ```


## forEach #card
- Usually combined with Lambda.
- **Iterating with forEach** → Set is **read-only** during iteration (cannot modify).
So It's advised to use it for things that wouldn't modify the set.



---
[[Java]]