---
title: Integration Test
publish: true
date created: 2026-09-11
flashcards:
  q-695r: { nid: 1797764591600, hash: pz26wgz9, sync: y9g688x2 }
---
## Integration Test #card

An **integration test** checks whether multiple parts work together.

> [!example] Example
> ```text
> Controller
>     ↓
> Service
>     ↓
> Database
> ```
>
> You test the connection between them.

> [!example] API Example
> Your API:
>
> ```http
> POST /users
> ```
>
> Integration test:
>
> ```text
> Send request
>       ↓
> Controller receives it
>       ↓
> Service creates user
>       ↓
> Database stores user
>       ↓
> Response returns
> ```
>
> Expected:
>
> ```json
> {
>  "id": 1,
>  "username": "reyhan"
> }
> ```

You are testing:

- routes
    
- middleware
    
- services
    
- database interaction
    

**Example tools:**

Backend:

- Supertest
    
- Jest
    
- pytest
    

Frontend:

- React Testing Library
    
- Vue Test Utils

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
[[API]]
[[Middleware]]
[[Vue]]
^q-695r
