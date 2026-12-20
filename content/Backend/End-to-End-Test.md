---
title: End-to-End (E2E) Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
flashcards:
  q-pk4k: { nid: 1797764594860, hash: kzr3j2pd, sync: ez3a428s }
---
## End-to-End (E2E) Test #card

An E2E test tests the entire system like a real user.

It starts from the UI.

> [!example] Example
> User registration:
>
> ```text
> Browser
>    ↓
> Open website
>    ↓
> Fill registration form
>    ↓
> Click Register
>    ↓
> Frontend sends API request
>    ↓
> Backend creates user
>    ↓
> Database saves user
>    ↓
> User sees dashboard
> ```
>
> The test checks the whole journey.
>
> Example:
>
> ```text
> Open /register
>
> Type:
> email=test@test.com
> password=123456
>
> Click submit
>
> Expect:
> Dashboard appears
> ```

**Tools:**

- Playwright
    
- Cypress
    
- Selenium
    

**Advantages:**

✅ Tests real user behavior

**Disadvantages:**

❌ Slow  
❌ More fragile

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
^q-pk4k
