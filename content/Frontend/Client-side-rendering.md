---
title: Client-side rendering
publish: true
date created: 2026-12-19
tags:
  - frontend
flashcards:
  q-5e8h: { nid: 1797765417728, hash: 6fp8ukfe, sync: j5bym4ej }
  q-h3r4: { nid: 1797765417775, hash: 8g58i4hp, sync: j42accbf }
  q-s8r5: { nid: 1797765417829, hash: 96q2uiuc, sync: 932t4rtu }
  q-4w4a: { nid: 1797765417881, hash: hvgnq58k, sync: 5d6tpkdf }
  q-y7u6: { nid: 1797765417957, hash: 4t7dmigw, sync: 9yxk9cfq }
---
## Client-Side Rendering (CSR) #card

**Client-Side Rendering (CSR)** is a rendering approach where the browser uses JavaScript to generate and display the webpage's content.

Instead of the server generating the complete HTML page and sending it to the browser, the server typically sends a basic HTML file and JavaScript files. The browser executes the JavaScript and builds the page.
^q-5e8h

## How does CSR work? #card

Imagine opening a website built with React.

The process usually looks like this:

1. Browser requests a webpage from the server.
    
2. Server sends an HTML file and JavaScript files.
    
3. Browser downloads and executes the JavaScript.
    
4. JavaScript generates the page content.
    
5. Browser displays the webpage.
    

```
        Browser
           |
           | Request webpage
           v
         Server
           |
           | HTML + JavaScript
           v
        Browser
           |
           | Execute JavaScript
           v
       Build the DOM
           |
           v
      Display webpage
```

> [!example] Example
> Imagine a React component:
> 
> ```
> function App() {
>   return (
>     <div>
>       <h1>Hello World!</h1>
>       <p>Welcome to my website.</p>
>     </div>
>   );
> }
> ```
> 
> In a typical CSR application:
> 
> - The browser downloads the JavaScript containing this component.
>     
> - React executes the component.
>     
> - React creates and updates the DOM.
>     
> - The browser displays the result.
^q-h3r4
    

## Client-Side Rendering vs. Server-Side Rendering #card

There are two common rendering approaches:

|Client-Side Rendering (CSR)|Server-Side Rendering (SSR)|
|---|---|
|JavaScript generates the page in the browser.|Server generates the HTML page.|
|Browser receives HTML and JavaScript.|Browser receives pre-rendered HTML.|
|Initial display may be slower.|Initial content can appear sooner.|
|Requires JavaScript to render the application content.|Initial HTML can be displayed before JavaScript executes.|
^q-s8r5

## CSR Advantages and Disadvantages #card

**Advantages:**

- Smooth navigation between pages without reloading the entire document.
    
- Less work for the server to generate HTML for each request.
    
- Good for highly interactive web applications.
    
- UI updates can happen without requesting a complete new page.
    

**Disadvantages:**

- Initial loading can take longer because JavaScript must be downloaded and executed.
    
- Search engine optimization (SEO) can require additional consideration.
    
- More work happens in the browser.
^q-4w4a
    

## Where is CSR commonly used? #card

CSR is commonly used in:

- Dashboards
    
- Admin panels
    
- Interactive web applications
    
- Single Page Applications (SPAs)
    

React applications are a common example of CSR, although React can also be used with SSR.

**Remember:** Client-Side Rendering means the browser uses JavaScript to generate and update the webpage's content instead of receiving a fully rendered page from the server.


---
[[Frontend]]
^q-y7u6