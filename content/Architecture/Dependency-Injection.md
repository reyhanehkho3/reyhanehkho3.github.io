---
title: Dependency Injection
publish: true
date created: 2026-11-29
tags:
  - Sah
  - design-pattern
flashcards:
  q-h48c: { nid: 1797764595691, hash: qzj77xai, sync: wkmwnwqv }
  q-35ft: { nid: 1797764595758, hash: eyaqz4w2, sync: 8rvxbrgs }
  q-cuyx: { nid: 1797764595808, hash: ai68i75n, sync: 9ai5igk3 }
  q-xfsy: { nid: 1797764595862, hash: qhe893ki, sync: swbtb7ra }
  q-pxud: { nid: 1797764595930, hash: j24whcsm, sync: 8p8kp5ta }
  q-a7q5: { nid: 1797764595976, hash: 8svvjt8p, sync: gny8gn6c }
---
## Dependency Injection (DI) #card

**Dependency Injection (DI)** is a design pattern in which an object receives the dependencies it needs from outside instead of creating those dependencies itself.

Let's understand it with an example.
^q-h48c

## Dependency #card

Imagine you have a `UserService` that needs a database connection to retrieve user information.

The database connection is a **dependency** because `UserService` needs it to do its job.

```
class UserService {
    constructor() {
        this.database = new Database();
    }

    getUsers() {
        return this.database.findAll();
    }
}
```

Here, `UserService` creates its own `Database` object.

This creates a problem: `UserService` is tightly coupled to the `Database` implementation.

If you want to replace the database or use a mock database for testing, you have to change the `UserService` code.
^q-35ft

## How Dependency Injection Works #card

Instead of creating the database inside `UserService`, we pass it to the service from outside.

```
class UserService {
    constructor(database) {
        this.database = database;
    }

    getUsers() {
        return this.database.findAll();
    }
}
```

Now we can create the database separately and inject it into `UserService`:

```
const database = new Database();

const userService = new UserService(database);
```

Notice the difference:

- Before: `UserService` created its own database.
    
- After: `UserService` received an already-created database.
    

This is Dependency Injection.
^q-cuyx

## Why Use Dependency Injection? #card

1. **Loose coupling:** Components don't need to know how their dependencies are created.
    
2. **Easier testing:** You can inject a mock database instead of connecting to a real database.
    
3. **Flexibility:** You can replace one implementation with another without changing the dependent component.
    
4. **Reusability:** The same component can work with different dependencies.
^q-xfsy
    

## Types of Dependency Injection #card

There are three common approaches:

|Type|Explanation|
|---|---|
|Constructor Injection|Dependencies are passed through the constructor.|
|Setter Injection|Dependencies are provided through a setter method.|
|Property Injection|Dependencies are assigned directly to properties.|

**Constructor Injection** is commonly preferred because it makes required dependencies explicit.
^q-pxud

## Dependency Injection Container #card

In larger applications, manually creating and passing dependencies can become complicated.

A **Dependency Injection Container** is a system that:

1. Creates objects.
    
2. Identifies their dependencies.
    
3. Creates or finds those dependencies.
    
4. Injects them into the objects that need them.
    

For example, frameworks such as Spring Boot provide a built-in DI container.

**In simple terms:**

Dependency Injection means that a component shouldn't be responsible for creating everything it needs. Instead, those dependencies should be provided to it from outside.

This makes applications easier to test, maintain, and modify.

---
[[Architecture]]
[[Spring-Boot]]
^q-a7q5
