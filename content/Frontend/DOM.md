---
title: DOM
publish: true
date created: 2026-12-19
flashcards:
  q-i8bv: { nid: 1797765416636, hash: sbyv3v9r, sync: 5wx7cwj8 }
  q-2df5: { nid: 1797765416701, hash: v3wv2gbi, sync: 94e22nxc }
  q-xd6j: { nid: 1797765416763, hash: sf2ej3uj, sync: rj7a6h87 }
  q-szf8: { nid: 1797765416827, hash: uzdjy4t7, sync: 56jhf9qw }
---
## DOM (Document Object Model) #card

**DOM (Document Object Model)** is a programming interface that represents an HTML document as a tree of objects.

When a browser loads an HTML page, it creates a DOM representation of that page.

JavaScript and TypeScript can use the DOM to access and modify HTML elements.
^q-i8bv

## How does the DOM work? #card

Imagine we have this HTML:

```
<html>
  <body>
    <h1>Hello</h1>
    <p>Welcome to my website</p>
  </body>
</html>
```

The browser represents it as a tree:

```
        document
            |
           html
            |
           body
          /    \
        h1      p
        |       |
      Hello   Welcome...
```

Each element is represented as a **Node** in the DOM tree.
^q-2df5

## What can we do with the DOM? #card

Using JavaScript or TypeScript, we can:

- Access HTML elements.
    
- Change text and HTML content.
    
- Change CSS styles.
    
- Add or remove elements.
    
- Handle user interactions, such as clicks.
    

For example:

```
const heading = document.querySelector("h1");

if (heading) {
  heading.textContent = "Hello TypeScript!";
}
```

This code finds the `h1` element and changes its text.
^q-xd6j

## DOM and JavaScript/TypeScript #card

The DOM is provided by the browser, not by JavaScript or TypeScript themselves.

JavaScript and TypeScript use DOM APIs to interact with the webpage.

For example:

|Term|Meaning|
|---|---|
|HTML|Defines the structure of a webpage|
|DOM|Represents the webpage as a tree of objects|
|JavaScript|Can interact with and modify the DOM|
|TypeScript|Provides type-safe ways to interact with the DOM|

**Remember:** HTML defines the webpage, the browser creates the DOM from it, and JavaScript or TypeScript can manipulate that DOM to change what the user sees.


---
[[Backend]]
[[Frontend]]
[[TypeScript]]
^q-szf8
