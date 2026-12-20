---
title: Regression Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
flashcards:
  q-9vru: { nid: 1797764580314, hash: xyqd389q, sync: 6gfzx28d }
---
## Regression Test #card

A **regression test** checks that old functionality still works after changes.

> [!example] Example
> You add:
>
> ```text
> Feature:
> Allow users to upload images
> ```
>
> A bug appears:
>
> ```text
> Login no longer works
> ```
>
> You fix it and add a regression test:
>
> ```text
> Login should always work
> ```
>
> Later changes cannot break it silently.

Think:

> "We had this bug before. Make sure it never comes back."

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
^q-9vru