---
title: Fixture
publish: true
date created: 2026-12-08
tags:
  - Sah
flashcards:
  q-cvn6: { nid: 1797764593694, hash: wqds5gdg, sync: qisp8zrc }
  q-bb83: { nid: 1797764593760, hash: 7cgdnbtd, sync: 6x58iu35 }
---
## Fixture #card

A **fixture** is a predefined piece of data or a setup that you can reuse in your code, especially when writing tests.

Instead of creating the same data or setting up the same environment repeatedly, you define it once and reuse it wherever you need it.

The exact meaning depends on the context, but fixtures are most commonly used in testing.
^q-cvn6

## Fixtures in Testing

Imagine you are developing an API that manages users.

You want to test whether your API can create a user correctly. You need some sample user data.

Without fixtures, you might write this data in every test:

```
const user = {
  id: 1,
  name: "Alice",
  email: "alice@example.com"
};
```

If multiple tests need the same data, this becomes repetitive.

Instead, you can define a fixture:

```
const userFixture = {
  id: 1,
  name: "Alice",
  email: "alice@example.com"
};
```

Then reuse it in different tests:

```
test("should return user name", () => {
  expect(userFixture.name).toBe("Alice");
});

test("should return user email", () => {
  expect(userFixture.email).toBe("alice@example.com");
});
```

Here, `userFixture` is a reusable test data fixture.

## Fixtures in Playwright

Since you may encounter fixtures while working with Playwright, here's a practical example.

A fixture can also provide a resource or perform setup before a test runs.

For example, suppose every test needs a logged-in user.

Instead of logging in manually in every test, you can define a fixture that provides an authenticated page.

```
import { test, expect } from "@playwright/test";

test("user can view dashboard", async ({ page }) => {
  await page.goto("/dashboard");

  await expect(page).toHaveTitle("Dashboard");
});
```

In this example, `page` is a built-in Playwright fixture.

Playwright automatically provides the `page` object to the test. You don't need to create it yourself.

Other built-in Playwright fixtures include:

|Fixture|What it provides|
|---|---|
|`page`|A browser page (tab)|
|`browser`|A browser instance|
|`context`|An isolated browser session|
|`request`|An API request context|

You can also create your own custom fixtures.

## Fixtures in pytest (Python)

Fixtures are also a major feature of `pytest`, a popular Python testing framework.

For example:

```
import pytest

@pytest.fixture
def user():
    return {
        "name": "Alice",
        "email": "alice@example.com"
    }

def test_user_email(user):
    assert user["email"] == "alice@example.com"
```

Here's what happens:

1. `@pytest.fixture` marks the `user` function as a fixture.
    
2. The test requests the fixture by using `user` as a parameter.
    
3. Pytest automatically runs the fixture function and provides its return value to the test.
    

You can also use fixtures to set up a database connection, create temporary files, or prepare test data.

## Fixture vs. Mock #card

These two concepts are related, but they serve different purposes.

|Concept|Purpose|
|---|---|
|Fixture|Provides reusable data or setup for a test|
|Mock|Replaces a real dependency with a controlled substitute|

For example, a fixture might provide a test user, while a mock might simulate an external payment API without making a real payment.

**In simple terms:** A fixture is something a test needs in order to run, prepared and provided in a reusable way.



---
[[Backend]]
[[API]]
[[Playwright]]
^q-bb83
