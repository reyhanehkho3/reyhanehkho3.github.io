---
title: RAM Vs. CPU
publish: true
date created: 2026-12-26
flashcards:
  q-f5g3: { nid: 1798292543741, hash: jxvy4e24, sync: 4ge4vy5t }
  q-ppgz: { nid: 1798292543814, hash: 7ndcfgc6, sync: 2xc4in2d }
  q-hu6t: { nid: 1798292543998, hash: zurh8u72, sync: pb7qgckt }
  q-qhjd: { nid: 1798292544080, hash: 4hsbbc4n, sync: mqsr3chx }
---
## CPU (Central Processing Unit) #card

CPU is the **brain of the computer**. It executes instructions and performs calculations.

**Examples:**

- Running programs.
- Executing code.
- Performing calculations.
- Processing SQL queries.

**More CPU power generally means faster processing.**
^q-f5g3

## RAM (Random Access Memory) #card

RAM is the computer's **temporary workspace**. It stores the data and programs that are currently being used.

**Examples:**

- Data used by Chrome.
- Files and code loaded by VS Code.
- Data used by running Docker containers.
- Data used by PostgreSQL.

RAM is volatile memory, meaning its contents are lost when the computer is turned off.

**More RAM allows you to run more applications and handle more data simultaneously.**
^q-ppgz

## CPU vs. RAM #card

| Feature | CPU | RAM |
| --- | --- | --- |
| Full name | Central Processing Unit | Random Access Memory |
| Purpose | Processes instructions | Stores temporary data |
| Role | Worker | Workspace |
| Measured in | GHz, cores | GB |
| Insufficient resources | Slow processing | Slow applications or crashes |
^q-hu6t

## How CPU and RAM Work Together #card

Imagine running a Node.js application:

1. You start your application.
2. The application is loaded into RAM.
3. The CPU executes the application's instructions.
4. The CPU reads and processes data from RAM.
5. The application produces results.

> [!example] Simple Analogy
> Imagine a kitchen:
>
> - **CPU:** The chef who prepares the food.
> - **RAM:** The kitchen counter where ingredients are placed.
> - **Storage (SSD/HDD):** The refrigerator where ingredients are stored long-term.
>
> A faster chef (CPU) can prepare food faster, but needs enough counter space (RAM) to work efficiently.
^q-qhjd

## Checking CPU and RAM in Ubuntu

```bash
# Check RAM usage
free -h

# Get CPU information
lscpu

# Monitor CPU and RAM usage in real time
htop
```

**Remember:**

- High CPU usage means the processor is working hard.
- High RAM usage means available memory is being consumed.
- If RAM becomes insufficient, the operating system may use `swap`, which is much slower than RAM.

---
[[Backend]]
[[CPU]]
[[VRAM]]
[[Node-js]]
[[Docker]]
[[PostgreSQL]]
[[SQL]]
