---
title: Redundancy
publish:
date created: 2026-11-16
flashcards:
  q-kfs9: { nid: 1797764580428, hash: pju3fhqq, sync: 5jpjgz6i }
  q-6p58: { nid: 1797764580476, hash: hkfb268p, sync: j3cnxyi4 }
  q-n7tj: { nid: 1797764580563, hash: c8pubfxx, sync: ur9jw2t6 }
  q-cni2: { nid: 1797764580633, hash: xfe9sf6d, sync: thx2kmbp }
  q-ruch: { nid: 1797764580696, hash: w4nsmvpx, sync: 97pmtksm }
---
## Redundancy #card

**Redundancy** means having extra or duplicate components in a system so that if one fails, another can take its place.

The main goal is to **improve reliability and prevent system failures**.
^q-kfs9

## Redundancy in Engineering #card

Adding backup components to prevent a system from failing.

> [!example] Example: Airplanes
> - An airplane has two engines.
> - If one engine fails, the other can keep the airplane flying.
> - The second engine provides redundancy.
^q-6p58

## Redundancy in Computer Science #card

Having duplicate hardware, data, or systems to keep a computer system running if something fails.

**Types of Redundancy:**

- **Hardware Redundancy:** Having extra hardware components, such as backup power supplies or servers.
    
- **Data Redundancy:** Storing multiple copies of data, such as RAID 1 disk mirroring.
    
- **Network Redundancy:** Having multiple network connections or routers.
    
- **Software Redundancy:** Running multiple instances of an application so another can take over if one crashes.
    

> [!example] Example: Database Redundancy
> Imagine having two PostgreSQL servers:
>
> - **Primary:** Handles database operations.
> - **Standby:** Receives replicated data and acts as a backup.
>
> If the primary server fails, the standby can take over.
^q-n7tj

## Redundancy Related Concepts #card

|Term|Meaning|
|---|---|
|Redundancy|Having extra or duplicate resources|
|Single Point of Failure (SPOF)|One component whose failure can bring down the entire system|
|Fault Tolerance|Ability to continue operating despite failures|
|High Availability (HA)|Designing systems to minimize downtime|
^q-cni2

## Is Redundancy Always Good? #card

No. Redundancy can introduce:

- Higher infrastructure costs.
    
- More maintenance.
    
- Greater system complexity.
    
- Data synchronization problems.
    

**In short:** Redundancy means having backups or duplicates so that one component's failure doesn't cause the entire system to stop working.


---
[[Backend]]
[[Availability]]
[[Fault-Tolerance]]
[[High-Availability]]
[[PostgreSQL]]
^q-ruch
