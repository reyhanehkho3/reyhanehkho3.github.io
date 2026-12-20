---
title: VRAM
publish: true
date created: 2026-09-11
tags:
  - database
flashcards:
  q-a8sr: { nid: 1797765420044, hash: 2hwpmx2t, sync: bnsgjxtk }
  q-c9mf: { nid: 1797765420104, hash: wqdzd4q4, sync: 6n82rsiq }
  q-j2ww: { nid: 1797765420155, hash: dimzza68, sync: i4rsnw8f }
  q-cjyu: { nid: 1797765420211, hash: 476c7chc, sync: 94h29rby }
  q-hugd: { nid: 1797765420331, hash: n6vtsp5b, sync: ud2zq43j }
---
## VRAM #card

**VRAM** stands for **Video Random Access Memory**.

It's the memory used primarily by your **GPU (graphics card)**.
^q-a8sr

## RAM vs. VRAM #card

```text
CPU
 ↓
RAM
 ↓
General application data

GPU
 ↓
VRAM
 ↓
Graphics / GPU data
```

For example, if you have a GPU with **8 GB VRAM**, that 8 GB is dedicated high-speed memory available to the GPU.
^q-c9mf

## What uses VRAM? #card

Things like:

- Game textures
    
- 3D models
    
- Frame buffers
    
- Shaders
    
- High-resolution graphics
    
- AI/ML models
    
- Video processing
    

For a game:

```text
Game
 ↓
GPU
 ↓
VRAM
 ├── Textures
 ├── Models
 ├── Shaders
 └── Frame data
```
^q-j2ww

## Why does VRAM matter? #card

Suppose a game needs:

```text
10 GB VRAM
```

but your GPU only has:

```text
8 GB VRAM
```

The GPU may need to move some data between VRAM and system RAM, which can significantly hurt performance.

That's why you might see games saying:

```text
VRAM usage: 7.5 / 8 GB
```
^q-cjyu

## VRAM vs. RAM Analogy #card

A simple analogy:

> **RAM is the workspace for your CPU.**  
> **VRAM is the workspace for your GPU.**

And **VRAM is not the same thing as RAM**—an "8 GB GPU" doesn't mean your computer has 8 GB of total memory. Your computer might have:

```text
System RAM: 32 GB
GPU VRAM:    8 GB
```

for a total of 40 GB of physical memory, but they serve different purposes.

---
[[Database]]
^q-hugd