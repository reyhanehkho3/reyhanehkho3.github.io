---
title: Monolithic
publish: true
date created: 2026-08-29
flashcards:
  q-yc9d: { nid: 1797927661593, hash: jxn9ayaz, sync: c4vr9vja }
  q-3tsj: { nid: 1797774908724, hash: b5fh95md, sync: vfeevbbv }
  q-pbmn: { nid: 1797774908775, hash: pj8z5qan, sync: xvdu8s7k }
  q-wy9m: { nid: 1797774908831, hash: 5xdgd9zp, sync: ag3tpu27 }
---
## Monolithic Architecture #card

**Monolithic Architecture** is an architectural style in which an application is built as a single, unified unit.

All the main components of the application are part of the same application and are typically deployed together.

In simple terms, instead of splitting an application into multiple independent services, we build and run it as one application.

**How it works:**

> [!example] Online shopping example
> An online shopping application might contain several modules: User Management, Product Management, Order Management, Payment Processing, and Inventory Management.
>
> In a Monolithic Architecture, all these modules belong to the same application:
>
> ```text
>        Online Shopping Application
>                    |
>        +-----------+-----------+
>        |           |           |
>      Users      Products     Orders
>        |           |           |
>        +-----------+-----------+
>                    |
>              Payment
>                    |
>                 Database
> ```
>
> Although the application contains multiple modules, they are packaged and deployed together.
^q-yc9d

## Monolithic Architecture Advantages & Disadvantages #card

**Advantages:**

- **Simple development:** Developers can work within one codebase.
- **Easy deployment:** The application is deployed as one unit.
- **Easy testing:** Testing the entire application can be straightforward.
- **Simple communication:** Modules can communicate through ordinary function or method calls without network communication between services.

**Disadvantages:**

- **Difficult to scale independently:** You usually need to scale the entire application, even if only one module needs more resources.
- **Tight coupling:** Poorly designed modules can become highly dependent on each other.
- **Difficult maintenance:** As the application grows, the codebase can become harder to understand and maintain.
- **Deployment risk:** A change in one module can require redeploying the entire application.
- **Technology limitations:** Using different technologies for individual modules can be difficult.
^q-3tsj

## Monolithic vs. Microservices Architecture #card

|Monolithic|Microservices|
|---|---|
|One unified application.|Multiple independent services.|
|Usually deployed as one unit.|Services can be deployed independently.|
|Modules often communicate through function calls.|Services often communicate through APIs or messaging.|
|Usually simpler to start with.|More infrastructure and operational complexity.|
|Scaling is generally application-wide.|Services can be scaled independently.|
^q-pbmn

## When to Use Monolithic Architecture #card

It is often a good choice when:

- Building small or medium-sized applications.
- Starting a new project with an uncertain scope.
- The application has relatively simple business requirements.
- The development team is small.
- You want to avoid the operational complexity of distributed systems.

**Important:** Monolithic Architecture does not necessarily mean poorly structured or tightly coupled code. A monolithic application can still have well-separated modules and clear responsibilities.
^q-wy9m

## Key Takeaway

Monolithic Architecture organizes an application as one deployable unit containing all its main components.

It is generally simpler to develop and deploy initially, but as the application grows, maintaining and scaling it can become more challenging.

---
[[Architecture]]
[[Distributed Architectural Structure]]
[[Microservice-Architecture]]
[[Modular-Architecture]]
[[Tight-Coupling]]
[[Scalability]]
[[Deployment]]
