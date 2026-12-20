---
title: CQRS (Command Query Responsibility Segregation)
publish: true
date created: 2026-12-20
---
## CQRS (Command Query Responsibility Segregation) #card

**CQRS** is an architectural pattern that separates operations that **change data** from operations that **read data**.

Instead of using the same model to handle both reading and writing, CQRS uses two separate models:

1. **Command Model:** Handles operations that change the system's state.
2. **Query Model:** Handles operations that retrieve data without changing the system's state.

## Command (CQRS) #card

A **Command** represents an instruction to change something in the system.

**Examples:**

- Create a new user.
- Update a product's price.
- Delete an order.
- Transfer money between accounts.

**Commands:**

- Change the system's state.
- Usually result in a database write.
- Should express an intention to perform an action.

> [!example] Example
> ```json
> {
>   "type": "CreateUser",
>   "username": "reyhaneh"
> }
> ```

## Query (CQRS) #card

A **Query** is a request to retrieve information from the system.

**Examples:**

- Get a user's profile.
- List all products.
- Find an order by its ID.
- Get the current account balance.

**Queries:**

- Do not change the system's state.
- Retrieve and return data.
- Should not have side effects.

> [!example] Example
> ```json
> {
>   "type": "GetUser",
>   "userId": 123
> }
> ```

## How CQRS Works #card

![[CQRS.jpeg]]

The general workflow looks like this:

```text
              Application
                   |
          +--------+--------+
          |                 |
       Command            Query
          |                 |
    Command Model       Query Model
          |                 |
       Write DB           Read DB
```

- Commands go through the Command Model and update data.
- Queries go through the Query Model and retrieve data.

The read and write databases can be separate, but they don't have to be. CQRS can use separate models while sharing the same database.

> [!example] Real-world example (Online shopping)
> A customer places an order.
>
> **Command side:**
>
> ```text
> PlaceOrder
>     |
> Validate Order
>     |
> Save Order
>     |
> Write Database
> ```
>
> A customer views their order history.
>
> **Query side:**
>
> ```text
> GetOrderHistory
>     |
> Query Model
>     |
> Read Database
>     |
> Return Order History
> ```
>
> Placing an order and viewing order history have different responsibilities and can use different models.

## Why Use CQRS? #card

In a traditional architecture, the same model often handles both reading and writing. This can become problematic when reading and writing have very different requirements.

CQRS provides several benefits:

- **Independent optimization:** You can optimize reading and writing separately.
- **Scalability:** Read and write workloads can scale independently.
- **Simpler responsibilities:** Each model has a specific responsibility.
- **Different data representations:** The read model can be structured differently from the write model.

## CQRS vs. Traditional Architecture #card

|Traditional Architecture|CQRS|
|---|---|
|Reading and writing use the same model.|Reading and writing use separate models.|
|Often shares the same data access logic.|Can have independent data access logic.|
|Simpler to implement.|More complex to implement.|
|Suitable for many ordinary applications.|Useful when read and write requirements differ significantly.|

## Does CQRS Require Separate Databases? #card

This is a common misconception.

CQRS separates the **responsibilities and models** for reading and writing. It does not require separate physical databases.

You can have:

- One database with separate read and write models.
- Two separate databases, one for reading and one for writing.

When separate databases are used, the read database is often updated asynchronously after a successful write. This can introduce **eventual consistency**.

## When to Use CQRS #card

CQRS can be useful when:

- Your application has significantly more reads than writes.
- Reading and writing require different data structures.
- You need to scale read and write operations independently.
- Your business logic for writing data is complex.

However, CQRS introduces additional complexity. For a simple CRUD application, a traditional architecture is often sufficient.

**Key takeaway:** CQRS separates the responsibility of changing data (Commands) from retrieving data (Queries), allowing each side to be designed and optimized independently.

---
[[Architecture]]
[[Backend]]
[[Database]]
[[Eventual-Consistency]]
[[Scalability]]
[[Separation-Of-Concerns]]
[[CRUD-Methods]]
