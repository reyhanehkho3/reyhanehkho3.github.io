---
title: SOP
publish: true
date created: 2026-12-21
flashcards:
  q-qdeh: { nid: 1797927650870, hash: iy8kh9dr, sync: zqfp5wrb }
  q-vigw: { nid: 1797927650917, hash: cssx7z8u, sync: gbjpxwv8 }
  q-uqyb: { nid: 1797927650968, hash: ma8c59vs, sync: cyzz4q5z }
---
## Same-Origin Policy (SOP) #card

**Same-Origin Policy (SOP)** is a browser security mechanism that prevents a web page from accessing sensitive resources or data from another origin without permission.

Its main purpose is to protect users from malicious websites trying to access data belonging to other websites.

> [!example] Why we need SOP
> Imagine you are logged into your bank website (`https://mybank.com`) and then visit `https://malicious.com`.
>
> Without browser security restrictions, the malicious website might try to access sensitive information from your bank website, such as your account details. SOP prevents JavaScript running on `malicious.com` from freely reading data belonging to `mybank.com`.

**How it works:**

If Frontend A (`https://example.com`) tries to read data from Frontend B (`https://another-site.com`) using JavaScript:

```javascript
fetch("https://another-site.com/api/users");
```

The browser restricts JavaScript from accessing the cross-origin response by default. **CORS** allows a server to explicitly grant permission for specific origins to access its resources.

**Important points:**

- SOP is enforced by web browsers.
- It primarily restricts cross-origin reading of data.
- It does not block every cross-origin request (e.g., images and links can generally be loaded from other origins).
- SOP is not a replacement for backend authentication and authorization.
^q-qdeh

## Web Origin #card

An **origin** consists of three parts:

- Protocol (HTTP or HTTPS)
- Domain (hostname)
- Port

Two URLs have the same origin only if all three parts match.

> [!example] Same origin check (`https://example.com:443`)
> |URL|Same origin as `https://example.com`?|
> |---|---|
> |`https://example.com/about`|Yes|
> |`http://example.com`|No (different protocol)|
> |`https://api.example.com`|No (different domain)|
> |`https://example.com:8080`|No (different port)|
^q-vigw

## SOP vs. CORS #card

|SOP|CORS|
|---|---|
|Browser security policy|Mechanism for relaxing SOP restrictions|
|Restricts cross-origin access|Allows explicitly permitted cross-origin access|
|Applied by browsers|Configured by servers and enforced by browsers|
|Default security behavior|Controlled permission mechanism|

**Simple way to remember:**

- **SOP:** Websites cannot freely read data from other origins.
- **CORS:** Servers can explicitly allow certain origins to read their resources.

---
[[Security]]
[[Frontend]]
[[CORS]]
[[HTTP]]
^q-uqyb
