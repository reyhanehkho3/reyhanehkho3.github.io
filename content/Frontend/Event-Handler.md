---
title: Event Handler
publish: true
date created: 2026-12-19
tags:
  - frontend
flashcards:
  q-ir32: { nid: 1797765415784, hash: ehyet8uz, sync: b7vwqaxg }
  q-5phf: { nid: 1797765415865, hash: iim5d4mz, sync: wkibne4i }
  q-3uyv: { nid: 1797765415931, hash: aau2kcq4, sync: xuxjfitq }
---
## Event Handler #card

An **Event Handler** is a function that executes when a specific event happens in a webpage.

In frontend development, users interact with elements such as buttons, forms, and input fields. Event handlers define what the application should do in response to these interactions.

> [!example] Example
> Imagine a webpage with a button.
> 
> ```
> <button id="myButton">Click me</button>
> ```
> 
> We want to display a message when the user clicks the button.
> 
> ```
> const button = document.querySelector("button");
> 
> button?.addEventListener("click", () => {
>   console.log("Button clicked!");
> });
> ```
> 
> Here:
> 
> - `click` is the **Event**.
>     
> - `addEventListener()` registers an **Event Listener**.
>     
> - `() => { console.log(...) }` is the **Event Handler**.
>     
> 
> When the user clicks the button, the handler function executes.
^q-ir32

## Event vs. Event Listener vs. Event Handler #card

These three concepts are related but different:

|Term|Meaning|
|---|---|
|Event|Something that happens, such as a click.|
|Event Listener|Listens for a specific event.|
|Event Handler|The function that executes in response to the event.|

> [!example] Other Examples
> ```
> // Handle a button click
> button?.addEventListener("click", handleClick);
> 
> // Handle keyboard input
> document.addEventListener("keydown", handleKeyDown);
> 
> // Handle form submission
> form?.addEventListener("submit", handleSubmit);
> ```
> 
> In these examples, `handleClick`, `handleKeyDown`, and `handleSubmit` are event handlers.
^q-5phf

## Event Handler in React #card

In React, event handlers are commonly passed as props:

```
function App() {
  const handleClick = () => {
    console.log("Button clicked!");
  };

  return <button onClick={handleClick}>Click me</button>;
}
```

Here, `handleClick` is the event handler, and `onClick` tells React which event it should handle.

**Remember:** An Event Handler is simply a function that defines what should happen when an event occurs.


---
[[Frontend]]
^q-3uyv