---
title: Error Handling and User Experience
publish: true
date created: 2026-09-10
tags:
  - basic
flashcards:
  q-76p2: { nid: 1797765416040, hash: qhg89qes, sync: je7942gu }
  q-zvkk: { nid: 1797765416107, hash: 64rbyzxh, sync: jeptc93y }
  q-6snt: { nid: 1797765416200, hash: vxhvkt6n, sync: k2f55zdy }
---
Errors are not just backend problems.

Your frontend needs to handle them gracefully.

---

## Error Boundary #card

An **Error Boundary** catches certain errors occurring during rendering/component execution so that one broken part of the UI doesn't necessarily destroy the entire application.

Instead of:

```
Application crashes 💥
```

you might show:

```
Something went wrong.

[Try again]
```

Conceptually:

```
Application
├── Navbar
├── TaskList ← error
└── Footer

        ↓

Error Boundary
        ↓

"Something went wrong"
```

This concept is especially associated with React; Vue has its own error-handling mechanisms rather than React's `ErrorBoundary` API.

---
^q-76p2

## Empty State #card

An **empty state** is not an error.

For example:

```
GET /api/tasks
       ↓
200 OK
       ↓
[]
```

The request succeeded.

There are simply no tasks.

Bad UX:

```
[blank screen]
```

Better:

```
No tasks yet.

Create your first task.

[Create Task]
```

That's an empty state.

---
^q-zvkk

## User Feedback #card

The user should know what happened.

For example:

**Loading:**

```
Loading tasks...
```

**Success:**

```
✓ Task created successfully
```

**Validation error:**

```
Email is required.
```

**API error:**

```
Could not save the task.
Please try again.
```

**Empty state:**

```
You don't have any tasks yet.
```

The goal is:

> **Never make the user guess what the application is doing.**



---
[[Frontend]]
[[My-Journey-In-Codeless]]
[[API]]
[[Vue]]
^q-6snt
