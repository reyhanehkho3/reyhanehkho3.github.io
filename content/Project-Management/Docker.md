---
title: Docker
publish: true
date created: 2026-07-31
flashcards:
  q-hmre: { nid: 1797765390866, hash: uw9g5mvw, sync: igax9yda }
  q-v6yv: { nid: 1797765390931, hash: dwmxpq78, sync: a2dziaip }
  q-bg9f: { nid: 1797765390999, hash: qee9yic2, sync: 7qji2sgx }
---
## Docker #card

Imagine you write code on your laptop, and it works perfectly. But when you send it to your coworker, it breaks. When you upload it to the server, it _really_ breaks. Why? Because your laptop has Python 3.9, your coworker has 3.11, and the server runs a different version of Linux with missing system libraries.

Docker fixes this.

**Docker** is an open-source platform that automates the deployment of applications inside lightweight, portable containers.

A **container** is a standalone, executable package that includes everything needed to run a piece of software: the code, the runtime, system tools, libraries, and settings.

**How It Works in 3 Simple Steps:**

1. **Dockerfile:** You write a text file (like a recipe) that lists all the instructions: _"Start with Ubuntu, install Python, copy my code, run `app.py`."_
    
2. **Image:** You run that recipe to build a **Docker Image**. This is a read-only snapshot/template of your app and its environment.
    
3. **Container:** You take that Image and "run" it. This creates a **Container**—the living, running instance of that image.
^q-hmre

## Why Is Docker Used? #card

**1. Consistency (Elimates "It works on my machine")**  
**2. Lightweight Speed (vs. Virtual Machines)**  
**3. Isolation**  
**4. Portability**  
**5. Efficient Resource Usage**  
**6. Microservices Architecture**  
^q-v6yv

## Common Docker Use Cases #card

- **Development:** Devs spin up identical environments in seconds without manually installing dependencies.
    
- **CI/CD Pipelines:** Automatically test code in a fresh container to ensure tests are reliable.
    
- **Scaling:** When a website gets busy, you instantly launch 10 more identical containers to handle the load.


---
[[Project-Management]]
[[Architecture]]
[[Deployment]]
^q-bg9f
