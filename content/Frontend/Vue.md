---
title: Vue
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
flashcards:
  q-jzmv: { nid: 1797765407871, hash: pcyeejcw, sync: dvyzhd4s }
  q-h285: { nid: 1797765407920, hash: igqj2mke, sync: x9rfv9vf }
---
## Vue.js #card

**Vue.js** is a JavaScript framework for building the **frontend/UI** of a web application.

Think of your application as:

```text
                    Your Web Application
                           │
             ┌─────────────┴─────────────┐
             │                           │
         Frontend                     Backend
           Vue.js                     NestJS
             │                           │
       What the user sees          Business logic
       Buttons, pages, forms       Database, APIs
       Chat interface              Authentication
```

Vue primarily handles the **frontend**.

---
^q-jzmv

## Topics

- [[Vue-Project-Structure|Project Structure (`main.js`, `App.vue`, Vite)]]
- [[Vue-SFC|Single-File Components (`.vue`, `<template>`, `<script setup>`)]]
- [[Vue-Directives|Directives (`v-if`, `v-for`, `v-model`)]]
- [[Vue-Reactivity|Reactive State]]
- [[Vue-Components|Components & Communication (Props, Emits, `views/` vs `components/`)]]
- [[Vue-Router|Vue Router]]
- [[Vue-Pinia|Pinia in Vue]] *(see also [[Pinia]])*
- [[Vue-API-Calls|API Calls in Vue]]

---

## Key Vue concepts to learn in order #card

If you're learning the Vue codebase you're working on, I'd go in this order:

```text
1. Vue Components (.vue)
        ↓
2. template / script / style
        ↓
3. Reactivity (ref, reactive)
        ↓
4. Directives (v-if, v-for, v-model, :prop, @event)
        ↓
5. Props & Events
        ↓
6. Computed & Watch
        ↓
7. Vue Router
        ↓
8. Pinia
        ↓
9. API calls
        ↓
10. Project architecture
```

Once you understand **components + reactivity + props/events + Pinia + Router**, a Vue project becomes much easier to read.

---
[[Frontend]]
[[My-Journey-In-Codeless]]
^q-h285
