---
title: OAuth
publish:
date created: 2026-11-28
tags:
  - Sah
flashcards:
  q-9r2h: { nid: 1797764585715, hash: 3n4bavh9, sync: ujb5wdeb }
  q-7nnz: { nid: 1797764585779, hash: hmbjk9sb, sync: 62nnx5rp }
  q-gfsj: { nid: 1797764585825, hash: hdy5ckrp, sync: 7izcxdsn }
  q-bnmf: { nid: 1797764585878, hash: whh7wuvq, sync: ypgewtb5 }
  q-rbsi: { nid: 1797764585928, hash: 3vi3h75z, sync: immmwqxu }
  q-c7xb: { nid: 1797764585976, hash: f6kq3i2a, sync: msbhbq7b }
---
## OAuth #card

**OAuth (Open Authorization)** is an authorization framework that allows an application to access another service's resources without needing the user's password.

In simple terms, it lets you give an application permission to access certain information or perform certain actions on your behalf.
^q-9r2h

## Why Do We Need OAuth? #card

Imagine you have a Google account and use a third-party application that wants to access your Google Calendar.

Without OAuth, the application might ask for your Google password.

This is dangerous because:

- The application would have access to your password.
    
- It might access more information than necessary.
    
- You would have to change your password to revoke its access.
    

OAuth solves this problem.

Instead, Google can give the application a limited permission to access your calendar.
^q-7nnz

## How OAuth Works #card

Imagine you want to use an application that needs access to your Google Calendar.

1. You click **Connect Google Calendar**.
    
2. The application redirects you to Google.
    
3. Google asks you to log in (if necessary).
    
4. Google asks whether you allow the application to access your calendar.
    
5. You approve the request.
    
6. Google gives the application an Access Token.
    
7. The application uses that token to access your calendar.
    

The important point is that **the application never needs your Google password**.
^q-gfsj

## Access Token #card

An Access Token is a credential that allows an application to access a protected resource.

For example:

```
Access Token: abc123xyz
```

The application sends this token when making an API request:

```
GET /calendar/events
Authorization: Bearer abc123xyz
```

The server checks the token and determines whether the application has permission to access the requested resource.
^q-bnmf

## Important OAuth Terminology #card

|Term|Meaning|
|---|---|
|Resource Owner|The user who owns the data.|
|Client|The application requesting access.|
|Authorization Server|The server that authenticates the user and issues tokens.|
|Resource Server|The server hosting the protected resources (e.g. Google Calendar API).|
|Access Token|Credential used to access protected resources.|
|Scope|Defines what permissions the application requests.|
|Consent|User's approval of the requested permissions.|
^q-rbsi

## OAuth vs. OIDC #card

This is probably the most important distinction.

| OAuth 2.0                           | OIDC                             |
| ----------------------------------- | -------------------------------- |
| Authorization                       | Authentication                   |
| What can this application access?   | Who is this user?                |
| Uses Access Tokens                  | Uses ID Tokens and Access Tokens |
| Does not define user authentication | Adds an authentication layer     |

For example:

- **OAuth:** Allow this application to read your Google Calendar.
    
- **OIDC:** Verify that you are the owner of this Google account.
    

**How they are related:**

Think of it this way:

- OAuth 2.0 provides a way to grant applications access to resources.
    
- OIDC builds on OAuth 2.0 to provide user authentication.
    

**In simple terms:**

OAuth answers: _What is this application allowed to do?_

OIDC answers: _Who is the user?_



---
[[Security]]
[[API]]
[[OIDC]]
^q-c7xb
