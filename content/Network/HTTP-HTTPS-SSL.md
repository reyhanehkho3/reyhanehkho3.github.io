---
title: HTTP/HTTPS/SSL
publish: true
date created: 2026-09-11
tags:
  - protocol
flashcards:
  q-pb28: { nid: 1797764592608, hash: f7akjma8, sync: cv5ie8h6 }
  q-e4x3: { nid: 1797764592687, hash: akuw5wu2, sync: b74hiras }
  q-5vcj: { nid: 1797764592757, hash: kjssva33, sync: 3zs754pi }
  q-uz37: { nid: 1797764592833, hash: u8drat4z, sync: mn6fganj }
---
## HTTP #card

**HTTP = HyperText Transfer Protocol**

It's the protocol used for communication between a client and a server.

```text
Browser
   │
   │ HTTP request
   ▼
Server
   │
   │ HTTP response
   ▼
Browser
```

> [!example] Example
> ```text
> GET /users
> ```
>
> The browser asks the server for users, and the server responds.

---
^q-pb28

## HTTPS #card

**HTTPS = HTTP + encryption**

The `S` means **Secure**.

```text
HTTP
  ↓
HTTP + TLS encryption
  ↓
HTTPS
```

So instead of:

```text
GET /login
password=123456
```

being sent in plain text, the communication is encrypted.

You see it in URLs like:

```text
https://example.com
```

---
^q-e4x3

## SSL #card

**SSL = Secure Sockets Layer**

SSL was the older technology used to secure network communication.

Today, **TLS (Transport Layer Security)** is used instead. People still commonly say "SSL" even when they actually mean TLS.

So technically:

```text
HTTPS
  ↓
HTTP
  +
TLS
```
^q-5vcj

## HTTP vs. HTTPS vs. SSL vs. TLS #card

Think of sending a letter:

```text
HTTP
📄 ───────────────→ Server
   readable letter


HTTPS
🔒📄 ─────────────→ Server
    locked/encrypted letter
```

|Term|What it is|
|---|---|
|**HTTP**|Protocol for communicating over the web|
|**HTTPS**|HTTP secured with TLS|
|**SSL**|Older security technology; replaced by TLS|
|**TLS**|Modern encryption/security protocol used by HTTPS|

So when you see **HTTPS**, think:

> **"HTTP communication, but protected by TLS encryption."**


---
[[Network]]
[[My-Journey-In-Codeless]]
[[HTTP]]
[[TLS]]
^q-uz37
