---
title: Network Firewall
publish: true
date created: 2026-12-21
---
# **Network Firewall**

A **Network Firewall** is a security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

Its main purpose is to **prevent unauthorized network access while allowing legitimate communication**.

In simple terms, a network firewall acts like a security guard between networks, deciding which traffic is allowed to pass and which traffic should be blocked.

## **1. How does a Network Firewall work?**

Imagine a company network containing several computers and servers.

A network firewall sits between the company's internal network and the internet.

```
       Internet
           |
           |
     Network Firewall
           |
     Internal Network
       /    |    \
      /     |     \
   PC 1   Server  PC 2
```

When network traffic arrives, the firewall checks it against its security rules.

For example:

- Allow traffic from trusted IP addresses.
    
- Block traffic from suspicious IP addresses.
    
- Allow connections to specific ports.
    
- Block unauthorized connections.
    

## **2. What does a Network Firewall check?**

Depending on its type, a firewall can inspect different network information:

|Component|Description|
|---|---|
|Source IP|Where the traffic comes from.|
|Destination IP|Where the traffic is going.|
|Port|Which network service is being accessed.|
|Protocol|Which communication protocol is being used (TCP, UDP, etc.).|
|Connection State|Whether the traffic belongs to an established connection.|

### **Example**

Imagine a company has a web server that should only accept HTTP and HTTPS traffic.

Its firewall rules might look like this:

|Port|Protocol|Action|
|---|---|---|
|80|TCP (HTTP)|Allow|
|443|TCP (HTTPS)|Allow|
|22|TCP (SSH)|Block external access|
|5432|TCP (PostgreSQL)|Block external access|

This helps prevent unauthorized access to services such as SSH and PostgreSQL.

## **3. Types of Network Firewalls**

### **Packet Filtering Firewall**

Checks individual network packets based on information such as:

- Source IP address.
    
- Destination IP address.
    
- Port number.
    
- Protocol.
    

It allows or blocks packets based on predefined rules.

### **Stateful Firewall**

Tracks active network connections.

For example, if an internal computer initiates a connection to a website, the firewall remembers that connection and allows the corresponding response traffic.

### **Next-Generation Firewall (NGFW)**

Provides more advanced security features, such as:

- Deep Packet Inspection (DPI).
    
- Intrusion Prevention System (IPS).
    
- Application awareness.
    
- Malware detection.
    

## **4. Network Firewall vs WAF**

Both are security mechanisms, but they protect different things.

|Feature|Network Firewall|WAF|
|---|---|---|
|Full name|Network Firewall|Web Application Firewall|
|Main purpose|Protects network traffic|Protects web applications|
|Protection level|Network layer and sometimes higher layers|Application layer (HTTP/HTTPS)|
|Checks|IPs, ports, protocols, connections|HTTP requests, URLs, headers, payloads|
|Example|Blocking external access to port 5432|Blocking SQL Injection attempts|

### **Example**

Imagine your application has a PostgreSQL database and a REST API.

- **Network Firewall:** Blocks external connections to PostgreSQL on port 5432.
    
- **WAF:** Inspects HTTP requests sent to your REST API and blocks suspicious requests.
    

## **5. Network Firewall vs Host-Based Firewall**

There are two common deployment approaches:

|Feature|Network Firewall|Host-Based Firewall|
|---|---|---|
|Location|Between networks or at network boundaries|Installed on an individual machine|
|Protection|Protects multiple devices or network segments|Protects one specific machine|
|Example|Firewall protecting a company's internal network|Ubuntu `ufw` firewall|

For example, Ubuntu provides `ufw` (Uncomplicated Firewall), which allows you to manage firewall rules on your machine.

Some useful commands:

```
# Check firewall status
sudo ufw status

# Allow SSH connections
sudo ufw allow 22/tcp

# Allow HTTPS connections
sudo ufw allow 443/tcp

# Enable firewall
sudo ufw enable
```

## **6. Important Things to Remember**

- A network firewall controls network traffic based on security rules.
    
- It can block unauthorized IP addresses, ports, and connections.
    
- Stateful firewalls track active connections.
    
- NGFWs provide more advanced inspection and protection.
    
- A network firewall and WAF complement each other; they are not replacements for one another.
    

**Simple way to remember:**

A Network Firewall controls who can communicate with your network and which connections are allowed. A WAF focuses specifically on protecting web applications from malicious HTTP traffic.