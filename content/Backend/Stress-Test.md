---
title: Stress Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
---
Pushes the system beyond normal limits.

Question:

> "When does it break?"

Example:

```text
Expected:
10,000 users

Test:
100,000 users
```

You learn:

- breaking point
    
- failure behavior
    
- recovery
    

A **pressure test** is usually another name people use for a **stress test** or **load test**, depending on the context.

In software, a pressure test means:

> **Putting the system under heavy pressure (high traffic, high data volume, or limited resources) to see how it behaves.**

The goal is not only "does it work?" but:

- When does it become slow?
    
- When does it fail?
    
- Does it recover?
    
- Does it lose data?
    
- Does it fail gracefully?
    

---

## Example

Imagine your API normally handles:

```text
1000 requests/minute
```

A pressure test might push it:

```text
5000 requests/minute
10000 requests/minute
50000 requests/minute
```

You observe:

```text
Requests increase
        ↓
Response time increases
        ↓
CPU reaches 100%
        ↓
Errors start appearing
        ↓
System crashes
```

You find the breaking point.

---

## Load test vs stress/pressure test

### Load test

Tests **expected usage**.

Question:

> "Can my system handle normal traffic?"

Example:

```text
Expected users:
10,000

Test:
10,000 users
```

---

### Stress / pressure test

Tests **beyond normal limits**.

Question:

> "How much can my system take before it breaks?"

Example:

```text
Expected users:
10,000

Test:
100,000 users
```

---

## Example for an API

Suppose you have:

```http
POST /api/login
```

Normal:

```text
100 login requests/sec
```

Pressure test:

```text
5000 login requests/sec
```

You measure:

```
Response time:
100ms → 2s → 10s

CPU:
40% → 95%

Errors:
0% → 30%
```

Now you know the limit.

---

## Things pressure tests reveal

### 1. Bottlenecks

Example:

```text
API server
   ↓
Database
   ↓
Database becomes slow
```

The problem is not the API server; it's the database.

---

### 2. Resource limits

Example:

```text
Memory:
4GB → 8GB → 16GB
```

Your app may have a memory leak.

---

### 3. Failure behavior

A good system should fail gracefully:

Bad:

```text
Traffic spike
     ↓
Everything crashes
```

Better:

```text
Traffic spike
     ↓
Some requests rejected
     ↓
System stays alive
```

---

## Related terms

|Term|Meaning|
|---|---|
|Load test|Test expected traffic|
|Stress test|Push beyond expected limits|
|Pressure test|Usually stress test; informal term|
|Spike test|Sudden traffic increase|
|Soak test|Long-duration testing|
|Performance test|General category|

---

For backend/API systems, a common testing progression is:

```text
Unit tests
     ↓
Integration tests
     ↓
API tests
     ↓
E2E tests
     ↓
Load tests
     ↓
Pressure/stress tests
```

So when someone says **"pressure test the system"**, they usually mean:

> "Push it hard and find its limits."

---
[[Backend]]
[[Test]]
[[My-Journey-In-Codeless]]
