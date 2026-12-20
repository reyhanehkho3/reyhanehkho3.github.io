---
title: API Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
flashcards:
  q-5tu7: { nid: 1797764601920, hash: f55t4wwb, sync: wqv8hijz }
---
## API Test #card

Tests your API endpoints directly.

> [!example] Example
> ```http
> POST /api/login
> ```
>
> Test:
>
> Request:
>
> ```json
> {
>  "email": "test@test.com",
>  "password": "123"
> }
> ```
>
> Response:
>
> ```json
> {
>  "token": "abc123"
> }
> ```

Checks:

- status codes
    
- response format
    
- authentication
    
- validation
    

Tools:

- Postman
    
- Bruno
    
- Supertest

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
^q-5tu7
