---
title: Lock management
publish: true
date created: 2026-11-10
tags:
  - dba-agent
flashcards:
  q-w89u: { nid: 1797765425265, hash: 5f2fxtw8, sync: jkiu2grj }
---
## Lock Management #card
Imagine transaction A updates a row but doesn't commit.

Transaction B tries to update the same row.

Transaction B might have to wait.

This is called lock contention.

DBAs investigate:

- Blocking queries.
    
- Long-running transactions.
    
- Deadlocks.
    
- Lock waits.
    

Useful PostgreSQL views include:

```
SELECT *
FROM pg_stat_activity;
```

And:

```
SELECT *
FROM pg_locks;
```

---
[[Database]]
[[PostgreSQL]]
^q-w89u
