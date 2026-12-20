---
title: Gateway Vs. Reverse Proxy
publish:
date created: 2026-10-20
tags:
  - gateway
flashcards:
  q-ztmt: { nid: 1797764593313, hash: 4bcmtnqd, sync: svptj645 }
  q-esu3: { nid: 1797769789730, hash: rdbccrqw, sync: m2swggfn }
  q-w84x: { nid: 1797764593427, hash: atbazk7a, sync: nw9fjdr6 }
  q-krmh: { nid: 1797764593483, hash: 87jxqivg, sync: 83cuwfhy }
  q-mk3z: { nid: 1797764593530, hash: kpevwis8, sync: xejx883u }
  q-t9mr: { nid: 1797764593583, hash: ac2pvn6v, sync: yni9hu98 }
---
## Gateway vs. Reverse Proxy #card

A **gateway** describes a broader role of connecting systems and controlling traffic. A **reverse proxy** receives requests on behalf of backend servers and forwards them to the appropriate destination.

They overlap: an API gateway often uses reverse-proxy functionality.

> [!example] Simple Analogy
> Imagine a company building:
>
> - **Reverse proxy:** A receptionist directs visitors to the right department.
> - **API gateway:** A receptionist who also checks IDs, enforces access rules, and manages visitor permissions.
>
> This is an analogy, not a strict technical distinction. Reverse proxies can also perform security checks.
^q-ztmt

## Reverse Proxy (vs. API Gateway) #card

A reverse proxy sits in front of backend servers and forwards incoming requests.

```mermaid
flowchart TD
    A["Client / Browser"] --> B["Reverse Proxy<br/>Nginx or HAProxy"]
    B --> C["Web Server A"]
    B --> D["Web Server B"]
```

**Typical responsibilities:**
- Request routing
- Load balancing
- TLS termination (handling HTTPS encryption)
- Caching
^q-esu3

## API Gateway (vs. Reverse Proxy) #card

An API gateway manages API requests and applies API-specific policies.

```mermaid
flowchart TD
    A["Client / Application"] --> B["API Gateway<br/>Authentication and Rate Limiting"]
    B --> C["Users API"]
    B --> D["Orders API"]
    B --> E["Payments API"]
```

**Typical responsibilities:**
- API key management
- Authentication and authorization
- Rate limiting and quotas
- Request validation
- Analytics and monitoring
- API routing
^q-w84x

## Reverse Proxy vs. API Gateway Key Differences #card

| Feature | Reverse Proxy | API Gateway |
|---|---|---|
| Main purpose | Forward traffic to backend servers | Manage and control API access |
| Load balancing | Common | Possible |
| TLS termination | Common | Possible |
| Authentication | Possible | Common |
| Rate limiting | Possible | Common |
| API keys and usage tracking | Not its primary focus | Common |
| Request/response transformation | Possible | Common |
| Typical scope | Web traffic and server routing | APIs and API consumers |

These are typical use cases, not strict rules. A reverse proxy can offer gateway-like features, and an API gateway commonly includes reverse-proxy functionality.
^q-krmh

## Using Reverse Proxy and API Gateway Together #card

Yes. For example, Nginx can handle incoming traffic while Kong manages API-specific policies.

```mermaid
flowchart TD
    A["Browser / Mobile App"] --> B["Nginx<br/>Reverse Proxy"]
    B --> C["Kong<br/>API Gateway"]
    C --> D["Users API"]
    C --> E["Orders API"]
    C --> F["Payments API"]

    B -.-> G["HTTPS and Load Balancing"]
    C -.-> H["Authentication and Rate Limits"]
```

In this example:

- **Nginx:** Handles incoming traffic, HTTPS, and load balancing.
- **Kong:** Applies API-specific policies and routes requests.
- **Backend APIs:** Execute the application's business logic.

This is one possible architecture. Nginx and Kong have overlapping capabilities, so you don't always need both.
^q-mk3z

## When to Use Reverse Proxy vs. API Gateway #card

- **One backend application:** A reverse proxy such as Nginx is often enough.
- **Multiple APIs with centralized authentication, API keys, and quotas:** Consider an API gateway.
- **Multiple backend servers needing traffic distribution:** A reverse proxy or load balancer may be enough.
- **Multiple AI providers:** An AI gateway can centralize model selection, provider credentials, usage tracking, and fallback logic.

**Key Takeaway:**

A **reverse proxy** forwards requests on behalf of backend servers. A **gateway** provides an entry point between systems and may add broader control and policy features.

An **API gateway** is commonly implemented using reverse-proxy mechanisms, which is why the two concepts overlap.

---
[[Backend]]
[[API-GW]]
[[API]]
[[Architecture]]
[[Load-Balancer]]
[[Nginx]]
[[Rate-Limiting]]
[[Reverse-Proxy]]
[[TLS]]
^q-t9mr
