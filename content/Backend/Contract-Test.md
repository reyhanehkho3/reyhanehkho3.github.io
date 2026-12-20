---
title: Contract Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
flashcards:
  q-y5yi: { nid: 1797764597919, hash: 93wvi6au, sync: v7skyp6m }
---
## Contract Test #card

Checks that two services agree on communication.

> [!example] Example
> Frontend expects:
>
> ```json
> {
>  "username": "reyhan"
> }
> ```
>
> Backend accidentally changes:
>
> ```json
> {
>  "name": "reyhan"
> }
> ```
>
> Contract test catches this.

Common in:

- microservices
    
- APIs

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
^q-y5yi
