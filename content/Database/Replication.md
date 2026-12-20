---
title: Replication
publish: true
date created: 2026-11-10
tags:
  - database
  - dba-agent
flashcards:
  q-7g99: { nid: 1797765422333, hash: chmweuc3, sync: nftd9p4x }
---
## Replication #card

Replication means maintaining copies of database data on other servers.

For example:

- Primary database: handles writes.
    
- Standby database: receives changes from the primary.
    
- Read replicas: can potentially serve read queries.
    

PostgreSQL supports streaming replication.

---
[[Database]]
^q-7g99