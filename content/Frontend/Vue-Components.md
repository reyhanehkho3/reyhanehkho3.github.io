---
title: Vue Components & Communication
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
flashcards:
  q-dt4b: { nid: 1797765408849, hash: awayx7t5, sync: 8dt8ag8f }
  q-t8bf: { nid: 1797765408911, hash: px864edy, sync: q5biuh96 }
  q-gzh2: { nid: 1797765408971, hash: zaeh2669, sync: ejxm6azu }
  q-idmp: { nid: 1797765409020, hash: krfc6k5h, sync: cy7p3nw2 }
---
## Vue Components #card

This is probably the most important architectural concept.

Instead of creating one giant page:

```text
ChatView.vue
 ├── sidebar
 ├── header
 ├── messages
 ├── input
 ├── buttons
 └── settings
```

you split it into components:

```text
ChatView.vue
│
├── Sidebar.vue
├── ChatHeader.vue
├── MessageList.vue
│   └── ChatMessage.vue
│
└── ChatInput.vue
```

Each component is responsible for a smaller piece of the UI.

For example:

```vue
<!-- ChatMessage.vue -->

<template>
  <div class="message">
    {{ message.text }}
  </div>
</template>

<script setup>
defineProps({
  message: Object
})
</script>
```

Then the parent can use it:

```vue
<ChatMessage :message="message" />
```

---
^q-dt4b

## Parent → Child communication in Vue #card

Vue components form a hierarchy:

```text
App.vue
   │
   └── ChatView.vue
          │
          ├── Sidebar.vue
          │
          └── ChatMessage.vue
```

Data normally flows **downward**.

For example:

```text
ChatView
   │
   │ message
   ↓
ChatMessage
```

The parent passes data using **props**.

```vue
<ChatMessage
  :message="message"
/>
```

The child receives it:

```javascript
const props = defineProps({
  message: Object
})
```

---
^q-t8bf

## Child → Parent communication in Vue #card

A child can communicate back to its parent using **events**.

For example:

```vue
<!-- Child -->

<script setup>
const emit = defineEmits(['send'])
</script>

<template>
  <button @click="emit('send')">
    Send
  </button>
</template>
```

Parent:

```vue
<ChatInput @send="sendMessage" />
```

So:

```text
Parent
   │
   │ props
   ↓
Child
   │
   │ events
   ↓
Parent
```

This is a fundamental Vue pattern.

---
^q-gzh2

## `views/` vs `components/` in Vue #card

You'll commonly see:

```text
src/
├── views/
│   ├── LoginView.vue
│   ├── ChatView.vue
│   └── SettingsView.vue
│
└── components/
    ├── ChatInput.vue
    ├── Sidebar.vue
    └── Message.vue
```

A useful mental model:

**View = page:**

```text
LoginView
ChatView
SettingsView
```

**Component = reusable piece:**

```text
Button
Sidebar
ChatMessage
ChatInput
Modal
```

For example:

```text
ChatView
│
├── Sidebar
├── ChatHeader
├── MessageList
│    ├── ChatMessage
│    ├── ChatMessage
│    └── ChatMessage
│
└── ChatInput
```

---
[[Vue]]
[[Frontend/Component|Component]]
[[Frontend]]
^q-idmp
