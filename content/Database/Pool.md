---
title: Pool
publish: true
date created: 2026-12-19
tags:
  - Sah
flashcards:
  q-y22a: { nid: 1797764582453, hash: tmkwgbh6, sync: iiwyybjm }
  q-f8km: { nid: 1797764582504, hash: fj2nmqbi, sync: gfb82iv3 }
  q-hjs6: { nid: 1797764582559, hash: sivzqvcp, sync: hj69mk3w }
  q-y9sg: { nid: 1797764582616, hash: vsjw8bke, sync: nb8eyyng }
---
## Pool #card

A **Pool** is a collection of reusable resources that can be shared between different operations.

It is a general programming concept, not a special TypeScript keyword.

The main idea is to **create resources once and reuse them instead of creating new ones every time.**
^q-y22a

## Connection Pool Example

Imagine an application that needs to communicate with a PostgreSQL database.

Every time a user sends a request, the application needs a database connection.

Instead of creating a new connection for every request, we can use a **Connection Pool**.

```
import { Pool } from "pg";

const pool = new Pool({
  host: "localhost",
  database: "mydb",
  user: "admin",
  password: "1234",
  max: 10,
});
```

Here:

- `Pool` is provided by the `pg` library.
    
- `max: 10` means the pool can manage up to 10 connections.
    
- `pool` is the object responsible for managing those connections.
    

## How a Pool Works #card

Imagine the pool contains 3 database connections:

1. Application requests a connection.
    
2. Pool gives an available connection to the application.
    
3. Application executes a database query.
    
4. Application releases the connection.
    
5. The connection becomes available for another request.
    

Instead of constantly creating and destroying connections, we reuse them.
^q-f8km

## Why Use Pools? #card

- **Performance:** Creating connections repeatedly can be expensive.
    
- **Resource management:** Limits the number of active connections.
    
- **Reusability:** Resources can be reused by different operations.
    
- **Concurrency:** Multiple requests can use different connections simultaneously.
^q-hjs6
    

## Other Types of Pools #card

|Type|Purpose|
|---|---|
|Connection Pool|Reuses database connections|
|Thread Pool|Reuses worker threads|
|Object Pool|Reuses existing objects|
|Worker Pool|Manages multiple workers|

**Remember:** A Pool is simply a resource management pattern. TypeScript doesn't provide a built-in `Pool` class; libraries can implement and provide their own pool implementations.


---
[[Database]]
[[PostgreSQL]]
[[TypeScript]]
^q-y9sg
