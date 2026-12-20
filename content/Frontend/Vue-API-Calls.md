---
title: API Calls in Vue
publish:
date created: 2026-09-17
tags:
  - Nitros
flashcards:
  q-wex7: { nid: 1797765409072, hash: 89429jva, sync: xpd5mzzp }
---
## API calls in Vue #card

Your Vue frontend usually needs to communicate with your NestJS backend.

For example:

```text
Vue
 │
 │ HTTP request
 ↓
NestJS
 │
 │
 ↓
Database
```

You might have something like:

```javascript
const response = await fetch('/api/users')
```

or use Axios:

```javascript
const response = await axios.get('/api/users')
```

Often projects organize this into:

```text
src/
└── services/
    ├── auth.service.js
    ├── chat.service.js
    └── user.service.js
```

For example:

```javascript
export async function getChats() {
  return axios.get('/api/chats')
}
```

Then your component doesn't need to know all the API details.

---
[[Vue]]
[[Data-Fetching-&-Async-States]]
[[Frontend]]
[[API]]
^q-wex7
