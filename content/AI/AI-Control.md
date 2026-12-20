---
title: Risk, AI Error Control, and Testing
publish: true
date created: 2026-08-12
tags:
  - ai
flashcards:
  q-j3wg: { nid: 1797765447299, hash: rq32ifbh, sync: 8ym8sxv9 }
  q-zkpt: { nid: 1797765447347, hash: spftfm73, sync: 7rugrwac }
  q-zj5i: { nid: 1797765447397, hash: 2kjp44tm, sync: 2uqxd8ft }
---
## Blast Radius Checklist #card

**Before making a change, check the blast radius:**
- Which callers depend on this API?
- Is a schema migration or backward compatibility involved?
- Are retry conditions, race conditions, or duplicate actions possible?
- How do performance, privacy, auth, and cost change?
- How are failures and rollback handled?
^q-j3wg

## Hierarchy of Evidence #card

**From weakest to strongest:**
Agent's claim < reading code < diff < running targeted tests < build/lint < integration/e2e < observing real behavior
^q-zkpt

## Test Pyramid #card

- **Unit:** fast and focused on logic;
- **Integration:** component interactions and dependencies;
- **End-to-End:** real user flows;
- **Static checks:** type checking, linting, and security scanning.

A good test doesn't just cover the happy path; it covers invalid input, boundaries, permissions, dependency failures, and regressions. The goal is not a numeric coverage metric — it's risk reduction.

---
[[AI]]
^q-zj5i
