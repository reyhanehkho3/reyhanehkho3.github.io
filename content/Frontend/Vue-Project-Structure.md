---
title: Vue Project Structure
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
flashcards:
  q-knps: { nid: 1797765408274, hash: quvs59ng, sync: 6wrh4d96 }
  q-fbqu: { nid: 1797765408320, hash: 7bmcp2j9, sync: cniy6yqb }
  q-zgbu: { nid: 1797765408373, hash: 6q5zws6w, sync: 955wqzbv }
  q-skzc: { nid: 1797765408436, hash: ktimdb5t, sync: vna56qrw }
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
^q-knps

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
^q-fbqu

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
^q-zgbu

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
^q-skzc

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
