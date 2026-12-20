---
title: Client-side validation
publish: true
date created: 2026-12-19
tags:
  - frontend
flashcards:
  q-swkm: { nid: 1797765417506, hash: vkqurjbw, sync: utz8vmwf }
  q-583c: { nid: 1797765417552, hash: rh3v9ue5, sync: ffaiuuhz }
  q-s99j: { nid: 1797765417601, hash: z38f5bvj, sync: ca9jejcb }
  q-89uc: { nid: 1797765417656, hash: 755wfzx9, sync: qumcdret }
---
## Client-Side Validation #card

**Client-Side Validation** is the process of checking user input in the browser before sending it to the server.

It helps ensure that the data entered by a user meets certain requirements.

For example, when a user fills out a registration form, we might want to check that:

- The email address has a valid format.
    
- The password is not empty.
    
- The password meets minimum length requirements.
    
- Required fields are filled in.
    

> [!example] Example
> Imagine a registration form with an email field and a password field.
> 
> ```
> <form>
>   <input type="email" required />
> 
>   <input
>     type="password"
>     minlength="8"
>     required
>   />
> 
>   <button type="submit">Register</button>
> </form>
> ```
> 
> Here:
> 
> - `type="email"` checks that the email has a valid format.
>     
> - `minlength="8"` requires at least 8 characters.
>     
> - `required` means the field cannot be empty.
>     
> 
> The browser can perform these validations before submitting the form.
^q-swkm

## Client-Side Validation with JavaScript #card

We can also implement validation using JavaScript or TypeScript.

```
const email = "test@example.com";
const password = "123";

if (!email.includes("@")) {
  console.log("Invalid email");
}

if (password.length < 8) {
  console.log("Password must have at least 8 characters");
}
```

The application checks the input and displays an error if it doesn't meet the requirements.
^q-583c

## Client-Side vs. Server-Side Validation #card

There are two important types of validation:

|Client-Side Validation|Server-Side Validation|
|---|---|
|Happens in the browser.|Happens on the server.|
|Provides immediate feedback.|Checks data before processing or storing it.|
|Improves user experience.|Protects the application and its data.|
|Can be bypassed by users.|Cannot be replaced by client-side checks.|
^q-s99j

## Why do we need Both? #card

Imagine a user submits a registration form.

1. Client-side validation checks whether the email and password meet the requirements.
    
2. If the input is invalid, the browser displays an error.
    
3. If the input is valid, the form is submitted to the server.
    
4. Server-side validation checks the data again.
    
5. If everything is valid, the server processes the request.
    

**Important:** Client-side validation is not a security mechanism by itself. Users can bypass browser validation or modify requests before sending them. Always validate data on the server as well.

**Remember:** Client-side validation checks user input in the browser before submission, mainly to provide immediate feedback and improve the user experience.


---
[[Frontend]]
^q-89uc