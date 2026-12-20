---
title: Performance
publish: true
date created: 2026-09-10
tags:
  - frontend
  - basic
flashcards:
  q-s4j7: { nid: 1797765413506, hash: tyjme2ta, sync: reb86fuh }
  q-374c: { nid: 1797765413551, hash: d845n6vi, sync: iu4gn5k6 }
  q-zu6k: { nid: 1797765413604, hash: scb2hp8u, sync: v3b58nt5 }
  q-wmkq: { nid: 1797765413657, hash: yu3dtt76, sync: 2vbzkgag }
  q-xui2: { nid: 1797765413712, hash: 2sr8sgnr, sync: tkwdwm7c }
---
## Performance #card

Performance means making the application do **less unnecessary work** and load only what is needed.

---
^q-s4j7

## Memoization #card

Memoization means:

> **Remember the result of an expensive calculation so you don't have to calculate it again unnecessarily.**

Imagine:

```
calculateStatistics(10,000 tasks)
```

takes 100ms.

If the inputs haven't changed:

```
same input
   ↓
use previous result
```

instead of calculating again.

In frontend frameworks you'll encounter things like:

```
computed values
memoized components
memoized functions
```

depending on the framework.

---
^q-374c

## Code splitting #card

Instead of sending the entire application to the browser at once:

```
1 MB JavaScript
```

you can split it:

```
main.js
tasks.js
admin.js
reports.js
```

Then load `admin.js` only when the user visits the admin section.

---
^q-zu6k

## Lazy loading #card

Lazy loading means:

> **Don't load something until it is actually needed.**

For example:

```
User opens application

Load:
✓ Dashboard
✓ Navbar

Don't load:
✗ Admin panel
✗ Reports
✗ Settings
```

When the user opens Reports:

```
load reports.js
```

This can significantly improve initial load performance for large applications.

---
^q-wmkq

## Preventing extra computations #card

Suppose you have:

```
const expensiveResult = calculateSomething(tasks)
```

and `tasks` haven't changed.

There's no reason to repeatedly calculate it just because some unrelated UI state changed.

So performance optimization is largely about:

```
What changed?
      ↓
What actually needs to update?
      ↓
Do only that work.
```

**Important warning:**

Don't blindly optimize everything.

First understand the application and identify actual bottlenecks.



---
[[Frontend]]
[[My-Journey-In-Codeless]]
^q-xui2