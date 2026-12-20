---
title: Race Condition
publish:
date created: 2026-08-29
tags:
  - backend

flashcards:
  q-347d: { nid: 1797764581150, hash: cbwetkgv, sync: 8beecc3a }
---
## Race Condition #card

**Definition:** A race condition happens when multiple operations access/change shared data concurrently and the final result depends on the order in which they execute.  
**The dangerous part is that each operation can look correct individually, while their combination produces an incorrect result.**

> [!example] Examples
> 1. Two customers buy the **last product** simultaneously.
> 2. Two users receive the **last available discount code**.
> 3. Two bank withdrawals happen simultaneously and both read the same account balance.

**Typical solution:** transactions, locks, atomic database operations, optimistic concurrency, etc.


---
[[Backend]]
[[My-Journey-In-Codeless]]
^q-347d