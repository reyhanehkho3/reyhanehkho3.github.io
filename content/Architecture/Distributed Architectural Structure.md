---
title: Distributed Architectural Structure
publish: true
date created: 2026-12-20
flashcards:
  q-8hwv: { nid: 1797774901955, hash: 78nemu3g, sync: nzzuuwjp }
  q-ji9z: { nid: 1797774902015, hash: w7sxit4d, sync: iqdy9q8v }
  q-nffq: { nid: 1797774902089, hash: b63iwbat, sync: cmk3n8wy }
  q-sds2: { nid: 1797774902159, hash: xv5xf9t3, sync: ud8p4cwt }
---
## Distributed Architectural Structure #card

A **Distributed Architectural Structure** is an approach in which a software system is organized as multiple independent components or services that run in separate processes or on different machines and communicate through a network.

In simple terms, instead of running the entire application as one unit, we distribute its responsibilities across multiple components that communicate with each other.

**How it works:**

> [!example] Online shopping example
> Instead of building everything into one application, we distribute its functionality into separate services:
>
> - User Service: Manages users.
> - Product Service: Manages products.
> - Order Service: Manages orders.
> - Payment Service: Processes payments.
>
> Each service runs independently and communicates through APIs or messaging.
>
> ```text
>           Online Shopping Application
>                        |
>                 API Gateway
>                        |
>        +---------------+---------------+
>        |               |               |
>    User Service   Product Service   Order Service
>        |               |               |
>    User DB         Product DB        Order DB
>                                        |
>                                  Payment Service
>                                        |
>                                    Payment DB
> ```

**Characteristics:**

- **Independent components:** Components can run and operate independently.
- **Network communication:** Components communicate through network protocols, such as HTTP or messaging.
- **Independent deployment:** Components can potentially be deployed without redeploying the entire system.
- **Independent scaling:** Components can be scaled based on their individual resource requirements.
- **Failure isolation:** A failure in one component does not necessarily bring down the entire system.
^q-8hwv

## Distributed Architecture Advantages & Disadvantages #card

**Advantages:**

- **Scalability:** Individual components can be scaled independently.
- **Flexibility:** Different technologies and programming languages can be used for different components.
- **Maintainability:** Smaller, independent components can be easier to maintain.
- **Fault isolation:** Failures can be contained within individual components.

**Disadvantages:**

- **Network complexity:** Components depend on network communication, which introduces latency and possible connection failures.
- **Distributed debugging:** Finding the cause of a problem across multiple components can be difficult.
- **Data consistency:** Keeping data consistent across different services can be challenging.
- **Operational complexity:** Deployment, monitoring, logging, and infrastructure management become more complicated.
^q-ji9z

## Monolithic vs. Distributed Architecture #card

|Monolithic|Distributed|
|---|---|
|Application runs as one deployable unit.|Application consists of multiple distributed components.|
|Usually communicates through function calls.|Communicates through network protocols or messaging.|
|Generally simpler to deploy and manage.|More complex to deploy and manage.|
|Usually scales as one unit.|Components can scale independently.|
|Often shares one application database.|May use separate databases for different components.|
^q-nffq

## Examples of Distributed Architecture #card

- **Microservices Architecture:** Divides an application into independently deployable services.
- **Service-Oriented Architecture (SOA):** Organizes functionality into reusable services that communicate over a network.
- **Event-Driven Architecture:** Uses events to enable communication between distributed components.
^q-sds2

## Key Takeaway

A Distributed Architectural Structure organizes a software system into multiple components that communicate over a network rather than running everything as one application.

It provides flexibility and scalability but introduces additional complexity, especially around communication, failure handling, and data consistency.

---
[[Architecture]]
[[Monolithic]]
[[Microservice-Architecture]]
[[SOA]]
[[Event-driven-architecture]]
[[API-GW]]
[[HTTP]]
[[Scalability]]
[[Deployment]]
