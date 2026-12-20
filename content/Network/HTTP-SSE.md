---
title: HTTP SSE
publish:
date created: 2026-09-11
flashcards:
  q-qgeu: { nid: 1797764592382, hash: 636fvbr7, sync: spzp3zgs }
  q-e3yi: { nid: 1797764592432, hash: xe3j83ur, sync: tnun9ic8 }
  q-5b5s: { nid: 1797764592482, hash: ke3cssfs, sync: rzqqwr6a }
---
## HTTP SSE (Server-Sent Events) #card

If you mean **HTTP SSE**, it stands for **HTTP Server-Sent Events (SSE)**.

It is a way for a **server to continuously send updates to a client over a normal HTTP connection**.

**Normal HTTP:**

```text
Client ── request ──> Server
Client <─ response ── Server
       connection ends
```

**SSE:**

```text
Client ── request ──> Server
Client <──── event 1 ── Server
Client <──── event 2 ── Server
Client <──── event 3 ── Server
Client <──── event 4 ── Server
       connection stays open
```

For example, a live notification system:

```text
Server
  │
  ├── "New message"
  ↓
Browser

  │
  ├── "Someone liked your post"
  ↓
Browser

  │
  ├── "New follower"
  ↓
Browser
```
^q-qgeu

## SSE vs. WebSocket #card

The important difference is **direction**:

```text
SSE:

Server ──────────> Client
       one-way


WebSocket:

Server <─────────> Client
       two-way
```

With SSE, the **client doesn't send messages back through the SSE connection**. It normally uses regular HTTP requests for that.
^q-e3yi

## Example SSE Endpoint

Server:

```js
app.get("/events", (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");

  res.write(`data: Hello\n\n`);
});
```

Client:

```js
const events = new EventSource("/events");

events.onmessage = (event) => {
  console.log(event.data);
};
```

## SSE vs. Streamable HTTP #card

They're related, but **not the same thing**.

```text
SSE
└── HTTP mechanism for server → client event streams

Streamable HTTP
└── HTTP transport approach that can support streaming
    and is used by MCP
```

So if you're learning MCP, you may encounter **SSE as an older MCP HTTP transport approach**, while **Streamable HTTP is the newer MCP transport approach**.

**Mental model:**

> **SSE = "Keep an HTTP connection open so the server can push events to me."**  
> **WebSocket = "Keep a connection open so both sides can communicate."**


---
[[Network]]
[[HTTP-HTTPS-SSL]]
[[My-Journey-In-Codeless]]
[[HTTP]]
[[MCP]]
[[WebSocket]]
^q-5b5s
