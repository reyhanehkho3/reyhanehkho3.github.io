---
title: Exeptions
publish: true
date created: 2026-05-28
tags:
  - java
flashcards:
  q-7njg: { nid: 1797765404696, hash: fgcbyiat, sync: yb27fz5s }
  q-8cwj: { nid: 1797765404749, hash: 4vtk5tck, sync: pt6x5x8x }
---
## Checked Exceptions #card

- **Must be handled** at compile time (try-catch or throws)    
- Extend `Exception` class (but not `RuntimeException`)
- Represent **recoverable** conditions
- Enforced by the compiler
^q-7njg

## Unchecked Exceptions #card

- **Not required** to be handled at compile time
- Extend `RuntimeException`
- Represent **programming errors** or unrecoverable conditions
- Compiler doesn't enforce handling


---
[[Java]]
^q-8cwj