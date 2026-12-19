---
title: Contract Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
---
Checks that two services agree on communication.

Example:

Frontend expects:

```json
{
 "username": "reyhan"
}
```

Backend accidentally changes:

```json
{
 "name": "reyhan"
}
```

Contract test catches this.

Common in:

- microservices
    
- APIs

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
