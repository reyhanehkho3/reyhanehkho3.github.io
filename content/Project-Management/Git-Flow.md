---
title: Git Flow
publish: true
date created: 2026-09-11
tags:
  - git
flashcards:
  q-7mqg: { nid: 1797765390414, hash: aujfmjkm, sync: zc3qes9f }
  q-j7c5: { nid: 1797765390483, hash: at6pu53v, sync: hbybcyk3 }
  q-dmcv: { nid: 1797765390556, hash: 6qbjny4g, sync: tccbb9g8 }
  q-vj2e: { nid: 1797765390615, hash: 3kqi9dfn, sync: pcnbemdj }
  q-pbt7: { nid: 1797765390680, hash: 6e3zmhd8, sync: 3c86w7vs }
  q-8eg7: { nid: 1797765390732, hash: fwhup6et, sync: 33j8ffui }
  q-gxvs: { nid: 1797765390783, hash: hscqpkrv, sync: yy3h44r2 }
---
## Git Flow #card

**Git Flow** is a **Git branching strategy**. It defines how you create and use branches while developing features, fixing bugs, and releasing versions.

The basic idea is:

```text
main
  │
  ├── develop
  │     │
  │     ├── feature/login
  │     ├── feature/tasks
  │     └── feature/profile
  │
  └── release / hotfix
```
^q-7mqg

## Main Branches in Git Flow #card

**`main`**

Contains production/released code.

```text
main
 ↓
what users get
```

**`develop`**

Contains the latest development work before it is released.

```text
develop
 ↓
next version
```
^q-j7c5

## Feature Branch in Git Flow #card

When implementing a feature:

```bash
git checkout develop
git checkout -b feature/login
```

You work on:

```text
feature/login
```

Then merge it into `develop`:

```text
feature/login
       ↓
    develop
```
^q-dmcv

## Release Branch in Git Flow #card

When you're preparing a new version:

```text
develop
   ↓
release/1.2.0
```

You use the release branch for final testing, bug fixes, version numbers, etc.

Then:

```text
release/1.2.0
       ↓
     main
```

and usually also merge the fixes back into `develop`.
^q-vj2e

## Hotfix Branch in Git Flow #card

If production has a critical bug:

```text
main
 │
 └── hotfix/login-bug
          ↓
        main
```

After fixing it, you also merge the fix into `develop`.

---
^q-pbt7

## The Complete Git Flow #card

```text
                  feature/login
                 ↗
develop ────────────────→
   │
   │
   └────→ release/1.2.0 ───→ main
                              ↑
                         hotfix/bug
```
^q-8eg7

## Git Flow vs. Other Workflows #card

**Git Flow is not Git itself.**

Git provides:

```text
branches
commits
merges
tags
```

Git Flow is a **recommended workflow for using those features**.

Also, Git Flow is not the only workflow. Modern teams often use **GitHub Flow** or **trunk-based development**, which are usually simpler.

For a small personal project, you probably **don't need full Git Flow**. A simpler approach like:

```text
main
  ↑
feature/xxx
```

is often enough.

---
[[Git&Github]]
[[My-Journey-In-Codeless]]
^q-gxvs