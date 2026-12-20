---
title: Log Levels
publish:
date created: 2026-09-11
tags:
  - backend

  - log

flashcards:
  q-nnfn: { nid: 1797764588427, hash: j7v8cz5n, sync: fv6sb4th }
  q-uri4: { nid: 1797764588480, hash: ag8c3i92, sync: n3ib2f2g }
  q-cxh5: { nid: 1797764588561, hash: cye7azg5, sync: gpgyktrj }
  q-tw78: { nid: 1797764588630, hash: fkj42795, sync: xwb69y8p }
  q-2s3j: { nid: 1797764588683, hash: atcrdjz9, sync: nv8v4r4q }
  q-i9b7: { nid: 1797764588749, hash: c237vpdr, sync: ja8jrg8q }
  q-e6tq: { nid: 1797764588799, hash: 3im8tiq8, sync: zmhxv7vm }
  q-xnm3: { nid: 1797764588859, hash: et9srrjf, sync: rpvdd48i }
  q-3g95: { nid: 1797764588911, hash: qgww6b2v, sync: 98qfejeb }
  q-u9j8: { nid: 1797764588989, hash: jdz9ggu4, sync: 2jfcp8y4 }
---
## Log Levels #card

**Log levels** tell you how important or severe a log message is.

Think of them as a way to classify what your backend is reporting.

A common hierarchy is:

```text
TRACE
  ↓
DEBUG
  ↓
INFO
  ↓
WARN
  ↓
ERROR
  ↓
FATAL
```

Not every logging library supports all of these.

---
^q-nnfn

## TRACE Log Level #card

**Very detailed information for tracing exactly what the program is doing.**

> [!example] Example
> ```text
> TRACE Entering TaskService.createTask()
> TRACE taskId = 42
> TRACE Checking project membership
> TRACE Query completed in 12ms
> ```

Usually only useful when debugging complicated problems.

---
^q-uri4

## DEBUG Log Level #card

Information useful to **developers while debugging**.

> [!example] Example
> ```text
> DEBUG User 42 requested project 10
> DEBUG Querying tasks for project 10
> DEBUG Found 15 tasks
> ```

You generally don't want huge amounts of DEBUG logs in production.

---
^q-cxh5

## INFO Log Level #card

Normal, meaningful events that show that the system is working.

> [!example] Examples
> ```text
> INFO Server started on port 3000
> INFO User 42 logged in
> INFO Task 15 created
> INFO Database connection established
> ```

Think:

> **"Something happened, and it's useful to know."**

This is often your default production log level.

---
^q-tw78

## WARN Log Level #card

Something unusual or potentially problematic happened, **but the application can continue working**.

> [!example] Examples
> ```text
> WARN Login failed for user 42
> WARN API request took 2.5 seconds
> WARN Database connection pool is 80% full
> WARN Refresh token is close to expiration
> ```

Think:

> **"Something isn't quite right."**

A warning isn't necessarily an error.

---
^q-2s3j

## ERROR Log Level #card

Something failed and an operation couldn't be completed correctly.

> [!example] Examples
> ```text
> ERROR Failed to create task
> ERROR Database query failed
> ERROR Payment processing failed
> ERROR Unable to send notification
> ```

The application might still be running.

For example:

```text
Request A → ERROR
Request B → works
Request C → works
```

One operation failed, but the entire server isn't necessarily dead.

---
^q-i9b7

## FATAL Log Level #card

A **critical error that prevents the application from continuing**.

> [!example] Example
> ```text
> FATAL Database connection cannot be established
> FATAL Application configuration is invalid
> ```

For example:

```text
Application starts
      ↓
Cannot connect to database
      ↓
Cannot function
      ↓
FATAL
      ↓
Process exits
```

Some logging libraries don't use `FATAL` and simply use `ERROR`.

---
^q-e6tq

## How Log Level Filtering Works #card

This is one of the most useful things to understand.

Suppose your configured log level is:

```text
INFO
```

You generally see:

```text
INFO
WARN
ERROR
FATAL
```

but not:

```text
DEBUG
TRACE
```

Because DEBUG and TRACE are considered less severe/detailed than INFO.

For example:

```text
Configured level: INFO

TRACE  ❌
DEBUG  ❌
INFO   ✅
WARN   ✅
ERROR  ✅
FATAL  ✅
```

If you configure:

```text
DEBUG
```

you get:

```text
DEBUG  ✅
INFO   ✅
WARN   ✅
ERROR  ✅
FATAL  ✅
```

---
^q-xnm3

## In a Backend

Imagine your API receives:

```http
POST /api/tasks
```

Your logs might look like:

```text
INFO  POST /api/tasks
DEBUG Request body validated
DEBUG User 42 has ADMIN role
INFO  Task created: id=15
```

If something goes wrong:

```text
INFO  POST /api/tasks
DEBUG User 42 has ADMIN role
ERROR Failed to insert task into database
```

---

## Log Level vs. Log Message #card

These are different things.

```text
INFO: User logged in
```

Here:

```text
INFO
```

is the **log level**.

And:

```text
User logged in
```

is the **log message**.

A structured logger might produce:

```json
{
  "level": "info",
  "message": "User logged in",
  "userId": 42
}
```

This is called **structured logging**, and it's very useful in production.

---
^q-3g95

## Core Log Levels to Focus On #card

For your backend projects, you don't need to worry about every possible level initially.

Learn these four very well:

```text
DEBUG → Developer details

INFO  → Normal important events

WARN  → Something unusual/problematic

ERROR → Something failed
```

A simple rule:

> **DEBUG = "What is the code doing?"**  
> **INFO = "What happened normally?"**  
> **WARN = "Something might be wrong."**  
> **ERROR = "Something went wrong."**


---
[[Backend]]
[[My-Journey-In-Codeless]]
^q-u9j8