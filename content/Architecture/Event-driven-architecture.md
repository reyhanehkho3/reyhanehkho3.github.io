---
title: Event-driven Architecture
publish: true
date created: 2026-12-19
tags:
  - software-architecture-patterns
flashcards:
  q-5bed: { nid: 1797764594331, hash: xuuswu7n, sync: jqqim55w }
  q-rumv: { nid: 1797764594402, hash: uavph6ce, sync: iatpi5xj }
  q-ewbf: { nid: 1797764594478, hash: ct3ugccr, sync: 4ie3ew25 }
  q-a8b8: { nid: 1797764594562, hash: eibs3bpd, sync: rb6emf2h }
  q-2f4h: { nid: 1797764594626, hash: pvrc6gyk, sync: pu77e97v }
---
## Event-Driven Architecture (EDA) #card

**Event-Driven Architecture (EDA)** is a software architectural pattern in which different components communicate with each other through **Events**.

Instead of one component directly calling another component to tell it what to do, a component publishes an event when something happens. Other components can listen for that event and react to it.

**How it works:**

Event-Driven Architecture usually involves three main concepts:

1. **Event Producer:** A component that generates and publishes an event.
    
2. **Event Broker:** A system that receives events and delivers them to interested components.
    
3. **Event Consumer:** A component that listens for events and performs an action when it receives one.
    

> [!example] Example: Online Shopping Application
> Imagine a user places an order on an online shopping application.
>
> When the order is placed, the application publishes an event:
>
> `OrderPlaced`
>
> Other components can listen for this event:
>
> - **Payment Service:** Processes the payment.
>     
> - **Inventory Service:** Updates product stock.
>     
> - **Notification Service:** Sends an order confirmation email.
>     
>
> The flow looks like this:
>
> ```
>               User places an order
>                        |
>                        v
>                  Order Service
>                        |
>                        v
>               Publish OrderPlaced
>                        |
>                        v
>                   Event Broker
>                  /      |      \
>                 /       |       \
>                v        v        v
>           Payment   Inventory  Notification
>            Service   Service    Service
> ```
>
> The Order Service doesn't need to know how the other services work. It simply publishes the event.
^q-5bed

## Important Characteristics #card

- **Loose Coupling:** Components don't need direct dependencies on each other.
    
- **Asynchronous Communication:** Components can react to events without making the producer wait for their processing.
    
- **Scalability:** Consumers can be scaled independently.
    
- **Extensibility:** New consumers can be added without changing the event producer.
^q-rumv
    

## Advantages and Disadvantages #card

|Advantages|Disadvantages|
|---|---|
|Loose coupling|More complex debugging|
|Independent scaling|Event ordering can be challenging|
|Easy to add new consumers|Events can sometimes be duplicated|
|Asynchronous processing|Requires handling eventual consistency|
^q-ewbf

## Common Technologies #card

Some technologies used to implement Event-Driven Architecture:

- **Apache Kafka:** Event streaming platform.
    
- **RabbitMQ:** Message broker.
    
- **Redis Pub/Sub:** Messaging mechanism based on publishing and subscribing.
    
- **AWS EventBridge:** Managed event bus.
^q-a8b8
    

## Event-Driven vs. Traditional Architecture #card

**Traditional approach (Request-Response):**

Service A directly calls Service B and waits for a response.

```
Service A ---> Service B
          <--- Response
```

**Event-Driven approach:**

Service A publishes an event. Other services independently receive and process it.

```
Service A ---> Event Broker
                    |
              +-----+-----+
              |           |
              v           v
           Service B   Service C
```

**Remember:** Event-Driven Architecture is based on the idea that components communicate by publishing and reacting to events rather than depending on direct calls between each other.


---
[[Backend]]
[[Architecture]]
[[Event-Streaming]]
[[Eventual-Consistency]]
[[Redis]]
[[Scalability]]
^q-2f4h
