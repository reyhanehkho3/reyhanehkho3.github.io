---
title: Forms and Validation
publish:
date created: 2026-09-10
tags:
  - basic
flashcards:
  q-qkgd: { nid: 1797765415159, hash: 8j2pscwg, sync: kbvbddp4 }
  q-2fhm: { nid: 1797765415234, hash: ibn6bdpg, sync: 8b6wax8y }
  q-3evx: { nid: 1797765415284, hash: vmx66k3q, sync: sy4f6xx3 }
  q-vsab: { nid: 1797765415353, hash: 7m69hsej, sync: ithdfv53 }
---
Forms are everywhere:

```
Login
Register
Create task
Edit profile
Change password
Search
```

There are several concepts here.

---

## Controlled Input #card

The frontend keeps the input's value in state.

For example:

```
Input
  ↓
username state
  ↓
Input
```

If the user types:

```
reyhaneh
```

your state becomes:

```
username = "reyhaneh"
```

The UI and state remain synchronized.

---
^q-qkgd

## Client-Side Validation (Forms) #card

Validation performed by the frontend **before sending the request**.

For example:

```
Email:
reyhaneh

❌ Invalid email
```

Or:

```
Password:
123

❌ Password must contain at least 8 characters
```

This gives the user immediate feedback.

---
^q-2fhm

## Server-side validation #card

The backend **must validate again**.

For example:

```
Frontend
   ↓
"email looks valid"
   ↓
Backend
   ↓
validate email again
```

Why?

Because users can bypass the frontend.

Someone can directly send:

```
POST /api/register
```

without using your website.

Therefore:

> **Client validation improves UX. Server validation provides actual security/integrity.**

---
^q-3evx

## Schema-based validation #card

Instead of writing dozens of individual checks, you define a schema.

Conceptually:

```
User schema:

username → required
email → valid email
password → minimum 8 characters
age → number
```

Then the validation library checks the entire object.

Common schema-validation libraries include:

- Zod
- Yup
- Valibot

> [!example] Example
> ```
> Register Form
>      ↓
> Schema validation
>      ↓
> valid? ── No → show errors
>   │
>  Yes
>   ↓
> POST /api/register
>   ↓
> Server validation
> ```

---
[[Frontend]]
[[Forms&Validation]]
[[Zod]]
^q-vsab
