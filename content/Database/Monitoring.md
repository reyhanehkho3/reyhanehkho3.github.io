---
title: Monitoring
publish: true
date created: 2026-11-10
tags:
  - dba-agent
flashcards:
  q-exue: { nid: 1797765424834, hash: 8krg3xzq, sync: yke3thgp }
  q-r9yh: { nid: 1797765424917, hash: 73fgygmg, sync: 5thhk58a }
---
## Database Monitoring #card

Monitoring is about continuously observing database health.

This is especially relevant when you're using Grafana and Prometheus.

Here are some important metrics:

|Metric|What it tells you|
|---|---|
|CPU usage|How much CPU the database workload consumes|
|Memory usage|Memory consumption|
|Disk usage|How much storage is occupied|
|Connections|Number of active database connections|
|Transactions per second|Database workload|
|Cache hit ratio|How often requested data is served from cache|
|Query duration|How long queries take|
|Deadlocks|Number of deadlock events|
|Replication lag|How far a replica is behind|
|Database availability|Whether the database can be reached|

> [!example] Example PostgreSQL monitoring dashboard
> For example, imagine your Grafana dashboard shows:
>
> **CPU usage:**
> **95%** — High
>
> **Connections:**
> **85 / 100** — Warning
>
> **Cache hit ratio:**
> **98.5%** — Healthy
>
> **Deadlocks:**
> **3** — Investigate

Monitoring tools:

- Prometheus
    
- Grafana
    
- Grafana Alloy
    
- pg_stat_statements
^q-exue
    

## Monitoring vs. Diagnosis #card

An important distinction:

Monitoring tells you something is wrong. Diagnosis tells you why it's wrong.

For example, Prometheus might detect that CPU usage is 100%, but you need to investigate which queries, transactions, or processes are responsible.

---
[[Database]]
[[Alloy]]
[[Availability]]
[[Grafana]]
[[PostgreSQL]]
[[Prometheus]]
[[pg_stat_statements]]
^q-r9yh
