---
title: REINDEX
publish: true
date created: 2026-10-11
tags:
  - database
  - dba-agent
flashcards:
  q-2m9y: { nid: 1797765423222, hash: 3jj6gy4g, sync: fh8bzbi2 }
---
## REINDEX #card

Indexes can become inefficient or corrupted.

`REINDEX` rebuilds an index.

```
REINDEX TABLE orders;
```

You might use it when investigating index corruption or certain types of index bloat.

It isn't something you should run routinely without a reason.

---
[[Database]]
^q-2m9y