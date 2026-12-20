---
title: Prometheus
publish: true
date created: 2026-09-11
flashcards:
  q-gyyu: { hash: dzu3cnvs }
  q-xw9e: { nid: 1797764582228, hash: qfwc5ukt, sync: 2idnambt }
  q-qeeu: { nid: 1797764582276, hash: i9dia7df, sync: d7gpkt4a }
  q-3csn: { nid: 1797764582377, hash: nw5f6qa8, sync: hxffwgin }
  q-b435: { nid: 1797768965548, hash: 222w46xz, sync: 8tqd9i7y }
  q-vepj: { hash: 3pfaiexx }
  q-59vc: { hash: nym3imyz }
---
## Prometheus #card

**Prometheus** is a system for **collecting and storing metrics** from your applications and infrastructure.

The easiest mental model:

> **Prometheus = a database + monitoring system for numbers over time.**

> [!example] Example
> Your backend might expose metrics like:
>
> ```text
> http_requests_total 152340
> http_errors_total 342
> http_request_duration_seconds 0.18
> active_users 57
> ```
>
> Prometheus periodically collects these metrics and stores them.
>
> ```text
> Your application
>       │
>       │ metrics
>       ▼
>   Prometheus
>       │
>       │ query
>       ▼
>    Grafana
>       │
>       ▼
>    Dashboard
> ```
^q-gyyu

## Metric #card

A **metric** is a measurable number.

For example:

```text
CPU usage        → 72%
Memory usage     → 4.2 GB
Requests         → 850/sec
Errors           → 12/sec
Response time    → 180 ms
```

Prometheus is particularly good at storing these **time-series data**:

```text
10:00 → 120 requests/sec
10:01 → 145 requests/sec
10:02 → 190 requests/sec
10:03 → 850 requests/sec  ← something happened
```
^q-xw9e

## Prometheus + Grafana #card

They're often used together:

```text
              Application
                   │
                   │ metrics
                   ▼
              Prometheus
                   │
                   │ PromQL
                   ▼
                Grafana
                   │
                   ▼
              📊 Dashboard
```

**Prometheus** stores and queries the metrics.

**Grafana** displays them nicely.

For example, Grafana might ask Prometheus:

```text
"What was the HTTP error rate during the last hour?"
```

using **PromQL** (Prometheus Query Language).
^q-qeeu

## Prometheus vs. OpenSearch #card

This distinction is important:

|                       | Prometheus  | OpenSearch                      |
| --------------------- | ----------- | ------------------------------- |
| Main data             | Metrics     | Logs / searchable events        |
| Example               | `CPU = 72%` | `"Database connection failed"`  |
| Data type             | Time series | Documents                       |
| Query                 | PromQL      | OpenSearch query                |
| Typical visualization | Grafana     | OpenSearch Dashboards / Grafana |

So your monitoring stack could look like:

```text
                    Application
                         │
                 OpenTelemetry
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
        Logs          Metrics         Traces
          │              │              │
          ▼              ▼              ▼
     OpenSearch      Prometheus      Tempo/Jaeger
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                      Grafana
```

**Mental shortcut:**

- **Prometheus** → "How many? How fast? How often?"
    
- **OpenSearch** → "What happened?"
    
- **Tracing** → "What happened during this particular request?"
    
- **Grafana** → "Show me all of this."
^q-b435

## Prometheus vs. Grafana Responsibilities #card

They have different responsibilities:

|Component|Responsibility|
|---|---|
|Prometheus|Collects and stores metrics|
|Grafana|Displays metrics in dashboards and graphs|
|Exporter|Exposes metrics from a system or database|
|Alloy|Collects and forwards telemetry data|

Think of it this way:

- Exporter: Provides the information.
    
- Prometheus: Collects and stores the information.
    
- Grafana: Shows you the information visually.
^q-vepj
    

## How They Work Together in Your Setup

[Prometheus Node Exporter ve Postgres Exporter Kurulumu | by Cihat Küçükbağrıaçık | Medium](https://images.openai.com/static-rsc-4/g0Ax4GGjgYA4Y2FiaTtSWk9licJynPmKPoN11_NLdAPK24tgo4TQ3dLTedb-hqXBRkSQIVzXGyyNjLWWu4gGwHV8ZNTdZwc7wrX1ND-6Zk_Y1G7E5Ot6NJixcuvU1x0kVtddQiUwKh06HWwbaouOH1PtkZa-n6iqi0Xb3gZl-bM?purpose=inline)

[cihadkba.medium.com](https://cihadkba.medium.com/prometheus-node-exporter-ve-postgres-exporter-kurulumu-4e6d7f96d57b?utm_source=chatgpt.com)

Your current architecture is approximately:

```
         PostgreSQL Database
                 |
          +------+------+
          |             |
     postgres       node-exporter
     exporter       (system metrics)
          |             |
          +------+------+
                 |
              Alloy
                 |
            Prometheus
                 |
              Grafana
                 |
          Monitoring Dashboard
```

One important detail: your actual Alloy configuration determines which metrics are collected and where they are sent. Prometheus can also scrape exporters directly without Alloy.

## Detecting Database Downtime with Prometheus #card

For example, imagine you stop PostgreSQL:

```
sudo systemctl stop postgresql
```

Your monitoring setup can detect this:

1. The PostgreSQL exporter cannot connect to PostgreSQL.
    
2. It reports that the database is unavailable.
    
3. Prometheus records the availability metric.
    
4. Grafana displays the database as DOWN (if configured to visualize that metric).
    

You can also configure alerts to notify you when this happens.
^q-59vc

## Why Use Both Prometheus and Grafana? #card

You don't necessarily need both, but they complement each other.

- Prometheus is primarily a metrics collection and time-series storage system.
    
- Grafana is primarily a visualization and dashboard platform.
    

Grafana doesn't normally collect and store all those metrics itself. It queries Prometheus to retrieve them.

The most important thing to remember:

Prometheus is the data collector and storage system; Grafana is the visual interface that helps you understand that data.

For your database-support agent project, this combination is useful because your agent could eventually query monitoring metrics to investigate problems such as high CPU usage, connection exhaustion, or database downtime.

---
[[DevOps]]
[[My-Journey-In-Codeless]]
[[Grafana]]
[[Alloy]]
[[Architecture]]
[[Availability]]
[[PostgreSQL]]
^q-3csn
