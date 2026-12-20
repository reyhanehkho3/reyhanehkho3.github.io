---
title: Data Fetching and Async States
publish:
date created: 2026-09-10
tags:
  - frontend
  - basic
flashcards:
  q-qk3j: { nid: 1797765416282, hash: 5yrwk5i7, sync: 3gfxb77t }
  q-ait7: { nid: 1797765416325, hash: 3nvgmhu3, sync: 25u9qe53 }
  q-7gim: { nid: 1797765416388, hash: f8susi47, sync: 2h7m6356 }
  q-ryvv: { nid: 1797765416455, hash: hsksyhkq, sync: nptskpd3 }
  q-mzzq: { nid: 1797765416535, hash: iabmfyy4, sync: dtwsaa9a }
---
## Data Fetching and Async States #card

Frontend applications constantly communicate with APIs.

For example:

```
Frontend
   ↓
GET /api/tasks
   ↓
Backend
   ↓
Database
```

But the response doesn't arrive immediately.

Therefore, you have different states.
^q-qk3j

## Loading State #card

The request hasn't finished.

```
Loading...
```

Example:

```
GET /api/tasks
       ↓
   loading = true
       ↓
   "Loading tasks..."
```

---
^q-ait7

## Success State #card

The request worked.

```
GET /api/tasks
       ↓
200 OK
       ↓
display tasks
```

---
^q-7gim

## Error State #card

Something went wrong.

```
GET /api/tasks
       ↓
500 Internal Server Error
       ↓
"Could not load tasks."
```

So conceptually:

```
        ┌── Loading
Request ┤
        ├── Success
        └── Error
```

> [!example] Example
> ```
> TaskList
> 
> if loading:
>     "Loading..."
> 
> else if error:
>     "Failed to load tasks."
> 
> else:
>     show tasks
> ```
^q-ryvv

## Why fetching tools exist #card

You can manually do:

```
fetch("/api/tasks")
```

But larger applications need more functionality:

```
fetch
├── caching
├── retries
├── refetching
├── request deduplication
├── stale data management
└── loading/error states
```

Tools/libraries such as TanStack Query help manage **server state and data fetching**.

The important concept isn't memorizing a particular library.

Understand:

> **Fetching data is asynchronous, so the UI must represent the different stages of the request.**

---
[[Frontend]]
[[My-Journey-In-Codeless]]
^q-mzzq