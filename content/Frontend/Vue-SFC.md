---
title: Vue Single-File Components (.vue)
publish:
date created: 2026-09-17
tags:
  - Nitros
flashcards:
  q-c2sg: { nid: 1797765407976, hash: z6b3vkqu, sync: yqbtsug6 }
  q-3vh2: { nid: 1797765408022, hash: kikzvh6m, sync: p6djhsg4 }
  q-83pf: { nid: 1797765408084, hash: grmdvehe, sync: k7k5iqpn }
---
## Vue Single-File Components (`.vue`) #card

A Vue component normally looks like this:

```vue
<template>
  <button @click="count++">
    Count: {{ count }}
  </button>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<style scoped>
button {
  padding: 10px;
}
</style>
```

A `.vue` file usually has three sections:

```text
┌─────────────────────────────┐
│ <template>                  │
│                             │
│       HTML / UI             │
│                             │
├─────────────────────────────┤
│ <script setup>              │
│                             │
│       JavaScript            │
│       Logic / State         │
│                             │
├─────────────────────────────┤
│ <style>                     │
│                             │
│       CSS                   │
│                             │
└─────────────────────────────┘
```

This is called a **Single File Component (SFC)**.

---
^q-c2sg

## `<template>` in Vue #card

The template describes **what the user sees**.

For example:

```vue
<template>
  <h1>Hello</h1>
  <button>Login</button>
</template>
```

It looks like HTML, but Vue adds special features.

For example:

**Display data (interpolation):**

```vue
<template>
  <h1>Hello {{ username }}</h1>
</template>
```

If:

```javascript
const username = 'Reyhaneh'
```

the result is:

```text
Hello Reyhaneh
```

`{{ }}` is called **interpolation**.

---
^q-3vh2

## `<script setup>` in Vue #card

This is where your **JavaScript/TypeScript logic** lives.

For example:

```vue
<script setup>
import { ref } from 'vue'

const username = ref('')
const isLoggedIn = ref(false)

function login() {
  isLoggedIn.value = true
}
</script>
```

The template can then use those variables:

```vue
<template>
  <input v-model="username">

  <button @click="login">
    Login
  </button>

  <p v-if="isLoggedIn">
    Welcome {{ username }}
  </p>
</template>
```

So conceptually:

```text
<script>
     │
     │ data + logic
     ↓
<template>
     │
     │ UI
     ↓
Browser
```

---
[[Vue]]
[[Frontend]]
[[TypeScript]]
^q-83pf
