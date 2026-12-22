---
title: Partition Tolerance
publish: true
date created: 2026-08-29
flashcards:
  q-qkk4: { nid: 1797764583555, hash: zjh7f2e5, sync: ac9vib72 }
---
## Partition Tolerance (CAP) #card

**Definition:** Partition tolerance means a distributed system continues operating despite a network failure that separates nodes into groups that cannot communicate.  
**In CAP, when a network partition occurs, a distributed system must choose between stronger consistency and availability.**

> [!example] Examples
> 1. Database node A cannot communicate with node B.
> 2. Two data centers temporarily lose their connection.
> 3. A network failure separates two Kubernetes regions.

> **P isn't something you normally "choose to have"; network partitions are a reality in distributed systems. The practical choice is often what the system does during a partition.**


---
[[Backend]]
[[My-Journey-In-Codeless]]
[[Availability]]
[[Kubernetes]]
[[CAP-theorem]]
^q-qkk4
