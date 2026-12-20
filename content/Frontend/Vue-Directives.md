---
title: Vue Directives
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
flashcards:
  q-d2tu: { nid: 1797765408573, hash: edad7euv, sync: cytvmwhy }
  q-4cs3: { nid: 1797765408622, hash: jkgb98ms, sync: da2k77ep }
  q-9sge: { nid: 1797765408685, hash: 39gibmsv, sync: yfj79awp }
  q-3z7q: { nid: 1797765408760, hash: vn9k45ji, sync: putmaawh }
---
## Vue directives #card

Vue adds special attributes called **directives**.

For example:

```vue
<button @click="login">
  Login
</button>
```

`@click` means:

> When this button is clicked, execute `login`.

It's shorthand for:

```vue
<button v-on:click="login">
```

You'll see directives everywhere in Vue.
^q-d2tu

## `v-if` #card

Conditional rendering:

```vue
<div v-if="isLoggedIn">
  Welcome!
</div>
```
^q-4cs3

## `v-for` #card

Looping:

```vue
<div v-for="user in users" :key="user.id">
  {{ user.name }}
</div>
```
^q-9sge

## `v-model` #card

Two-way binding:

```vue
<input v-model="username">
```

Now:

```text
User types
    ↓
username changes
    ↓
Vue updates the application
```

---
[[Vue]]
[[Frontend]]
^q-3z7q
