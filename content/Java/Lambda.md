---
title: Lambda
publish: true
date created: 2026-05-28
tags:
  - java
flashcards:
  q-u72i: { nid: 1797765404303, hash: 3ru7a5uw, sync: 9jj6323a }
  q-tqe9: { nid: 1797765404349, hash: m3ek2vzs, sync: cyzfbnru }
---
## Lambda #card

- It can be used in the methods that need functions as parameter.

> [!example] Example
> ```java
> numbers.sort((a,b) -> a.compareTo(b));
> ```
^q-u72i


## forEach #card
- Usually combined with Lambda.
- **Iterating with forEach** → Set is **read-only** during iteration (cannot modify).
So It's advised to use it for things that wouldn't modify the set.



---
[[Java]]
^q-tqe9