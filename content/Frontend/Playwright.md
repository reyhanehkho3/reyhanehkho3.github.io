---
title: Playwright
publish: true
date created: 2026-12-02
tags:
  - Sah
flashcards:
  q-na27: { nid: 1797764582712, hash: zfr6uqbx, sync: veu729rh }
  q-v7xi: { nid: 1797764582778, hash: n97fs3fe, sync: wz7wtwg9 }
  q-u6sc: { nid: 1797764582838, hash: ksegtpx2, sync: sufidn3n }
  q-2j29: { nid: 1797764582897, hash: yvw576ng, sync: 7nvqejrr }
---
## Playwright #card

**Playwright is an open-source browser automation and testing tool.** It allows developers to control a web browser using code instead of manually clicking, typing, and navigating.

It is commonly used to test web applications automatically.

**What can Playwright do?**

Playwright can:

- Open a website in a browser.
    
- Click buttons and links.
    
- Fill out forms and submit them.
    
- Check whether text or elements appear on a page.
    
- Test user login and authentication flows.
    
- Take screenshots of web pages.
    
- Test websites in different browsers, such as Chromium, Firefox, and WebKit.
    

**How does it work?**

Imagine you have a website with a login page.

Normally, you would:

1. Open the website.
    
2. Enter your username and password.
    
3. Click the login button.
    
4. Check whether you successfully logged in.
    

With Playwright, you can write a script that performs these steps automatically and checks the result.

> [!example] Example
> For example, if you are testing a login page:
>
> ```
> import { test, expect } from '@playwright/test';
>
> test('user can log in', async ({ page }) => {
>   await page.goto('http://localhost:3000/login');
>
>   await page.getByLabel('Email').fill('user@example.com');
>   await page.getByLabel('Password').fill('password123');
>
>   await page.getByRole('button', { name: 'Login' }).click();
>
>   await expect(page).toHaveURL('http://localhost:3000/dashboard');
> });
> ```
>
> This test:
>
> 1. Opens the login page.
>     
> 2. Fills in the email and password fields.
>     
> 3. Clicks the Login button.
>     
> 4. Checks whether the user is redirected to the dashboard.
>     
>
> If the expected result does not happen, the test fails.
^q-na27

## What is Playwright Used For? #card

Playwright is especially useful for **End-to-End (E2E) testing**.

E2E testing checks whether an entire application works correctly from the user's perspective.

For example, in an API Store application, you could use Playwright to test:

- A user can log in.
    
- A user can create an API key.
    
- A user can add funds to their wallet.
    
- A user can view their transaction history.
    

These tests can run automatically whenever you make changes to your application.
^q-v7xi

## Is Playwright a Frontend or Backend Tool? #card

Playwright is primarily a testing and browser automation tool.

It is not a frontend framework like React, and it is not a backend framework like Express.

However, it can test both frontend behavior and the backend functionality that a user interacts with through the browser.
^q-u6sc

## Playwright vs. Postman #card

|Playwright|Postman|
|---|---|
|Tests web applications through a browser|Tests APIs by sending HTTP requests|
|Can click buttons and fill forms|Can send GET, POST, PUT, and DELETE requests|
|Tests complete user workflows|Tests API endpoints and their responses|
|Commonly used for E2E testing|Commonly used for API testing|

**In simple terms:** Postman tests whether your API works correctly. Playwright tests whether your application works correctly from the user's perspective.

Playwright can also make API requests directly, so the two tools have some overlapping capabilities.

---
[[Frontend]]
[[API]]
[[HTTP]]
^q-2j29
