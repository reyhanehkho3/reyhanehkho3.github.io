---
title: shadcn
publish: true
date created: 2026-09-10
tags:
  - frontend
  - basic
flashcards:
  q-xe3j: { nid: 1797765407246, hash: s5nx54vp, sync: 4ahr5avw }
  q-pas5: { nid: 1797765407297, hash: agp6qkqy, sync: 3tm2svuu }
  q-r8hn: { nid: 1797765407361, hash: 3rtbnzw5, sync: njedkhn3 }
  q-fcz2: { nid: 1797765407436, hash: vgbcmum2, sync: p9kg3knt }
  q-bkf5: { nid: 1797765407511, hash: xjx3sf55, sync: fsf8qyiw }
---
## shadcn/ui #card

**shadcn/ui** is a collection of **reusable UI components** for frontend applications.

It gives you things like:

- Buttons
    
- Inputs
    
- Dialogs/modals
    
- Dropdown menus
    
- Cards
    
- Tables
    
- Tabs
    
- Forms
    
- Toasts
    
- Tooltips
    

But there's an important distinction:

> **shadcn/ui is not really a traditional component library.**

Instead of installing a package containing components that you mostly treat as a black box, shadcn gives you **the component's source code**, which gets added to your project so you can modify it.
^q-xe3j

## Traditional component library vs. shadcn/ui #card

**Traditional component library:**

For example, conceptually:

```text
Your project
    ↓
install UI library
    ↓
<Button />
```

The implementation of `Button` lives inside the library.

You generally use its API:

```jsx
<Button>Save</Button>
```

---

**shadcn/ui:**

With shadcn:

```text
Your project
    ↓
add Button
    ↓
src/components/ui/button.tsx
```

Now the component's code is **in your project**.

You can open it and change it.

```text
src/
└── components/
    └── ui/
        ├── button.tsx
        ├── dialog.tsx
        ├── input.tsx
        └── dropdown-menu.tsx
```

So if you don't like how the button works, you can modify the component yourself.

---
^q-pas5

## What does shadcn use? #card

shadcn/ui is built around technologies such as:

```text
React
   +
Tailwind CSS
   +
Radix UI
   +
TypeScript
```

For example, you might write:

```tsx
<Button variant="destructive">
  Delete
</Button>
```

and get a nicely styled button without having to build all the accessibility and interaction behavior yourself.

---
^q-r8hn

## Why do people like shadcn/ui? #card

Imagine you're building your task manager.

Without a UI library, you might have to build:

```text
Button
Modal
Dropdown
Tooltip
Select
Tabs
Toast
Table
```

and handle all their styling, keyboard behavior, accessibility, states, etc.

With shadcn:

```text
shadcn
  ↓
ready-made components
  ↓
copy into your project
  ↓
customize them
```

So you get a **starting point**, rather than being locked into someone else's component implementation.

---
^q-fcz2

## shadcn/ui vs. Tailwind CSS #card

Don't confuse:

```text
shadcn/ui
```

with:

```text
Tailwind CSS
```

They are different.

**Tailwind** is a CSS utility framework:

```html
<button class="rounded-md px-4 py-2">
```

**shadcn/ui** provides higher-level components:

```jsx
<Button>Save</Button>
```

A simplified picture is:

```text
Your application
       ↓
  shadcn components
       ↓
   Radix behavior
       ↓
   Tailwind styling
       ↓
       CSS
```

**In one sentence:**

> **shadcn/ui is a set of well-designed, customizable UI component source code that you add directly to your project rather than treating as a black-box component library.**


---
[[Frontend]]
[[My-Journey-In-Codeless]]
^q-bkf5