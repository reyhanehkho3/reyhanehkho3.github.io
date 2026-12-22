---
title: HTTP Status Codes
publish: true
date created: 2026-12-21
flashcards:
  q-bwnu: { nid: 1797927660966, hash: qedi3u4k, sync: hqjfht8c }
  q-zg3v: { nid: 1797927661032, hash: 6nnhuu6h, sync: 7fyvurq3 }
  q-8ast: { nid: 1797927661106, hash: guwh9jg8, sync: t3qk3ax6 }
  q-84fj: { nid: 1797927661179, hash: gjhre9p6, sync: 4586f2dt }
  q-sn8h: { nid: 1797927661252, hash: s3h45wgk, sync: 5xicudjv }
  q-ze3i: { nid: 1797927661321, hash: aq87tjec, sync: 2m56t4pg }
---
## HTTP Status Code Categories #card

**HTTP status codes** are responses sent by a server to indicate the result of an HTTP request. They are divided into five categories:

|Range|Category|Meaning|
|---|---|---|
|1xx|Informational|Request is being processed.|
|2xx|Success|Request was successful.|
|3xx|Redirection|Further action is needed, usually redirection.|
|4xx|Client Error|Something is wrong with the request.|
|5xx|Server Error|The server failed to process a valid request.|
^q-bwnu

## Success Status Codes (2xx) #card

These status codes indicate that the request was successfully processed.

**200 OK** — Request succeeded and the server returns the requested data. Common for fetching or updating data.

**201 Created** — Request succeeded and a new resource was created (often includes a `Location` header). Common for creating users, orders, or uploading resources.

**204 No Content** — Request succeeded, with no response body to return. Common for deleting resources or updates that don't need response data.

> [!example] Examples (200, 201, 204)
> ```http
> GET /api/users → HTTP/1.1 200 OK
> Content-Type: application/json
>
> [
>   { "id": 1, "name": "John" },
>   { "id": 2, "name": "Sarah" }
> ]
> ```
>
> ```http
> POST /api/users → HTTP/1.1 201 Created
> Location: /api/users/123
>
> { "id": 123, "name": "John" }
> ```
>
> ```http
> DELETE /api/users/123 → HTTP/1.1 204 No Content
> ```
^q-zg3v

## Client Error Status Codes (4xx) #card

These status codes indicate that the request has a problem, such as invalid data or insufficient permissions.

**400 Bad Request** — Malformed or invalid request syntax (e.g., broken JSON, missing required parameters).

**401 Unauthorized** — Authentication is missing, expired, or invalid.

**403 Forbidden** — The client is authenticated and the request is understood, but lacks permission (e.g., non-admin accessing an admin endpoint).

**404 Not Found** — The requested resource or endpoint does not exist (or was deleted).

**409 Conflict** — Conflicts with the current state of the resource (e.g., duplicate email registration, outdated version, uniqueness violation).

**422 Unprocessable Content** — Valid request format, but values violate validation or business rules (e.g., `"not-an-email"`, password too weak).

> [!example] Examples (400–422)
> - **400:** `POST /api/users` with incomplete JSON `{ "name": "John",`
> - **401:** `GET /api/profile` with missing or expired token
> - **403:** `DELETE /api/users/123` with `Authorization: Bearer valid-token` (non-admin)
> - **404:** `GET /api/users/999` (user does not exist)
> - **409:** `POST /api/users` with an email already registered
> - **422:** `POST /api/users` with `{ "email": "not-an-email", "age": 15 }`
^q-8ast

## Server Error Status Codes (5xx) #card

These status codes indicate that the server or an upstream service failed to process the request.

**500 Internal Server Error** — Unexpected error inside the server (unhandled exception, backend bug).

**502 Bad Gateway** — A gateway or proxy (e.g., Nginx) received an invalid response from an upstream server (or upstream closed the connection).

**503 Service Unavailable** — The server is temporarily unavailable (maintenance, overload); may include `Retry-After: 60`.

> [!example] Bad Gateway flow
> ```text
> Client → Nginx → Backend API (invalid response) → HTTP/1.1 502 Bad Gateway
> ```
^q-84fj

## HTTP Status Codes Quick Comparison #card

|Status|Meaning|Example|
|---|---|---|
|200|Success|Successfully fetched users|
|201|Created|Successfully created a user|
|204|Success, no body|Successfully deleted a user|
|400|Invalid request|Malformed JSON|
|401|Not authenticated|Missing or invalid token|
|403|Not authorized|User lacks admin permission|
|404|Not found|User doesn't exist|
|409|Conflict|Email already registered|
|422|Validation failed|Invalid email format|
|500|Internal server error|Unexpected backend exception|
|502|Bad gateway|Invalid upstream response|
|503|Service unavailable|Backend temporarily overloaded|
^q-sn8h

## Key HTTP Status Code Differences #card

- **401 vs. 403:** `401` means you haven't authenticated; `403` means you're authenticated, but lack permission.
- **400 vs. 422:** `400` means malformed/invalid request syntax; `422` means valid request format, but content violates validation or business rules.
- **404 vs. 409:** `404` means the resource doesn't exist; `409` means it conflicts with the current state of an existing resource.
- **500 vs. 502 vs. 503:** `500` = internal server error; `502` = gateway received invalid upstream response; `503` = service temporarily unavailable.

**A useful rule when developing APIs:** Choose status codes based on the actual outcome of the request, and keep their meanings consistent across your endpoints.

---
[[Network]]
[[HTTP]]
[[API]]
[[REST-API]]
[[Nginx]]
^q-ze3i
