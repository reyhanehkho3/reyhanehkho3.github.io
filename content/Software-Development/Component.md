---
title: Component
publish: true
date created: 2026-08-28
tags:
  - software-development
flashcards:
  q-y8zc: { nid: 1797765385868, hash: k2x3ytad, sync: ih2ti2xa }
  q-ecd8: { nid: 1797765385936, hash: cx8r8gj4, sync: s5cfvmkz }
---
## Component #card

**Definition:** A component is a **distinct, reusable part of a software system** that performs a specific responsibility.  
A component usually has a defined interface through which other parts of the system interact with it.

> [!example] Examples
> 1. A `PaymentService` component processes payments.
> 2. A React `LoginForm` component displays and handles login.
> 3. A database component stores and retrieves customer information.
^q-y8zc

## Module vs. Component #card

A simple way to remember it:

**Module = organizational unit of code**  
**Component = functional building block that interacts with other parts**

For example:

```
E-commerce System
│
├── Payment Module
│   ├── Payment Component
│   ├── Refund Component
│   └── Invoice Component
│
└── User Module
    ├── Login Component
    └── Profile Component
```

The exact distinction can vary depending on the architecture/framework.


---
[[Software-Development]]
[[My-Journey-In-Codeless]]
^q-ecd8