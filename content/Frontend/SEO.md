---
title: SEO
publish: true
date created: 2026-11-25
tags:
  - Sah
flashcards:
  q-vgda: { nid: 1797765411413, hash: n7zucptz, sync: azkeapdd }
  q-rkgn: { nid: 1797765411484, hash: snmnpk2i, sync: etna6n53 }
  q-yav4: { nid: 1797765411569, hash: bbqgymct, sync: 934eeabc }
  q-nyjx: { nid: 1797765411628, hash: 34kzxaud, sync: 5ymbj3mc }
  q-ku2d: { nid: 1797765411686, hash: exnpndf4, sync: kw28iimg }
  q-6zf2: { nid: 1797765411762, hash: ea53j5aj, sync: nh48immg }
  q-t3na: { nid: 1797765411836, hash: 2qvsnzi4, sync: qqibr5py }
  q-9qaa: { nid: 1797765411910, hash: y2fpsia4, sync: armxwq3w }
---
## SEO (Search Engine Optimization) #card

**SEO (Search Engine Optimization)** is the process of improving a website so that it appears higher in search engine results, such as Google or Bing.

The goal is to increase the amount of **organic traffic** (visitors who find your website through unpaid search results).

**How does it work?**

Imagine you have an online store selling laptops.

1. Someone searches Google for "best laptops for programming".
    
2. Google looks for relevant websites.
    
3. It evaluates different factors, such as content quality, relevance, and website performance.
    
4. Google displays the most relevant results.
    
5. Users click on those results and visit the websites.
    

SEO helps your website become more visible in these search results.
^q-vgda

## Important SEO factors #card

|Factor|Description|
|---|---|
|Keywords|Using relevant search terms in your content|
|Content quality|Providing useful, accurate, and relevant information|
|Page speed|Making pages load efficiently|
|Mobile friendliness|Ensuring the website works well on mobile devices|
|Backlinks|Getting links to your website from other websites|
|Technical SEO|Improving website structure, indexing, and crawlability|
^q-rkgn

## SEO and SSR #card

Remember SSR (Server-Side Rendering)?

They are related because SSR can make page content easier for search engines to discover.

For example:

- **SSR:** Sends pre-rendered HTML that search engines can readily process.
    
- **CSR:** May require search engines to execute JavaScript to discover some content.
    

However, Google can process JavaScript too, so CSR doesn't automatically mean poor SEO.
^q-yav4

## SEO vs. SEM #card

|SEO|SEM|
|---|---|
|Search Engine Optimization|Search Engine Marketing|
|Focuses on organic search visibility|Covers paid search advertising and, in broader usage, organic search marketing|
|Doesn't require paying for each click|Paid advertising typically involves paying for clicks or impressions|

**In simple terms:** SEO is about making your website easier to find through search engines, so more people can discover it without you having to pay for every visit.
^q-nyjx


## How does SEO work? (Crawling, Indexing, Ranking) #card

**SEO (Search Engine Optimization)** helps search engines like Google discover, understand, and rank your website in search results.

It generally involves three stages:

1. **Crawling:** Search engine bots visit your website and discover its pages.
    
2. **Indexing:** Google analyzes the pages and stores information about them in its search index.
    
3. **Ranking:** When someone searches for something, Google selects and orders relevant pages based on many factors.
^q-ku2d
    

## Is SEO related to frontend or backend? #card

**Both!** Each has different responsibilities.

**1. Frontend responsibilities**

The frontend affects how search engines understand your website's content.

Examples:

- **HTML structure:** Using appropriate tags like `h1`, `h2`, and `p`.
    
- **Page titles:** Giving each page a meaningful title.
    
- **Meta descriptions:** Describing the page's content.
    
- **Responsive design:** Making the website mobile-friendly.
    
- **Image optimization:** Using descriptive `alt` attributes.
    
- **Performance:** Improving page loading speed.
    

Example:

```
<head>
  <title>Best Programming Laptops</title>
  <meta
    name="description"
    content="Explore the best laptops for programming."
  />
</head>

<body>
  <h1>Best Laptops for Programming</h1>
  <p>Find the right laptop for development.</p>
</body>
```

**2. Backend responsibilities**

The backend helps search engines access and process your website correctly.

Examples:

- **SSR:** Generating HTML on the server.
    
- **Sitemap:** Providing a list of important website URLs.
    
- **Robots.txt:** Providing crawling instructions to search engines.
    
- **HTTP status codes:** Returning appropriate responses such as `200`, `301`, and `404`.
    
- **URL management:** Handling redirects and canonical URLs.
    
- **Performance:** Optimizing server response times and database queries.
^q-6zf2
    

## Frontend vs. Backend SEO #card

|Frontend|Backend|
|---|---|
|HTML structure|SSR|
|Meta tags|Sitemap|
|Responsive design|Robots.txt|
|Image optimization|HTTP status codes|
|Page content|URL redirects|
|Browser performance|Server performance|
^q-t3na

## How SEO relates to Node.js and React #card

Imagine you're developing a website using:

- **Frontend:** React
    
- **Backend:** Node.js + Express
    
- **Database:** PostgreSQL
    

You can implement SEO by:

1. Using semantic HTML and appropriate metadata in React.
    
2. Generating HTML using SSR.
    
3. Creating a sitemap with Node.js.
    
4. Handling redirects and HTTP status codes with Express.
    
5. Optimizing database queries and server performance.
    

**In simple terms:** SEO isn't exclusively a frontend or backend responsibility. It's a combination of techniques that make your website easier for search engines to discover, understand, and display in search results.


---
[[Frontend]]
[[HTTP]]
[[PostgreSQL]]
[[Search-Index]]
^q-9qaa
