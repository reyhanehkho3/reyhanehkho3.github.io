---
title: Pinia in Vue
publish:
date created: 2026-09-17
tags:
  - Nitros
flashcards:
  q-dizy: { nid: 1797765408523, hash: sc6iwgei, sync: 2w2r5ekn }
---
## Pinia in Vue #card

This is where your previous question about **Pinia** becomes important.

Imagine you have:

```text
User
 ├── username
 ├── token
 └── loggedIn

Chat
 ├── currentChat
 ├── messages
 └── loading
```

Multiple components may need this information.

Instead of passing it through many components:

```text
App
 ↓
ChatView
 ↓
Sidebar
 ↓
ChatList
 ↓
ChatItem
```

you can put shared state in **Pinia stores**.

For example:

```javascript
// stores/auth.js

import { defineStore } from 'pinia'

export const useAuthStore = defineStore('auth', {
  state: () => ({
    username: null,
    token: null
  })
})
```

Then components can access the same state.

```text
             Pinia Store
             ┌───────────┐
             │ username  │
             │ token     │
             └─────┬─────┘
                   │
        ┌──────────┼──────────┐
        ↓          ↓          ↓
     Sidebar    ChatView    Header
```

That's why Pinia is called a **state management library**.

---
[[Vue]]
[[Pinia]]
[[Frontend]]
[[State-Management]]
^q-dizy
