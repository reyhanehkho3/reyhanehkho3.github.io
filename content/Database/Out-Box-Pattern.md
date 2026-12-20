---
title: Out-box Pattern
publish: true
date created: 2026-09-05
flashcards:
  q-sjhj: { hash: t492x4e4 }
---
## Outbox Pattern #card

**Definition:** The Outbox pattern solves the problem of needing to **update a database and publish a message reliably** without using a distributed transaction.  
The application writes both the business change and an **outbox message in the same database transaction**, then a separate process publishes the message.

**The problem:**

Imagine:

```
Create Order
    ↓
Update Database ✓
    ↓
Publish Event ❌
```

The database says:

```
Order = CREATED
```

but other services never receive:

```
OrderCreated
```

Now your system is inconsistent.

**Outbox solution:**

Instead:

```
Database Transaction
┌───────────────────────────┐
│ Create Order               │
│                            │
│ Insert OrderCreated event  │
│ into OUTBOX table          │
└───────────────────────────┘
             ↓
          COMMIT ✓
             ↓
      Outbox Publisher
             ↓
        Message Broker
             ↓
       Other Services
```

The important part is that **the order and the outbox message are committed together**.

So:

> **Outbox = “Save my database change and the message I need to publish in the same transaction, then publish the message afterward.”**

> [!example] Without Outbox vs. With Outbox (Kafka)
> **Without Outbox:**
>
> ```
> Update DB ✅
> Publish Kafka message ❌
> ```
>
> Now the database changed but nobody knows about it.
>
> **With Outbox:**
>
> ```
> DB transaction:
>     Update Order
>     Insert Outbox Event
>           ↓
>     Commit ✅
>           ↓
> Outbox Publisher
>           ↓
> Kafka
> ```
>
> **Common examples:**
> 1. Create order + `OrderCreated` event.
> 2. Register user + `UserRegistered` event.
> 3. Change payment status + `PaymentCompleted` event.

---
[[Database]]
[[Distributed-Consistency-Patterns]]
[[My-Journey-In-Codeless]]
^q-sjhj