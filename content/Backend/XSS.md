---
title: XSS
publish: true
date created: 2026-11-25
tags:
  - backend
  - Sah
flashcards:
  q-d3td: { nid: 1797764573271, hash: rkf8p5ct, sync: vq36mzww }
  q-xu9j: { nid: 1797764573334, hash: t7qxyyp9, sync: 7wdfdixr }
  q-x37k: { nid: 1797764573410, hash: k4qak52r, sync: xi5gypxp }
  q-qyis: { nid: 1797764573479, hash: thsvffas, sync: 8zz8emm7 }
---
## XSS #card

**XSS (Cross-Site Scripting)** is a web security vulnerability that allows an attacker to inject malicious JavaScript into a website.

When another user visits the affected page, the malicious JavaScript can execute in their browser as if it were part of the trusted website.

**How it works:**

Imagine a website that allows users to post comments.

1. An attacker submits a comment containing malicious JavaScript.
    
2. The website stores the comment without properly handling the input.
    
3. Another user visits the page.
    
4. The browser executes the injected JavaScript.
    
5. The script might steal accessible information, modify page content, or perform actions on behalf of the user.
    

> [!example] Simple example
> A normal comment:
>
> ```
> Hello! Nice website.
> ```
>
> A malicious comment:
>
> ```
> <script>
>   alert('Your account is compromised!');
> </script>
> ```
>
> If the website incorrectly handles and renders this input as executable HTML, the JavaScript runs in visitors' browsers.
^q-d3td

## Types of XSS #card

|Type|Description|
|---|---|
|Stored XSS|Malicious script is saved on the server and executed when users view it.|
|Reflected XSS|Malicious script is included in a request and reflected in the response.|
|DOM-based XSS|Client-side JavaScript processes untrusted data in an unsafe way, causing script execution.|
^q-xu9j

## How to Prevent XSS #card

- **Input validation:** Validate user input.
    
- **Output encoding:** Display user-provided content as text instead of executable HTML or JavaScript.
    
- **Content Security Policy (CSP):** Restrict which scripts the browser can execute.
    
- **HttpOnly Cookies:** Prevent JavaScript from directly accessing sensitive cookies.
^q-x37k
    

## XSS vs. CSRF #card

- **XSS:** An attacker injects malicious JavaScript into a trusted website.
    
- **CSRF:** An attacker tricks your browser into sending an unauthorized request using your existing session.
    

**In simple terms:** XSS exploits a website's handling of untrusted content to execute malicious code in visitors' browsers.


---
[[Backend]]
^q-qyis