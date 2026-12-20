---
title: Clean Architecture
publish: true
date created: 2026-11-29
tags:
  - Sah
flashcards:
  q-hqk5: { nid: 1797764598514, hash: 4x8rrhba, sync: hhrmsnxj }
  q-rm28: { nid: 1797764598576, hash: thsv8qr7, sync: eccqiqgc }
  q-3tsg: { nid: 1797764598665, hash: dpq6x5hs, sync: rbx3dfbm }
  q-fzft: { nid: 1797764598725, hash: skdufncr, sync: ahizqba2 }
  q-h4j2: { nid: 1797764598775, hash: 3qdmjx9p, sync: 56fgeeis }
  q-xe9q: { nid: 1797764598828, hash: bypyzif7, sync: ic6bvdmp }
---
## Clean Architecture #card

**Clean Architecture** is an architectural pattern that organizes an application into separate layers, keeping business logic independent of external technologies such as databases, frameworks, and APIs.

Its main principle is:

> Business logic should not depend on external technologies. External technologies should depend on business logic.

This makes applications easier to test, maintain, and modify.
^q-hqk5

## Why Do We Need Clean Architecture? #card

Imagine you are building an application that manages users.

Your application needs:

- An API to receive HTTP requests.
    
- Business logic to create and manage users.
    
- A database to store user information.
    

Without a clear architecture, all these responsibilities might become mixed together.

For example, your business logic might directly depend on PostgreSQL.

If you change PostgreSQL to MongoDB, you may need to modify your business logic.

Clean Architecture helps prevent this by separating responsibilities into layers.
^q-rm28

## Four Main Layers of Clean Architecture #card

Clean Architecture is commonly represented using four concentric layers.

**A. Entities (Enterprise Business Rules)**

The innermost layer.

Contains the core business rules and domain models.

For example:

- User
    
- Order
    
- Product
    
- Payment
    

These rules should be independent of databases, frameworks, and APIs.

**B. Use Cases (Application Business Rules)**

Defines what the application does.

For example:

- CreateUser
    
- DeleteUser
    
- PlaceOrder
    
- ProcessPayment
    

Use cases coordinate entities to perform specific application operations.

**C. Interface Adapters**

Connects the inner layers to external systems.

Examples:

- Controllers
    
- Presenters
    
- Repository implementations
    
- Data mappers
    

For example, a REST Controller receives an HTTP request and converts it into data that a use case understands.

**D. Frameworks & Drivers**

The outermost layer.

Contains external technologies and tools.

Examples:

- Express.js
    
- Spring Boot
    
- PostgreSQL
    
- MongoDB
    
- External APIs
    

These are implementation details and should not control the business logic.
^q-3tsg

## Dependency Rule #card

This is the most important principle of Clean Architecture.

**Dependencies must point inward.**

```
Frameworks & Drivers
        |
        v
Interface Adapters
        |
        v
     Use Cases
        |
        v
      Entities
```

This means:

- Entities don't know about Use Cases.
    
- Use Cases don't know about Controllers or PostgreSQL.
    
- Controllers can call Use Cases.
    
- Database implementations can implement interfaces defined by the inner layers.
    

The inner layers should never depend on the outer layers.
^q-fzft

## Practical example

Imagine you have a `CreateUser` use case.

First, define a repository interface:

```
// Inner layer: Repository interface

class UserRepository {
    save(user) {
        throw new Error("Not implemented");
    }
}
```

Then implement the use case:

```
// Application layer: Use case

class CreateUser {
    constructor(userRepository) {
        this.userRepository = userRepository;
    }

    execute(user) {
        return this.userRepository.save(user);
    }
}
```

Now implement the repository using PostgreSQL:

```
// Outer layer: PostgreSQL implementation

class PostgresUserRepository extends UserRepository {
    save(user) {
        // Save user in PostgreSQL
    }
}
```

Finally, connect them using Dependency Injection:

```
const repository = new PostgresUserRepository();

const createUser = new CreateUser(repository);
```

Notice that `CreateUser` doesn't know anything about PostgreSQL.

You could replace PostgreSQL with MongoDB without changing the use case.

## Advantages of Clean Architecture #card

- **Maintainability:** Changes in external technologies have less impact on business logic.
    
- **Testability:** You can test business rules without running a database or web server.
    
- **Flexibility:** You can replace frameworks, databases, and external services.
    
- **Separation of concerns:** Each layer has a specific responsibility.
    
- **Reusability:** Business logic can be reused across different interfaces, such as REST APIs and CLI applications.
^q-h4j2
    

## Clean Architecture vs. Hexagonal Architecture #card

Both architectures have a similar goal: keeping business logic independent of external technologies.

|Clean Architecture|Hexagonal Architecture|
|---|---|
|Organizes code into concentric layers.|Organizes code around a central application core.|
|Emphasizes the Dependency Rule.|Emphasizes Ports & Adapters.|
|Defines Entities, Use Cases, Interface Adapters, and Frameworks.|Defines Ports and Adapters.|
|Focuses on dependency direction and separation of concerns.|Focuses on communication between the core and external systems.|

They are not competing approaches. They share many principles and can be combined.

**In simple terms:**

Clean Architecture means organizing your application so that the most important part (business logic) doesn't depend on technical details (databases, frameworks, APIs).

You should be able to change the database or framework without having to rewrite your business rules.


---
[[Backend]]
[[API]]
[[Architecture]]
[[Dependency-Injection]]
[[HTTP]]
[[Hexagonal-Architecture]]
[[PostgreSQL]]
[[Spring-Boot]]
^q-xe9q
