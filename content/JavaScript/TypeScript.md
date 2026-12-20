---
title: TypeScript
publish: true
date created: 2026-09-17
tags:
  - javascript


  - Nitros
flashcards:
  q-qci2: { nid: 1797765405646, hash: c52m8ukg, sync: 6majs27h }
  q-xwtm: { nid: 1797765405696, hash: m3q8mja3, sync: a768qx2g }
  q-4vmi: { nid: 1797765405746, hash: ra8ucywd, sync: di4uyy3z }
  q-zwwv: { nid: 1797765405795, hash: 3fnb6und, sync: j6ptqb2u }
  q-p9e5: { nid: 1797765405845, hash: wskivjup, sync: iwg3tcmn }
---
## TypeScript #card

**TypeScript (TS)** is a programming language developed by Microsoft. It is essentially **JavaScript with additional features, especially static typing**.

The simplest way to think about it:

> **TypeScript = JavaScript + types + better developer tooling**
^q-qci2

## TypeScript vs. JavaScript #card

**JavaScript:**

In JavaScript, you can write:

```javascript
function add(a, b) {
  return a + b;
}

add(10, 20);
```

JavaScript doesn't require you to say what type `a` and `b` are.

You could accidentally do:

```javascript
add("hello", 20);
```

and JavaScript won't complain before running the code.

---

**TypeScript:**

With TypeScript, you can specify the types:

```typescript
function add(a: number, b: number): number {
  return a + b;
}
```

Now TypeScript knows:

```text
a → number
b → number
return value → number
```

So this produces a type error:

```typescript
add("hello", 20);
```

because `"hello"` is a string, not a number.
^q-xwtm

## Why Use TypeScript? #card

For small applications, types might seem unnecessary. But in a large project they become very useful.

Imagine:

```typescript
function createUser(
  name: string,
  age: number,
  email: string
) {
  // ...
}
```

Someone using this function immediately knows what data it expects.

It also helps your IDE give you better:

- autocomplete
    
- error detection
    
- refactoring
    
- documentation
    
- navigation through large codebases
    

---
^q-4vmi

## How TypeScript Runs #card

This is an important concept.

You normally write:

```text
TypeScript
    ↓
TypeScript compiler
    ↓
JavaScript
    ↓
Browser / Node.js
```

For example:

```typescript
const name: string = "Alice";
```

gets transformed into JavaScript roughly like:

```javascript
const name = "Alice";
```

The browser ultimately runs **JavaScript**, not TypeScript.

---
^q-zwwv

## TypeScript as a Superset of JavaScript #card

This means normal JavaScript is generally valid TypeScript:

```typescript
const name = "Alice";

console.log(name);
```

You can gradually add types:

```typescript
const name: string = "Alice";
const age: number = 25;
const isAdmin: boolean = false;
```

There are also more advanced types:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

const user: User = {
  id: 1,
  name: "Alice",
  email: "alice@example.com"
};
```
^q-p9e5

## TypeScript in NestJS

If you're working with **NestJS**, you'll see TypeScript everywhere:

```text
NestJS
   ↓
TypeScript
   ↓
Node.js
```

For example, a NestJS controller:

```typescript
@Controller('users')
export class UsersController {

  @Get()
  getUsers(): User[] {
    return this.usersService.getUsers();
  }
}
```

Here TypeScript tells us that `getUsers()` returns an array of `User` objects.

So the relationship is:

**Node.js** → runs JavaScript on the server  
**TypeScript** → language used to write the code  
**NestJS** → framework used to structure the Node.js backend

That combination is very common for modern backend development.

---
[[JavaScript]]
[[My-Journey-In-Codeless]]