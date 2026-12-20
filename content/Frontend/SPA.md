---
title: SPA
publish: true
date created: 2026-12-19
tags:
  - frontend
flashcards:
  q-2and: { nid: 1797765411023, hash: x59h3vd5, sync: fqkfvrsm }
  q-f9np: { nid: 1797765411070, hash: b7mjdg72, sync: cv9iypvp }
  q-hzma: { nid: 1797765411120, hash: vzmbr5vr, sync: 3tafrvta }
  q-ewz4: { nid: 1797765411173, hash: bnd3pt75, sync: qmum7jj2 }
  q-kkk8: { nid: 1797765411236, hash: dteu67ue, sync: x2uuaauu }
---
## SPA (Single Page Application) #card

**SPA (Single Page Application)** is a web application that loads a single HTML page initially and dynamically updates its content as the user navigates through the application.

Instead of loading a completely new HTML page every time the user navigates to another section, the application updates the necessary parts of the existing page.
^q-2and

## How does an SPA work? #card

Imagine an application with three pages:

- Home
    
- Products
    
- Profile
    

In a traditional website, navigating between these pages usually causes the browser to request a new HTML page from the server.

In an SPA:

1. Browser loads the initial HTML page and JavaScript files.
    
2. JavaScript handles navigation between sections.
    
3. When the user navigates to another page, the application updates the necessary content.
    
4. The entire HTML document doesn't need to be reloaded.
    

For example:

```
          SPA Application
                 |
          Initial HTML Load
                 |
          +------+------+
          |             |
         Home         Products
          |             |
          +------+------+
                 |
               Profile

       No full page reload
       during navigation
```
^q-f9np

## SPA vs. Traditional Website (MPA) #card

**MPA (Multi-Page Application)** is a traditional approach where different pages are loaded from the server.

|SPA|MPA|
|---|---|
|Loads one HTML document initially.|Loads separate HTML documents for different pages.|
|Navigation usually doesn't reload the entire page.|Navigation usually causes a full page load.|
|Uses JavaScript for dynamic navigation.|Navigation is commonly handled through server requests.|
|Often provides smoother navigation.|Can involve more full-page reloads.|

> [!example] Example of an SPA
> Imagine using Gmail.
> 
> When you navigate between:
> 
> - Inbox
>     
> - Sent
>     
> - Drafts
>     
> - Settings
>     
> 
> The application can update the content without reloading the entire webpage.
> 
> Gmail is an example of a web application that uses SPA techniques.
^q-hzma

## SPA and Client-Side Rendering (CSR) #card

These concepts are related, but they are not the same.

- **SPA** describes how an application handles navigation and page transitions.
    
- **CSR** describes where the webpage's content is rendered: in the browser.
    

Many SPAs use CSR, but SPA and CSR are not interchangeable concepts.
^q-ewz4

## SPA Advantages and Disadvantages #card

**Advantages:**

- Smooth navigation.
    
- No need to reload the entire page for every navigation.
    
- Good for interactive applications.
    
- Can reuse components across different views.
    

**Disadvantages:**

- Initial loading can take longer.
    
- SEO can require additional work.
    
- JavaScript is important for rendering the application.
    
- Managing application state and navigation can become complex.
    

**Remember:** An SPA loads one HTML document initially and dynamically changes its content as users navigate, instead of loading a completely new HTML document for every page.

---
[[Frontend]]
^q-kkk8