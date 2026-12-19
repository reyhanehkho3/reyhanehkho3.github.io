---
title: Vue Directives
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
---
# 5. Vue directives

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

### `v-if`

Conditional rendering:

```vue
<div v-if="isLoggedIn">
  Welcome!
</div>
```

### `v-for`

Looping:

```vue
<div v-for="user in users" :key="user.id">
  {{ user.name }}
</div>
```

### `v-model`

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
