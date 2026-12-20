---
title: Prisma
publish: true
date created: 2026-09-11
flashcards:
  q-n3ww: { nid: 1797765423305, hash: cvh5bypv, sync: 39ag8xcr }
  q-ra86: { nid: 1797765423354, hash: fii692vu, sync: s9gtazbs }
  q-fzwd: { nid: 1797765423442, hash: 667dtkx8, sync: k5d3axps }
---
## Prisma #card

**Prisma** is a **database toolkit for Node.js/TypeScript**. It is most commonly used as an **ORM**.

Think of it like this:

```text
Your Node.js / Express code
          ↓
       Prisma
          ↓
      PostgreSQL
```

> [!example] Example
> Suppose your PostgreSQL database has:
>
> ```text
> users
> ----------------
> id
> name
> email
> ```
>
> With Prisma, you can write:
>
> ```js
> const users = await prisma.user.findMany();
> ```
>
> Instead of writing:
>
> ```sql
> SELECT * FROM users;
> ```
>
> Prisma handles the communication with PostgreSQL for you.
^q-n3ww

## Prisma Parts (Client, Schema, Migrate) #card

**1. Prisma Client**

The code you use in your application:

```js
const user = await prisma.user.findUnique({
  where: { id: 5 }
});
```

**2. Prisma Schema**

You describe your database structure in `schema.prisma`:

```prisma
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}
```

From this, Prisma knows what a `User` looks like.

**3. Prisma Migrate**

Helps manage database schema changes.

For example:

```text
Add User
   ↓
Add Task
   ↓
Add relationship User → Task
   ↓
Change email constraint
```

Prisma can generate/apply migrations for these changes.
^q-ra86

## Prisma vs. PostgreSQL #card

Don't confuse them:

```text
PostgreSQL
= actual database
= stores your data

Prisma
= application-side database toolkit/ORM
= helps your code communicate with PostgreSQL
```

For your Express projects, you could have:

```text
Vue frontend
     ↓
Express API
     ↓
Prisma
     ↓
PostgreSQL
```

So when you previously saw:

> **"PostgreSQL + Prisma"**

it means **PostgreSQL is the database, and Prisma is the tool your Node.js backend uses to work with that database.**

---
[[Database]]
[[ORM]]
[[My-Journey-In-Codeless]]
[[PostgreSQL]]
[[TypeScript]]
^q-fzwd
