---
title: Memory Leak
publish: true
date created: 2026-12-26
flashcards:
  q-t8dy: { nid: 1798292543046, hash: zmqsifmq, sync: rhxtahm6 }
  q-65ix: { nid: 1798292543103, hash: u3bu6hpm, sync: 9hjhbdpt }
  q-8a7s: { nid: 1798292543174, hash: 6xgseid6, sync: zjx3gbe9 }
  q-dxbx: { nid: 1798292543249, hash: bprffyfr, sync: b2yegayc }
  q-ti6b: { nid: 1798292543318, hash: xcda33h2, sync: gkpg33er }
---
## Memory Leak #card

A **memory leak** happens when an application keeps using memory (RAM) that it no longer needs, because it fails to release that memory.

As a result, the application's memory usage can continuously increase over time.

> [!example] Simple Example
> Imagine your application needs RAM to process user requests.
>
> Every time a user opens a page, the application allocates some memory.
>
> Normally, when that memory is no longer needed, it should be released so it can be reused.
>
> But imagine the application keeps holding onto that memory.
>
> ```text
> Memory usage:
>
> 4 GB → 8 GB → 12 GB → 16 GB → 24 GB
> ```
>
> Eventually, the application may consume most of the available RAM.
^q-t8dy

## What Happens When a Memory Leak Occurs? #card

1. The application allocates memory.
2. It finishes using that memory.
3. It fails to release the memory or remove the references preventing its cleanup.
4. More memory gets allocated for new operations.
5. Memory usage keeps increasing.
6. Eventually, the application may slow down, crash, or run out of memory.

> [!example] Simple JavaScript Example
> Consider this code:
>
> ```javascript
> const users = [];
>
> function addUser(user) {
>     users.push(user);
> }
> ```
>
> Every time `addUser()` runs, a new user is added to the `users` array.
>
> But we never remove old users!
>
> If this application keeps running and the array keeps growing, it will consume more and more RAM.
>
> This is a potential memory leak if those stored users are no longer needed.
^q-65ix

## Common Causes of Memory Leaks #card

| Cause | Explanation |
| --- | --- |
| Unused references | Keeping references to objects that are no longer needed. |
| Event listeners | Adding event listeners without removing them when they're no longer needed. |
| Timers | Creating intervals without clearing them. |
| Global variables | Storing unnecessary data in global variables. |
| Caches | Keeping cached data indefinitely without limits or expiration. |
^q-8a7s

## Memory Leak Impact #card

- **High RAM usage:** The application consumes more memory over time.
- **Performance degradation:** The system may spend more time managing memory.
- **Application crashes:** The application may run out of available memory.
- **Server problems:** Other applications running on the same server may also be affected.
^q-dxbx

## Detecting a Memory Leak #card

You can monitor your application's RAM usage over time.

For example:

![[memroy-leak.png]]

**Application memory usage**

Illustrative example of memory usage increasing over time.

Potential memory leak: Memory usage keeps increasing instead of stabilizing.

Increasing memory usage alone doesn't prove there's a memory leak. Your application might simply be handling more users or caching more data.

**Tools developers can use to investigate:**

- Chrome DevTools → Memory
- Node.js heap snapshots
- Heap profilers
- Application monitoring tools

**Remember:** A memory leak is not simply an application using a lot of RAM. It's an application retaining memory that it no longer needs, preventing that memory from being reclaimed.

---
[[Backend]]
[[Node-js]]
[[JavaScript]]
[[Monitoring]]
[[Cache]]
[[RAM&CPU]]
^q-ti6b
