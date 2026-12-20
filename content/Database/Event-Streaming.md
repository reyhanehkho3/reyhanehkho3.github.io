---
title: Event Streaming
publish: true
date created: 2026-11-14
flashcards:
  q-qh3u: { nid: 1797765426459, hash: 6vnzhnsy, sync: pxxxm3h3 }
  q-ikry: { nid: 1797769787705, hash: jpjrifsm, sync: bn6hprne }
  q-b2na: { nid: 1797765426552, hash: m6rktcme, sync: i5iux6qz }
  q-rn9c: { nid: 1797765426601, hash: ujvm6usu, sync: 3eb3k5ew }
  q-68pg: { nid: 1797765426655, hash: 9gcbjkym, sync: zv8xemm5 }
  q-q9v2: { nid: 1797765426706, hash: kkm2x2i7, sync: 6k3zjj7e }
  q-frxx: { nid: 1797765426757, hash: 2772v3jf, sync: qagytnn6 }
---
## Event Streaming #card

**Event streaming** is a way of continuously collecting, processing, and distributing data as soon as something happens in a system.

Think of it as a **real-time data pipeline**.
^q-qh3u

## Event (Event Streaming) #card

An event is a record of something that happened.

Imagine an online shopping application:

|Event|Meaning|
|---|---|
|`UserRegistered`|A new user registered|
|`OrderCreated`|A customer placed an order|
|`PaymentCompleted`|A payment was successful|
|`OrderCancelled`|An order was cancelled|

An event might look like this:

```
{
  "event_type": "OrderCreated",
  "timestamp": "2026-11-14T09:30:00Z",
  "data": {
    "order_id": 501,
    "customer_id": 42,
    "amount": 150
  }
}
```

The important thing is that an event describes **something that has already happened**.
^q-ikry

## How Event Streaming Works #card

Event streaming has three main components:

1. **Producer:** Generates events.
    
2. **Broker:** Receives and distributes events.
    
3. **Consumer:** Reads events and processes them.
    

Example:

Imagine a customer places an order.

```
        Customer places an order
                   |
                   v
              PRODUCER
                   |
             OrderCreated
                   |
                   v
                BROKER
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Consumer Consumer Consumer
          A        B        C
          |        |        |
       Update   Send email  Update
       inventory           analytics
```

The application doesn't need to communicate directly with every other service. It publishes an event, and interested services consume it.
^q-b2na

## Event Streaming vs. Batch Processing #card

There are two common ways to process data.

|Batch Processing|Event Streaming|
|---|---|
|Processes data periodically|Processes data continuously|
|Collects data before processing|Processes events as they arrive|
|Higher latency|Usually lower latency|
|Example: Daily sales report|Example: Live sales dashboard|

For example:

- Batch: Every night, calculate the total sales of the day.
    
- Streaming: Whenever an order is created, immediately update the sales statistics.
^q-rn9c
    

## Popular Event Streaming Technologies #card

### Apache Kafka

A distributed event streaming platform.

- Stores events in topics.
    
- Allows multiple consumers to read events.
    
- Supports large amounts of data.
    
- Commonly used in microservices and data pipelines.
    

Website: [https://kafka.apache.org/](https://kafka.apache.org/?utm_source=chatgpt.com)

### Apache Flink

A framework for processing streaming data.

For example:

- Filtering events.
    
- Calculating averages.
    
- Aggregating data in real time.
    

Website: [https://flink.apache.org/](https://flink.apache.org/?utm_source=chatgpt.com)

### RabbitMQ

A message broker that allows applications to communicate asynchronously.

Website: [https://www.rabbitmq.com/](https://www.rabbitmq.com/?utm_source=chatgpt.com)

### Debezium

A tool for Change Data Capture (CDC).

It captures database changes and converts them into events.

Website: [https://debezium.io/](https://debezium.io/?utm_source=chatgpt.com)
^q-68pg

## Event Streaming and Databases (CDC) #card

Event streaming is particularly useful when working with databases.

Imagine you have a PostgreSQL database.

You execute:

```
UPDATE orders
SET status = 'completed'
WHERE id = 501;
```

Now, suppose another application needs to know about this change immediately.

One solution is **Change Data Capture (CDC)**.

CDC captures database changes and publishes them as events.

For example:

```
       PostgreSQL
            |
      Database change
            |
            v
        Debezium
            |
       Captures change
            |
            v
         Kafka
            |
      +-----+-----+
      |           |
      v           v
  Analytics   Microservice
```

This allows other applications to receive database changes without constantly querying PostgreSQL.
^q-q9v2

## Event Streaming Terminology #card

|Term|Meaning|
|---|---|
|Event|A record of something that happened|
|Producer|Application that generates events|
|Consumer|Application that reads events|
|Broker|System that distributes events|
|Topic|A named stream of events|
|Partition|A subdivision of a topic|
|Offset|Position of an event within a partition|
|Consumer Group|Consumers cooperating to process events|
|CDC|Capturing database changes|
|Event-driven architecture|Architecture where components communicate through events|
^q-frxx

## Summary

Event streaming allows different applications and services to communicate through events continuously.

Its main benefits are:

- Real-time data processing.
    
- Communication between independent services.
    
- Reduced need for direct service-to-service communication.
    
- Synchronization between databases and applications.
    
- Building real-time analytics systems.
    

**Recommended learning order:**

1. Message Queue vs. Event Streaming
    
2. Kafka Architecture (Topics, Partitions, Offsets)
    
3. Change Data Capture (CDC)
    
4. Event-driven Architecture
    

These concepts will give you a good foundation for understanding event streaming in backend and database systems.


---
[[Database]]
[[Architecture]]
[[PostgreSQL]]
