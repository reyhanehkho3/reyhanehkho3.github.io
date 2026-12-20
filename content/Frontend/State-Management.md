---
title: State Mangement
publish: true
date created: 2026-09-10
tags:
  - basic
flashcards:
  q-qidw: { nid: 1797765410370, hash: kpvt9y8t, sync: 9hsx4xdc }
  q-eaua: { nid: 1797765410436, hash: uqeidc6g, sync: metjxh5x }
  q-8aw8: { nid: 1797765410512, hash: m8msjg7q, sync: wk4xqmt2 }
  q-4qbj: { nid: 1797765410587, hash: 5f9hfjb5, sync: db345j9p }
  q-dbih: { nid: 1797765410661, hash: g55r98pi, sync: dgz27njv }
---
## State Management #card

**State** is information that can change while your application is running.

For example:

```
isMenuOpen = true
username = "Reyhaneh"
tasks = [...]
isLoading = false
```

There are three important categories.

---
^q-qidw

## Local State #card

State that belongs to one component.

Example:

```
isDropdownOpen
```

Only the dropdown cares about it.

```
UserMenu
└── isDropdownOpen
```

You don't need a global state system for this.

> [!example] Example
> ```
> Button clicked
>      ↓
> isDropdownOpen = true
>      ↓
> dropdown appears
> ```

---
^q-eaua

## Global State #card

State shared by many unrelated components.

For example:

```
Current logged-in user
Theme
Shopping cart
Authentication state
```

You might have:

```
Navbar ─────┐
            │
Dashboard ──┼──→ User State
            │
Profile ────┘
```

A state-management library/store can hold this shared state.

In Vue, for example, **Pinia** is commonly used.

---
^q-8aw8

## Server State #card

This is slightly different.

Server state is data that **belongs to your backend/database** and is retrieved through an API.

For example:

```
GET /api/tasks
```

returns:

```
[
  {
    "id": 1,
    "title": "Fix login bug"
  }
]
```

That data is server state.

It can become outdated:

```
Frontend: task = "Fix login bug"

Backend:
task was renamed to "Fix authentication bug"
```

Now your frontend has stale data.

That's why server state often needs things like:

- caching
- refetching
- synchronization
- invalidation
- retrying
^q-4qbj

## Local vs. Global vs. Server State #card

|Type|Example|Usually belongs to|
|---|---|---|
|Local state|Is menu open?|Component|
|Global state|Current user|Frontend|
|Server state|List of tasks|Backend/database|

**Very important idea:**

Don't put **everything** into global state.

For example:

```
isDropdownOpen
```

probably doesn't belong in your global store.

---
[[Frontend]]
[[My-Journey-In-Codeless]]
[[API]]
[[Pinia]]
[[Vue]]
^q-dbih
