---
title: Unit Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
flashcards:
  q-pfqn: { nid: 1797764574450, hash: 8np8rgci, sync: rywaey8u }
  q-a7j4: { nid: 1797764574497, hash: b3eg28ms, sync: r8yge32u }
---
## Unit Test #card

A **unit test** tests the smallest piece of code independently.

A unit test might be weak because it only checks a part and maybe there is something else that is causing the bug on that part and the unit test wouldn't know.

Usually:

- a function
    
- a class
    
- a method
    
- a component
    

The goal:

> "Does this small piece of logic work correctly?"

> [!example] Example
> You have:
>
> ```js
> function calculateTotal(price, tax) {
>     return price + tax;
> }
> ```
>
> Unit test:
>
> ```js
> expect(calculateTotal(100, 10))
>     .toBe(110);
> ```
>
> You are not testing:
>
> - database
>     
> - API
>     
> - frontend
>     
> - network
>     
>
> Only the function.

> [!example] Backend example
> Service:
>
> ```js
> function isAdmin(user) {
>     return user.role === "ADMIN";
> }
> ```
>
> Test:
>
> ```text
> Input:
> {
>  role: "ADMIN"
> }
>
> Expected:
> true
> ```
^q-pfqn

## Unit Test Advantages and Disadvantages #card

**Advantages:**

✅ Fast  
✅ Easy to debug  
✅ Finds logic bugs early

**Disadvantages:**

❌ Does not prove the whole system works

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
^q-a7j4