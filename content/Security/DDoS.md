---
title: DDoS
publish: true
date created: 2026-12-21
---
# **DDoS (Distributed Denial of Service)**

**DDoS** is a cyberattack in which an attacker uses many devices to send a huge amount of traffic or requests to a server or network, making it unable to serve legitimate users.

The main goal is to **make a service unavailable**.

## **1. How does a DDoS attack work?**

Imagine you have an online store.

Normally, your server handles requests from legitimate users:

```
User 1 ──┐
User 2 ──┼──> Server
User 3 ──┘
```

During a DDoS attack, an attacker uses many compromised devices to send requests simultaneously.

```
Device 1 ──┐
Device 2 ──┤
Device 3 ──┤
Device 4 ──┼──> Server
Device 5 ──┤
Device 6 ──┘
```

The server receives so many requests that it runs out of available resources, such as:

- CPU
    
- RAM
    
- Network bandwidth
    
- Connection capacity
    

As a result, legitimate users may experience:

- Very slow response times.
    
- Failed requests.
    
- Connection timeouts.
    
- Complete service unavailability.
    

## **2. Why is it called Distributed?**

The word **Distributed** means that the attack comes from multiple devices or sources instead of just one.

Attackers often use a **Botnet**.

A Botnet is a group of compromised devices controlled by an attacker.

These devices might include:

- Computers
    
- Servers
    
- IoT devices
    
- Other internet-connected devices
    

The owners of these devices might not even know their devices are being used in an attack.

## **3. Types of DDoS Attacks**

There are three common categories:

|Type|Description|
|---|---|
|Volumetric Attack|Overwhelms the target with massive amounts of network traffic.|
|Protocol Attack|Exploits weaknesses in network protocols or exhausts connection-handling resources.|
|Application Layer Attack|Overwhelms an application by sending large numbers of requests that consume application resources.|

### **Application Layer Attack Example**

Imagine an API:

```
GET /api/products
```

Normally, this endpoint handles requests from users.

During an application-layer DDoS attack, a large number of requests may overwhelm the backend, database, or other application resources.

## **4. How can we protect against DDoS?**

Some common protection mechanisms include:

- **Rate Limiting:** Limits how many requests a client can make within a specific period.
    
- **WAF (Web Application Firewall):** Filters suspicious HTTP traffic.
    
- **CDN (Content Delivery Network):** Distributes traffic across multiple locations and can help absorb malicious traffic.
    
- **DDoS Protection Services:** Detect and mitigate large-scale attacks.
    
- **Load Balancing:** Distributes incoming traffic across multiple servers.
    

Note: Rate limiting and WAF can help with some application-layer attacks, but they are not sufficient to stop every type of DDoS attack.

## **5. DoS vs DDoS**

|Feature|DoS|DDoS|
|---|---|---|
|Full name|Denial of Service|Distributed Denial of Service|
|Attack sources|Usually one source|Multiple sources|
|Traffic|Comes from one source|Comes from many sources|
|Difficulty of mitigation|Generally easier|Generally harder|

## **6. Important Things to Remember**

- DDoS stands for Distributed Denial of Service.
    
- Its purpose is to make a service unavailable.
    
- It uses multiple devices to overwhelm a target.
    
- A Botnet is often used to perform DDoS attacks.
    
- DDoS attacks target availability, which is one of the three principles of the **CIA Triad** (Confidentiality, Integrity, Availability).
    

**Simple way to remember:**

Imagine a shop that can normally serve 20 customers at once. Suddenly, thousands of people arrive and occupy all the available space. Real customers cannot enter or receive service.

That's the basic idea behind a DDoS attack.