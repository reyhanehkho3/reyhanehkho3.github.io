---
title: Payload
publish: true
date created: 2026-09-11
tags:
  - backend

flashcards:
  q-3xuw: { nid: 1797764583080, hash: qcm54zyy, sync: 7xqmq2id }
  q-ktux: { nid: 1797764583153, hash: nzveu45a, sync: jg4vzz87 }
  q-uauh: { nid: 1797764583221, hash: kbvy5arz, sync: 8wvx3478 }
  q-yyp3: { nid: 1797764583279, hash: 53niqu58, sync: n4v5i5hm }
---
## Payload #card

**Payload** means the **actual data being carried inside a message/request/response**.

The word comes from transportation:

```text
Truck
 └── Payload = the actual goods being transported
```

In software:

```text
HTTP Request
 ├── Headers (metadata)
 └── Payload (actual data)
```

> [!example] Example: HTTP request
> Imagine creating a user:
>
> ```http
> POST /api/users
> ```
>
> Headers:
>
> ```http
> Authorization: Bearer abc123
> Content-Type: application/json
> ```
>
> Payload (body):
>
> ```json
> {
>   "username": "reyhan",
>   "email": "reyhan@example.com",
>   "password": "123456"
> }
> ```
>
> The payload is the information you actually want to send.

---
^q-3xuw

## Payload vs. Headers #card

**Headers:**

Metadata about the request:

```http
Content-Type: application/json
Authorization: Bearer token
Accept: application/json
```

Meaning:

> "How should this request be handled?"

---

**Payload:**

The content:

```json
{
  "title": "Learn APIs",
  "status": "TODO"
}
```

Meaning:

> "What data am I sending?"

> [!example] Example: Response payload
> Backend response:
>
> ```http
> 200 OK
> ```
>
> Response payload:
>
> ```json
> {
>   "id": 15,
>   "name": "Task 1",
>   "status": "DONE"
> }
> ```
>
> The frontend receives this payload and displays it.

---
^q-ktux

## Payload in JWT #card

You may also hear about a JWT payload.

A JWT has three parts:

```text
JWT
 |
 ├── Header
 ├── Payload
 └── Signature
```

Example payload:

```json
{
  "userId": 123,
  "role": "ADMIN",
  "exp": 1750000000
}
```

This contains **claims** about the user.

Important:

- JWT payload is **encoded**, not encrypted.
    
- Don't put secrets like passwords inside it.
    

---
^q-uauh

## Payload in Messaging Systems #card

Example with RabbitMQ:

```text
Message
 ├── Metadata
 │     └── timestamp, routing key
 │
 └── Payload
       └── "Send email to user 123"
```

---

**Simple definition:**

> **Payload = the meaningful data being transported, not the information about the transport.**

A good mental shortcut:

- **Headers = information about the message**
    
- **Payload = the message itself**

---
[[Backend]]
[[My-Journey-In-Codeless]]
^q-yyp3