---
title: Dependency Injection
publish: true
date created: 2026-11-29
tags:
  - backend
  - Sah
  - design-pattern
---
# **What is Dependency Injection (DI)?**

**Dependency Injection (DI)** is a design pattern in which an object receives the dependencies it needs from outside instead of creating those dependencies itself.

Let's understand it with an example.

## **1. What is a dependency?**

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

## **2. How does Dependency Injection solve this?**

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

## **3. Why is it useful?**

1. **Loose coupling:** Components don't need to know how their dependencies are created.
    
2. **Easier testing:** You can inject a mock database instead of connecting to a real database.
    
3. **Flexibility:** You can replace one implementation with another without changing the dependent component.
    
4. **Reusability:** The same component can work with different dependencies.
    

## **4. Types of Dependency Injection**

There are three common approaches:

|Type|Explanation|
|---|---|
|Constructor Injection|Dependencies are passed through the constructor.|
|Setter Injection|Dependencies are provided through a setter method.|
|Property Injection|Dependencies are assigned directly to properties.|

**Constructor Injection** is commonly preferred because it makes required dependencies explicit.

## **5. What is a Dependency Injection Container?**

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
[[Backend]]