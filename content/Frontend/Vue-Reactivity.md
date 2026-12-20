---
title: Vue Reactivity
publish:
date created: 2026-09-17
tags:
  - frontend
  - Nitros
---
## Vue Reactive State #card

One of the most important concepts in Vue is **reactivity**.

For example:

```javascript
import { ref } from 'vue'

const count = ref(0)
```

Then:

```vue
<button @click="count++">
  {{ count }}
</button>
```

Initially:

```text
Count: 0
```

Click:

```text
Count: 1
```

Click:

```text
Count: 2
```

You didn't manually tell Vue:

> Update the HTML.

Vue observes the reactive state and updates the UI automatically.

That's the basic idea of **reactivity**.

---
[[Vue]]
[[Frontend]]
