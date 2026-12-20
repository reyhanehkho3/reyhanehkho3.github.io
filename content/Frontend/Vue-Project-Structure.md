---
title: Vue Project Structure
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
---
## The basic Vue structure #card

A typical Vue project might look like this:

```text
frontend/
│
├── src/
│   ├── components/
│   │   ├── ChatMessage.vue
│   │   ├── ChatInput.vue
│   │   └── Sidebar.vue
│   │
│   ├── views/
│   │   ├── LoginView.vue
│   │   ├── ChatView.vue
│   │   └── SettingsView.vue
│   │
│   ├── stores/
│   │   └── auth.js
│   │
│   ├── router/
│   │   └── index.js
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── assets/
│   │   └── logo.png
│   │
│   ├── App.vue
│   └── main.js
│
├── package.json
├── vite.config.js
└── index.html
```

The important pieces are:

```text
.vue files       → UI components
views/           → Pages
components/      → Reusable UI pieces
stores/          → Application state
router/          → Navigation
services/        → API communication
main.js          → Application entry point
App.vue          → Root component
Vite             → Development/build tool
```

Let's go through them.

---

## `main.js` in Vue #card

This is essentially where the Vue application starts.

A typical `main.js` looks something like:

```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import router from './router'
import App from './App.vue'

const app = createApp(App)

app.use(createPinia())
app.use(router)

app.mount('#app')
```

Think of it as:

```text
main.js
   │
   ├── Create Vue application
   │
   ├── Install Pinia
   │
   ├── Install Router
   │
   ├── Load App.vue
   │
   └── Mount application to browser
```

---

## `App.vue` #card

`App.vue` is the root component.

For example:

```vue
<template>
  <RouterView />
</template>
```

`RouterView` is where the current page gets rendered.

So:

```text
main.js
   │
   ↓
App.vue
   │
   ↓
RouterView
   │
   ├── /login  → LoginView
   ├── /chat   → ChatView
   └── /settings → SettingsView
```

---

## Where Vite fits in Vue #card

You asked about Vite earlier.

**Vite isn't Vue.**

They're different things:

```text
Vue
 │
 └── Frontend framework
     └── Components, reactivity, UI


Vite
 │
 └── Development/build tool
     ├── Dev server
     ├── Hot reload
     └── Production build
```

So when you run:

```bash
npm run dev
```

Vite starts the development server and serves your Vue application.

When you run:

```bash
npm run build
```

Vite builds the Vue application for production.

---

## Putting Vue architecture together

For the kind of **ChatGPT-like application** you're working on, you could mentally visualize the frontend like this:

```text
                         Browser
                            │
                            ↓
                         Vue App
                            │
                       ┌────┴────┐
                       │ App.vue │
                       └────┬────┘
                            │
                       Vue Router
                            │
              ┌─────────────┼─────────────┐
              ↓             ↓             ↓
          LoginView      ChatView     SettingsView
                            │
                ┌───────────┼───────────┐
                ↓           ↓           ↓
             Sidebar    MessageList   ChatInput
                            │
                            ↓
                       ChatMessage


                         Pinia
                           │
             ┌─────────────┼─────────────┐
             ↓             ↓             ↓
          AuthStore     ChatStore     UserStore
                           │
                           ↓
                       API Service
                           │
                           │ HTTP
                           ↓
                         NestJS
                           │
                           ↓
                        Database
```

And **Vite sits underneath the development/build process**:

```text
                 Vite
              /         \
        Development     Build
            │             │
            ↓             ↓
         Vue App       Production
```

---
[[Vue]]
[[Vite]]
[[Frontend]]
