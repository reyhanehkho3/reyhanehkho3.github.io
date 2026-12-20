---
title: State
publish: true
date created: 2026-12-19
tags:
  - frontend
flashcards:
  q-y3ns: { nid: 1797765410101, hash: gjd2apps, sync: yd4yxnd5 }
  q-uwhv: { nid: 1797765410186, hash: cjqihmfn, sync: cryp8sby }
  q-s7jy: { nid: 1797765410251, hash: cf2jh4e3, sync: 7t46mexd }
  q-26c6: { nid: 1797765410295, hash: 6hz2kjbm, sync: zjna6wx2 }
---
## State #card

**State** is data that an application keeps track of while it is running.

It represents the current condition of a component or application.

In frontend development, state is often used to store information that can change over time and affect what the user sees on the webpage.

> [!example] Simple Example
> Imagine a counter application with a button.
> 
> Initially, the counter displays `0`.
> 
> When the user clicks the button, the counter increases by 1.
> 
> The counter's value is the **State**.
> 
> ```
> Initial State: 0
> 
> User clicks button
> 
> New State: 1
> 
> User clicks button
> 
> New State: 2
> ```
> 
> The state changes whenever the user clicks the button.
^q-y3ns

## State in React #card

React provides a Hook called `useState` to manage state inside functional components.

Example:

```
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```

Let's understand the code:

- `useState(0)` creates a state with an initial value of `0`.
    
- `count` contains the current state value.
    
- `setCount` is the function used to update the state.
    
- `setCount(count + 1)` increases the counter by 1.
    

**Important:** When React state changes, React updates the component's UI (re-rendering it).
^q-uwhv

## Other Examples of State #card

Frontend applications use state to keep track of many things:

|State|Example|
|---|---|
|`isLoggedIn`|Whether a user is logged in|
|`isLoading`|Whether data is being loaded|
|`count`|Number of items in a counter|
|`username`|Current username entered by the user|
|`isMenuOpen`|Whether a menu is open or closed|
|`items`|Products currently in a shopping cart|
^q-s7jy

## Why do we need State? #card

State allows an application to respond dynamically to user interactions.

For example:

- When a user logs in, the login state changes.
    
- When a user adds a product to a cart, the cart state changes.
    
- When a user submits a form, the form state can change.
    
- When data is loading, the loading state can change.
    

**Remember:** State represents the current data or condition of an application. When that data changes, the UI can update to reflect the new state.


---
[[Frontend]]
^q-26c6