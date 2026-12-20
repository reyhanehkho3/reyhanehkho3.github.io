---
title: Lua
publish: true
date created: 2026-12-08
tags:
  - Sah
flashcards:
  q-t23a: { nid: 1797764587754, hash: 5hajmx2i, sync: f5v75tp8 }
  q-6z4d: { nid: 1797764587825, hash: b5dxrmtx, sync: 95xeyumb }
  q-9n9a: { nid: 1797764587882, hash: 4imdknmf, sync: ezimsthh }
  q-9cxv: { nid: 1797769783397, hash: s6erx2pu, sync: f6m5khfm }
  q-y9ff: { nid: 1797764588009, hash: fpmtstg4, sync: 95gwntqg }
---
## Lua #card

Lua is a lightweight programming language that can be embedded inside other applications.

It is often used to add specific functionality to an existing application without writing that functionality in the application's main programming language.

For example, an application written in TypeScript can use Lua scripts to perform certain operations inside Redis.
^q-t23a

## How Lua Works with TypeScript and Redis #card

There are three main components:

- **TypeScript:** The main programming language that handles the application's logic.
    
- **Redis:** A fast data store used to keep temporary information, such as login attempts and user Sessions.
    
- **Lua:** A scripting language that Redis can execute directly.
    

A Session represents the state of a user being logged in.

The execution flow looks like this:

```
TypeScript
    |
    | Sends a Lua script
    v
Redis
    |
    | Executes the script
    v
Checks and updates data
    |
    | Returns the result
    v
TypeScript
```

Lua does not run as a separate service. Redis executes the script internally.
^q-6z4d

## Why Use Lua with Redis? #card

Sometimes, an operation requires several steps that must happen together.

For example, when a user completes the login process, the application needs to:

1. Check that the login attempt is valid and the one-time code has been verified.
    
2. Check that a Session has not already been created for that login attempt.
    
3. Create the Session.
    
4. Mark the login attempt as `completed`.
    

If TypeScript sends separate Redis commands for these steps, another request could execute between them.

This can cause a race condition.
^q-9n9a

## Race Condition (Lua) #card

Imagine two requests trying to complete the same login attempt at almost the same time.

Without atomic execution, both requests could check that no Session exists and then create their own Sessions.

Lua prevents this problem by executing the script as one atomic operation.

**Atomic means that other Redis commands cannot execute in the middle of the script.**

The first request creates the Session and completes the login attempt. The second request then sees that the attempt is already completed and cannot create another Session.
^q-9cxv

## Lua Operations in Redis #card

Lua can be used for operations that involve checking and changing Redis data together.

For example:

|Operation|What Lua does|
|---|---|
|Create Session|Creates the Session and completes the login attempt atomically.|
|Validate Session|Checks whether the Session is valid without extending its expiration time.|
|Refresh Session|Extends the inactivity timeout while respecting the maximum Session lifetime.|
|Delete Session|Removes the Session when the user logs out or access is revoked.|

For Session refresh, Lua can also ensure that a deleted Session is not accidentally recreated.
^q-y9ff

## How Lua Is Called from TypeScript

Redis provides a command called `EVAL` that allows applications to send Lua scripts for execution.

In TypeScript, this can be done using `redis.eval(...)`.

For example:

```
const script = `
    local value = redis.call("GET", KEYS[1])
    return value
`;

const result = await redis.eval(script, {
    keys: ["my-key"],
    arguments: [],
});
```

This is a simplified example.

Here's what happens:

1. TypeScript defines a Lua script as a string.
    
2. `redis.eval(...)` sends the script to Redis.
    
3. Redis executes the Lua code.
    
4. The result is returned to TypeScript.
    

The Lua scripts can be stored in a file such as `lua.ts`, while a file such as `repository.ts` can handle calling Redis and executing them.

## The Main Idea

Lua is a programming language that can be used inside Redis to execute custom logic.

When an operation involves multiple related checks and changes, Lua allows Redis to execute them atomically.

This is particularly useful for authentication and Session management, where concurrent requests must not create duplicate Sessions or incorrectly change the state of a login attempt.

**In short:** TypeScript decides what needs to happen, Redis stores the data, and Lua allows Redis to perform multiple related operations together without another Redis command interfering between them.


---
[[Programming-Languages]]
[[Redis]]
[[TypeScript]]
