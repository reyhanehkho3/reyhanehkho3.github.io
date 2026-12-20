---
title: Fault Tolerance
publish: true
date created: 2026-12-15
tags:
  - software-architecture-patterns
flashcards:
  q-tnp3: { nid: 1797764594109, hash: ku68ia5c, sync: ynau7urr }
  q-y2i2: { nid: 1797764594174, hash: g8dv9xnx, sync: wsjpwi95 }
  q-mqrq: { nid: 1797764594231, hash: udswkvt3, sync: dvzjq6e7 }
---
## Fault Tolerance #card

**Fault Tolerance** is the ability of a system to continue working correctly, even when some of its components fail.

In simple words, a fault-tolerant system is designed so that **the failure of one part does not cause the entire system to stop working.**

> [!example] Example
> Imagine an online shopping website running on two servers:
>
> - Server A handles user requests.
>     
> - Server B acts as a backup.
>     
>
> If Server A fails, Server B takes over and continues handling requests.
>
> Users can still use the website even though one server has failed.
^q-tnp3

## How Fault Tolerance Works #card

Fault tolerance is usually achieved through techniques such as:

1. **Redundancy:** Having backup components (servers, databases, network connections).
    
2. **Failover:** Automatically switching to a backup component when the primary one fails.
    
3. **Replication:** Keeping copies of data across multiple servers.
    
4. **Error Detection and Recovery:** Detecting failures and recovering from them.
^q-y2i2
    

## Fault Tolerance vs. High Availability #card

These concepts are related but not exactly the same.

- **Fault Tolerance:** The system continues operating despite component failures, ideally without interruption.
    
- **High Availability:** The system is designed to minimize downtime and recover quickly when failures happen.
    

> [!example] Another Simple Example
> Think about an airplane with multiple engines.
>
> If one engine fails, the other engine(s) can keep the airplane operating.
>
> This is an example of fault tolerance: the failure of one component does not necessarily cause the entire system to fail.

**Key takeaway:** Fault tolerance means designing a system to handle failures without losing its ability to provide its essential functionality.


---
[[Backend]]
[[Availability]]
[[High-Availability]]
^q-mqrq
