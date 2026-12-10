---
title: Hexagonal Architecture
publish: true
date created: 2026-11-29
tags:
  - Sah
  - backend
---
# **What is Hexagonal Architecture (Ports & Adapters)?**

**Hexagonal Architecture**, also known as **Ports & Adapters**, is a software architecture pattern that separates the core business logic of an application from external technologies and services.

The main idea is:

> Your business logic should not depend directly on databases, APIs, frameworks, or other external systems.

Instead, external systems communicate with the application through clearly defined interfaces.

## **1. Why do we need it?**

Imagine you are building an application that manages users.

Your application needs to:

- Receive HTTP requests.
    
- Execute business logic.
    
- Store and retrieve user information from a database.
    
- Possibly communicate with external services.
    

A simple architecture might look like this:

```
HTTP Request
     |
     v
Controller
     |
     v
Business Logic
     |
     v
Database
```

The problem is that business logic can become tightly coupled to specific technologies.

For example:

- Your business logic directly uses PostgreSQL.
    
- Changing PostgreSQL to MySQL requires modifying business logic.
    
- Testing business logic requires a real database.
    

Hexagonal Architecture helps prevent these problems.

## **2. How does it work?**

It divides the application into three main concepts:

### **A. Core (Business Logic)**

The center of the application.

It contains:

- Business rules.
    
- Application services.
    
- Domain models.
    
- Core operations.
    

The core should not depend on external technologies.

### **B. Ports**

Ports are interfaces that define how the application communicates with the outside world.

There are two common types:

- **Inbound Ports:** Define how external actors can interact with the application.
    
- **Outbound Ports:** Define what the application needs from external systems.
    

For example:

```
Inbound Port:
    CreateUser

Outbound Port:
    UserRepository
```

`CreateUser` defines an operation that the application provides.

`UserRepository` defines an operation that the application needs to store or retrieve users.

### **C. Adapters**

Adapters are implementations that connect external technologies to the ports.

Examples:

- REST Controller: Receives HTTP requests and calls inbound ports.
    
- PostgreSQL Repository: Implements an outbound port.
    
- External API Client: Communicates with an external service.
    

## **3. Architecture diagram**

```
          External World
                 |
       +---------+---------+
       |                   |
   REST API             CLI
       |                   |
       v                   v
   Inbound Adapter    Inbound Adapter
       |                   |
       +---------+---------+
                 |
           Inbound Port
                 |
       +-------------------+
       |                   |
       |   Application     |
       |      Core         |
       |                   |
       +-------------------+
                 |
           Outbound Port
                 |
       +---------+---------+
       |                   |
 PostgreSQL Adapter    API Adapter
       |                   |
       v                   v
   PostgreSQL        External API
```

The important point is that the core communicates through ports, not directly with external technologies.

## **4. Practical example**

Imagine a `UserService` that needs to save users.

Instead of directly depending on PostgreSQL, it depends on an interface:

```
// Outbound Port
class UserRepository {
    save(user) {
        throw new Error("Not implemented");
    }
}
```

The business logic uses this interface:

```
// Application Core
class UserService {
    constructor(userRepository) {
        this.userRepository = userRepository;
    }

    createUser(user) {
        return this.userRepository.save(user);
    }
}
```

Now we can implement the interface using PostgreSQL:

```
// PostgreSQL Adapter
class PostgresUserRepository extends UserRepository {
    save(user) {
        // Save user in PostgreSQL
    }
}
```

Finally, we inject the PostgreSQL implementation:

```
const repository = new PostgresUserRepository();
const userService = new UserService(repository);
```

If we decide to use MongoDB instead, we can create a `MongoUserRepository` without changing the business logic.

This is also where **Dependency Injection** becomes useful.

## **5. Advantages**

- **Loose coupling:** Business logic is independent of external technologies.
    
- **Testability:** You can test business logic without connecting to a real database or API.
    
- **Flexibility:** You can replace databases, frameworks, and external services more easily.
    
- **Maintainability:** Changes in external systems have less impact on the application core.
    

## **6. Relationship with Dependency Injection**

These concepts are related but different:

|Concept|Purpose|
|---|---|
|Hexagonal Architecture|Defines how application components should be separated.|
|Ports & Adapters|Defines how the core communicates with external systems.|
|Dependency Injection|Provides the dependencies a component needs from outside.|

Dependency Injection is often used to connect adapters to ports.

**In simple terms:**

Think of the application core as a machine.

- Ports are the connection points.
    
- Adapters are the cables that connect the machine to different devices.
    
- The core doesn't need to know which specific device is connected.
    

You can replace an adapter without having to redesign the core of your application.


---
[[Backend]]