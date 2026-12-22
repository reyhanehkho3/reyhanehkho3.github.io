---
title: CORS
publish: true
date created: 2026-12-21
flashcards:
  q-sz28: { nid: 1797927667166, hash: tvdykct5, sync: 5ybqbuyw }
  q-acgb: { nid: 1797927667241, hash: 2enw6xsz, sync: yfzwkjm2 }
  q-spdt: { nid: 1797927667322, hash: jzscx7x9, sync: nwtn2dir }
---
## CORS (Cross-Origin Resource Sharing) #card

**CORS** is a browser security mechanism that controls whether a web application running on one **origin** is allowed to access resources from another origin. It is based on the browser's **Same-Origin Policy (SOP)**.

An origin consists of **protocol**, **domain (hostname)**, and **port** (e.g., `https://example.com:443`). Changing any one of those creates a different origin (`http://example.com`, `https://api.example.com`, `https://example.com:8080`).

> [!example] Why we need CORS
> Frontend runs at `http://localhost:3000` and backend API runs at `http://localhost:8080`:
>
> ```javascript
> fetch("http://localhost:8080/api/users");
> ```
>
> Because the ports differ, the browser applies SOP and blocks JavaScript from reading the response by default. The backend sends:
>
> ```http
> Access-Control-Allow-Origin: http://localhost:3000
> ```
>
> This tells the browser to allow JavaScript on `http://localhost:3000` to access the response.

**Important points:**

- CORS is enforced by browsers, not by the backend itself.
- The backend configures CORS by sending appropriate HTTP response headers.
- CORS is **not** an authentication or authorization mechanism.
- CORS does not prevent tools like Postman or `curl` from sending requests.
^q-sz28

## Important CORS Headers #card

|Header|Purpose|
|---|---|
|`Access-Control-Allow-Origin`|Specifies which origins are allowed.|
|`Access-Control-Allow-Methods`|Specifies allowed HTTP methods (GET, POST, PUT, etc.).|
|`Access-Control-Allow-Headers`|Specifies which request headers are allowed.|
|`Access-Control-Allow-Credentials`|Allows credentials such as cookies to be included in cross-origin requests.|
|`Access-Control-Expose-Headers`|Specifies which response headers JavaScript can access.|
^q-acgb

## Preflight Request #card

Sometimes, before sending the actual request, the browser sends an `OPTIONS` request to check whether the server allows the requested operation. This is called a **Preflight Request**.

> [!example] Preflight example
> When sending a cross-origin `PUT` request with a custom header, the browser may first send:
>
> ```http
> OPTIONS /api/users HTTP/1.1
> Origin: http://localhost:3000
> Access-Control-Request-Method: PUT
> Access-Control-Request-Headers: Authorization
> ```
>
> The server responds with permission:
>
> ```http
> HTTP/1.1 204 No Content
> Access-Control-Allow-Origin: http://localhost:3000
> Access-Control-Allow-Methods: PUT
> Access-Control-Allow-Headers: Authorization
> ```
>
> If the response permits the request, the browser sends the actual `PUT` request.

**Simple way to remember:** CORS allows a server to specify which external origins can access its resources through a web browser.

---
[[Frontend]]
[[Security]]
[[SOP]]
[[HTTP]]
[[API]]
^q-spdt
