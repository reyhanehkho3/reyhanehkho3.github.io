---
title: Vue Router
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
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
