---
title: tanStackQuery
publish: true
date created: 2026-09-11
flashcards:
  q-ehyx: { nid: 1797765406846, hash: iyy5dryz, sync: k6uv7gtf }
  q-kr7m: { nid: 1797765406903, hash: uz2cwyxi, sync: d4khtwsq }
  q-ri99: { nid: 1797765406946, hash: yga6uhc6, sync: e5zuus2h }
  q-jwj5: { nid: 1797765406997, hash: biay2ugm, sync: 6ipan4rb }
  q-yzde: { nid: 1797765407060, hash: 2xfsddc7, sync: ijmnyvdp }
  q-rbug: { nid: 1797765407136, hash: g528drna, sync: aawvaf28 }
---
## TanStack Query #card

**TanStack Query** is a frontend library for managing **server state** — data that comes from an API/backend.

The simplest mental model:

> **TanStack Query = a smart manager for fetching, caching, updating, and synchronizing API data.**
^q-ehyx

## Without vs. With TanStack Query #card

**Without TanStack Query:**

Suppose you need users from your backend:

```js
const [users, setUsers] = useState([])
const [loading, setLoading] = useState(false)
const [error, setError] = useState(null)

async function fetchUsers() {
  setLoading(true)

  try {
    const response = await fetch("/api/users")
    setUsers(await response.json())
  } catch (err) {
    setError(err)
  } finally {
    setLoading(false)
  }
}
```

You then have to think about:

- Loading
    
- Errors
    
- Caching
    
- Refetching
    
- Retry
    
- Stale data
    
- Pagination
    
- Mutations
    
- Keeping multiple components synchronized
    

TanStack Query handles much of this for you.

---

**With TanStack Query:**

Conceptually:

```js
const { data, isLoading, error } = useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers
})
```

Now TanStack Query manages the server data:

```text
                Backend API
                    │
                    ▼
             TanStack Query
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
        Cache     Loading    Error
          │
          ▼
       Component
```
^q-kr7m

## Why is TanStack Query's cache important? #card

Imagine two components need the same users:

```text
Navbar ────────┐
               │
Dashboard ─────┼──► TanStack Query ──► API
               │          │
UserList ──────┘          ▼
                         Cache
```

Instead of each component independently requesting:

```text
GET /api/users
GET /api/users
GET /api/users
```

TanStack Query can reuse the cached result when appropriate.

---
^q-ri99

## TanStack Query Mutations #card

For example:

```text
POST /api/tasks
PUT /api/tasks/123
DELETE /api/tasks/123
```

TanStack Query has **mutations** for operations that change server data.

A common flow is:

```text
User clicks "Delete"
       ↓
Mutation
       ↓
DELETE /api/tasks/123
       ↓
Success
       ↓
Invalidate/refetch tasks
       ↓
UI shows updated list
```
^q-jwj5

## TanStack Query vs. state management #card

This distinction is **very important**.

**Local/UI state:**

```text
Is modal open?
Selected tab?
Input value?
Dropdown open?
```

Usually handled by React/Vue state.

**Server state:**

```text
Users from API
Tasks from API
Projects from API
Current profile from API
```

TanStack Query is designed specifically for this second category.

```text
Frontend State
│
├── UI state
│     └── useState / Pinia / etc.
│
└── Server state
      └── TanStack Query
```
^q-yzde

## TanStack Query vs. `fetch()` #card

You previously asked about **fetch libraries with caching, retry, etc.** TanStack Query is one of the major examples.

It provides things like:

- Fetching
    
- Caching
    
- Automatic refetching
    
- Retry
    
- Loading/error states
    
- Pagination/infinite queries
    
- Mutations
    
- Cache invalidation
    
- Optimistic updates
    
- Synchronization between components
    

So:

> **`fetch()`** = "Make this HTTP request."

> **TanStack Query** = "Manage the whole lifecycle of this server data."


---
[[Frontend]]
[[My-Journey-In-Codeless]]
[[API]]
[[HTTP]]
[[Vue]]
^q-rbug
