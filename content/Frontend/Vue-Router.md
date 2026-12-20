---
title: Vue Router
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
flashcards:
  q-v893: { nid: 1797765408173, hash: ih2zcvt6, sync: 3rfe93sk }
---
## Vue Router #card

Now imagine your application has:

```text
/login
/chat
/settings
```

Vue Router handles navigation between these pages.

For example:

```javascript
const routes = [
  {
    path: '/login',
    component: LoginView
  },
  {
    path: '/chat',
    component: ChatView
  },
  {
    path: '/settings',
    component: SettingsView
  }
]
```

Then:

```text
URL
 │
 ├── /login
 │       ↓
 │   LoginView.vue
 │
 ├── /chat
 │       ↓
 │   ChatView.vue
 │
 └── /settings
         ↓
     SettingsView.vue
```

---
[[Vue]]
[[Routing&Navigation]]
[[Frontend]]
^q-v893
