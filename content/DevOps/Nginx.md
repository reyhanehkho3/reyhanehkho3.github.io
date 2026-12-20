---
title: Nginx
publish: true
date created: 2026-10-20
tags:
  - gateway
flashcards:
  q-n3sr: { nid: 1797764586056, hash: kbcd87iu, sync: r3ndumvc }
  q-s78h: { nid: 1797764586106, hash: 2sxbabtz, sync: k24phagr }
  q-xnzz: { nid: 1797764586153, hash: ewmusu7q, sync: tg3axabu }
  q-z5tc: { nid: 1797764586206, hash: sc6ft746, sync: 42ab5jcd }
  q-bacp: { nid: 1797764586254, hash: ja9epn6c, sync: d9gh6y9f }
---
## Nginx #card

Nginx (pronounced "Engine-X") is a web server that can also act as a reverse proxy, load balancer, and HTTPS termination point.

Think of it as a receptionist for your application: it receives incoming requests and decides where to send them.
^q-n3sr

## What Nginx Does #card

**Web server**
Serves static files such as HTML, CSS, JavaScript, and images to users' browsers.

**Reverse proxy**
Receives requests from users and forwards them to your backend application, such as an Express.js API.

**Load balancer**
Distributes requests across multiple backend instances to help handle more traffic.

**HTTPS termination**
Handles HTTPS connections and can forward requests to backend services over HTTP or HTTPS.
^q-s78h

## How Nginx Works with a Backend #card

Imagine you have a web application with a Vue frontend and an Express backend.

```mermaid
flowchart TD
    U["User's Browser"]
    N["Nginx<br/>Port 80 / 443"]
    F["Vue Frontend<br/>Static Files"]
    B["Express Backend<br/>Port 3000"]
    DB[("PostgreSQL")]

    U --> N
    N -->|Frontend request| F
    N -->|API request /api| B
    B --> DB
```

For example:

- `https://example.com/` → Nginx serves the frontend.
- `https://example.com/api/users` → Nginx forwards the request to Express on port `3000`.
- Express communicates with PostgreSQL when necessary.

The browser can use one public domain even though the frontend and backend are separate services.
^q-xnzz

## Nginx vs. Reverse Proxy #card

Nginx is software; a reverse proxy is a role.

| Term | Meaning |
|---|---|
| Nginx | A specific software product |
| Reverse proxy | A function that forwards requests to backend servers |
| API gateway | A component that routes API requests and may add authentication, rate limits, and other API-specific policies |

Nginx can act as a reverse proxy. It can also handle some API gateway responsibilities, depending on its configuration and modules.
^q-z5tc

## Nginx with Docker #card

For a typical Docker application, the architecture might look like this:

```mermaid
flowchart LR
    U["Browser"] --> N["Nginx Container"]
    N --> F["Frontend Container"]
    N --> B["Backend Container"]
    B --> DB[("PostgreSQL Container")]
```

Nginx receives public traffic and routes it to the appropriate container over a Docker network.

The backend and database usually don't need to be exposed directly to the public internet.

**Key takeaway:**

Nginx often sits in front of an application, serving frontend files and forwarding API requests to the backend. It is especially useful when deploying applications to a server.


---
[[DevOps]]
[[API-GW]]
[[API]]
[[Architecture]]
[[Docker]]
[[HTTP]]
[[Load-Balancer]]
[[PostgreSQL]]
[[Reverse-Proxy]]
[[Vue]]
^q-bacp
