---
title: Hook
publish: true
date created: 2026-09-11
tags:
  - frontend
  - basic
flashcards:
  q-ytz5: { nid: 1797765414405, hash: ibrxqq9y, sync: g4zjgzxq }
  q-bgkz: { nid: 1797765414453, hash: 9cw2ccjf, sync: 9j8ehifd }
  q-kv67: { nid: 1797765414505, hash: 7fkb4pfc, sync: 3s84nepp }
---
## Hook #card

In frontend, a **hook** is a function that lets a component **use or “hook into” a feature of the framework**.

You’ll hear this term especially with **React**, where hooks are a major concept.

> [!example] Simple example
> Normally, a component is just UI:
> 
> ```text
> Component
>    ↓
> renders UI
> ```
> 
> A hook lets it access things like:
> 
> ```text
> Component
>    │
>    ├── state
>    ├── lifecycle
>    ├── context
>    └── other framework features
> ```
> 
> For example, React's `useState`:
> 
> ```js
> const [count, setCount] = useState(0);
> ```
> 
> Here:
> 
> - `count` = current state
>     
> - `setCount` = changes the state
>     
> - `useState()` = **hook**
>     
> 
> Without the hook, the component wouldn't have React-managed state in this way.

> [!example] Another example: `useEffect`
> ```js
> useEffect(() => {
>   fetchUsers();
> }, []);
> ```
> 
> `useEffect` lets you run code as a **side effect** of the component lifecycle.
> 
> For example:
> 
> ```text
> Component appears
>        ↓
> useEffect runs
>        ↓
> fetch users
>        ↓
> update state
>        ↓
> UI updates
> ```
^q-ytz5

## Custom hooks #card

You can also create your own hooks to reuse logic.

Instead of repeating authentication logic:

```text
Component A ──┐
Component B ──┼── authentication logic
Component C ──┘
```

you can create:

```js
useAuth()
```

and then:

```js
const { user, logout } = useAuth();
```

Multiple components can reuse that logic.
^q-bgkz

## Hook vs component #card

This distinction is important:

**Component:**

> Reusable **UI**

```text
<Button />
<UserProfile />
<Navbar />
```

**Hook:**

> Reusable **logic**

```text
useAuth()
useFetch()
useForm()
useLocalStorage()
```

So a good mental model is:

> **Component = reusable UI**  
> **Hook = reusable component logic**

---
[[Frontend]]
[[My-Journey-In-Codeless]]
^q-kv67