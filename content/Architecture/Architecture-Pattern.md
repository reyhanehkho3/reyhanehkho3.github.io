---
title: Architecture Pattern
publish: true
date created: 2026-12-20
flashcards:
  q-vnnb: { nid: 1797774908982, hash: pmkq8xu8, sync: d3awibtx }
  q-y2p2: { nid: 1797774909030, hash: qxhkq4c3, sync: zqh3red5 }
---
## Architecture Pattern #card

An **Architecture Pattern** is a reusable solution to a common problem in software architecture.

It describes how to organize the components of a software system and how they should interact with each other.

In simple terms, an architecture pattern is a **proven way to structure a software system**.

> [!example] Examples of Architecture Patterns
> **1. Layered Architecture** — Divides an application into layers, where each layer has a specific responsibility:
> - Presentation Layer: Handles user interactions.
> - Business Layer: Contains business logic.
> - Data Access Layer: Handles database operations.
>
> **2. Microservices Architecture** — Divides an application into small, independent services. Each service handles a specific business capability (e.g., User, Product, Order, Payment Service).
>
> **3. Event-Driven Architecture** — Components communicate with each other through events (e.g., customer places order → `OrderCreated` event published → payment service processes payment → notification service sends email).
>
> **4. CQRS** — Separates operations that change data (Commands, e.g. `CreateOrder`) from operations that retrieve data (Queries, e.g. `GetOrder`).
^q-vnnb

## Architecture Style vs. Architecture Pattern #card

These terms are sometimes used interchangeably, depending on the book or author.

|Architecture Style|Architecture Pattern|
|---|---|
|Defines the general organization of a system.|Provides a reusable solution to an architectural problem.|
|Describes structural characteristics and constraints.|Describes how components interact to solve a problem.|
|Example: Layered Style|Example: CQRS Pattern|

**Important:** There is no universally accepted distinction between these terms. Some books classify Layered Architecture, Microservices, and Event-Driven Architecture as styles, while others call them patterns.

---
[[Architecture]]
[[Architecture-Style]]
[[Microservice-Architecture]]
[[Event-driven-architecture]]
[[CQRS]]
^q-y2p2
