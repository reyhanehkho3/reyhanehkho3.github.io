---
title: Grafana
publish: true
date created: 2026-09-11
flashcards:
  q-aez8: { nid: 1797764593012, hash: f488yvem, sync: a8nygvwr }
  q-zkhq: { nid: 1797764593087, hash: wx58a6j6, sync: wp5v3gux }
  q-ubje: { nid: 1797764593157, hash: euing5m7, sync: p2wbgv6d }
  q-q57p: { nid: 1797764593206, hash: 8xksec2z, sync: v5mzshr4 }
---
## Grafana #card

**Grafana** is a tool for **visualizing and monitoring your application's data**.

The easiest mental model is:

> **Grafana = a dashboard for your monitoring data.**

> [!example] Example
> Your application produces metrics:
>
> ```text
> CPU usage:       72%
> Memory usage:    4.2 GB
> Requests/sec:    850
> Error rate:      2.3%
> Response time:   180 ms
> ```
>
> Grafana can turn these into dashboards:
>
> ```text
> ┌──────────────────────────────────────┐
> │        Application Dashboard         │
> ├──────────────┬──────────────┬────────┤
> │ CPU          │ Memory       │ Errors │
> │   72%        │   4.2 GB     │  2.3% │
> ├──────────────┴──────────────┴────────┤
> │ Requests/sec                         │
> │     /\      /\                       │
> │ ___/  \____/  \___                   │
> ├──────────────────────────────────────┤
> │ Response time                        │
> │ 120ms ───────── 180ms ─── 250ms      │
> └──────────────────────────────────────┘
> ```
^q-aez8

## How Grafana Connects to Data Sources #card

Grafana doesn't usually collect the data itself. It connects to **data sources**.

For example:

```text
Application
    │
    ├── metrics ──────► Prometheus
    │                      │
    │                      ▼
    │                   Grafana
    │
    ├── logs ─────────► OpenSearch
    │                      │
    │                      ▼
    │                   Grafana
    │
    └── traces ───────► Tempo/Jaeger
                           │
                           ▼
                        Grafana
```

So:

- **OpenTelemetry** → collects/instruments telemetry.
    
- **Prometheus** → commonly stores metrics.
    
- **OpenSearch** → stores/searches logs.
    
- **Jaeger/Tempo** → stores traces.
    
- **Grafana** → visualizes and queries these sources.
^q-zkhq
    

## Grafana Alerts #card

Grafana can also do alerts.

For example:

```text
IF
error_rate > 5%
FOR
5 minutes

THEN
send alert
```

You could get:

> 🚨 API error rate is above 5%.
^q-ubje

## Monitoring Architecture Overview #card

For the monitoring concepts you've been asking about:

```text
                 Your Application
                       │
                 OpenTelemetry
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
        Logs        Metrics       Traces
          │            │            │
          ▼            ▼            ▼
     OpenSearch    Prometheus   Tempo/Jaeger
          │            │            │
          └────────────┼────────────┘
                       ▼
                    Grafana
                       │
                       ▼
             Dashboards + Alerts
```

**In one sentence:** Grafana is the **visualization and monitoring interface** where you look at your application's logs, metrics, traces, and alerts.


---
[[DevOps]]
[[My-Journey-In-Codeless]]
[[API]]
[[OpenTelemetry]]
[[Prometheus]]
^q-q57p
