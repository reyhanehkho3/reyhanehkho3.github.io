---
title: Sync vs async communication
publish: true
date created: 2026-09-05
flashcards:
  q-ysrd: { nid: 1797764575770, hash: 4pq4yyu7, sync: sk9ssg6e }
  q-3b35: { nid: 1797764575834, hash: uurnkqg6, sync: ciqdxujg }
  q-r8t7: { nid: 1797764575909, hash: kx45bqup, sync: i7kcmasr }
  q-43wc: { nid: 1797764575979, hash: sq7v88rn, sync: t7nzb6ce }
---
## Sync vs. Async Communication #card

This describes **whether the sender has to wait for the receiver to respond before continuing**.
^q-ysrd

## Synchronous (Sync) Communication #card

The sender **waits for a response** before continuing.

**Mental model:** 📞 Phone call

```text
Client ── request ──> Server
Client <── response ── Server
        ↓
   continue working
```

> [!example] Example
> ```text
> Frontend → GET /users → Backend
> Frontend ← user data ← Backend
> ```
>
> The frontend waits for the response before it can use that data.

**Common examples:**

- REST API request/response
    
- Database query
    
- Function call
    

---
^q-3b35

## Asynchronous (Async) Communication #card

The sender **doesn't have to wait**. It can continue doing other work while the operation happens.

**Mental model:** 📧 Email

```text
Client ── message ──> Server
   ↓
continue working

          ...later...

Server ── result/event ──> Client
```

> [!example] Example
> ```text
> User uploads a video
>         ↓
> Backend puts job in RabbitMQ
>         ↓
> Backend immediately says "Upload accepted"
>         ↓
> Worker processes video in background
>         ↓
> Worker sends notification when finished
> ```
>
> The user doesn't have to keep waiting for the video processing to finish.

---
^q-r8t7

## Sync vs. Async Quick Comparison #card

| |Sync|Async|
|---|---|---|
|Sender waits?|✅ Yes|❌ No|
|Response|Usually immediate|May come later|
|Good for|Simple request/response|Long-running/background work|
|Example|REST API|RabbitMQ job|
|Mental model|Phone call|Email|

**Important distinction:**

**Async doesn't necessarily mean "no response."**  
It means the sender **doesn't block while waiting for the response**.

For example:

```text
Frontend → POST /video
Frontend ← 202 Accepted
```

The backend can process the video later and eventually notify the frontend through a WebSocket, SSE, email, polling, etc.

So in a typical application you might use **both**:

```text
REST → synchronous request/response
RabbitMQ → asynchronous background processing
WebSocket → asynchronous real-time notification
```
---
[[Backend]]
[[My-Journey-In-Codeless]]
[[API]]
[[REST-API]]
[[WebSocket]]
^q-43wc
