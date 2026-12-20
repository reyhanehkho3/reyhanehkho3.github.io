---
title: Event
publish: true
date created: 2026-12-19
flashcards:
  q-4gtb: { nid: 1797765415439, hash: 4q4j8vez, sync: 77z6f932 }
  q-sq9f: { nid: 1797765415505, hash: g6jgnibp, sync: m5ckm4kw }
  q-cwch: { nid: 1797765415554, hash: d82qzgeu, sync: qzem3q2p }
  q-z8rz: { nid: 1797765415639, hash: nxmxesvh, sync: 8ewnxthh }
  q-5k3r: { nid: 1797765415706, hash: ibvjhgyb, sync: iqvfnpt9 }
---
## Event (Frontend) #card

An **Event** is an action or occurrence that happens in a program or browser and can be detected and handled by JavaScript or TypeScript.

In web development, events usually happen when a user interacts with a webpage or when the browser performs an action.
^q-4gtb

## Examples of Events #card

Some common browser events are:

|Event|When does it happen?|
|---|---|
|`click`|When a user clicks an element|
|`mouseover`|When the mouse moves over an element|
|`keydown`|When a keyboard key is pressed|
|`keyup`|When a keyboard key is released|
|`submit`|When a form is submitted|
|`change`|When an input value changes|
|`load`|When a page or resource finishes loading|
^q-sq9f

## How do we handle Events? #card

We can use an **Event Listener** to listen for a specific event and execute some code when it happens.

For example:

```
const button = document.querySelector("button");

button?.addEventListener("click", () => {
  console.log("Button clicked!");
});
```

What happens here?

1. `querySelector("button")` finds the button in the DOM.
    
2. `addEventListener()` listens for a `click` event.
    
3. When the user clicks the button, the callback function executes.
    
4. `"Button clicked!"` is printed in the console.
^q-cwch
    

## Event Object #card

When an event happens, the browser creates an **Event Object** containing information about that event.

We can access this object inside the event handler.

```
button?.addEventListener("click", (event) => {
  console.log(event);
});
```

For example, the event object can provide information about:

- Which element triggered the event.
    
- What type of event happened.
    
- Where the mouse was when a click occurred.
^q-z8rz
    

## Important Event Terminology #card

|Term|Meaning|
|---|---|
|Event|An action or occurrence|
|Event Listener|Listens for a specific event|
|Event Handler|The function that handles the event|
|Event Object|Contains information about the event|

**Remember:** An Event is something that happens, an Event Listener detects it, and an Event Handler executes code in response to it.

---
[[Frontend]]
[[TypeScript]]
^q-5k3r
