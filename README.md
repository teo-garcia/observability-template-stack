<div align="center">

# Observability Template Stack

**Open-source observability for template applications, from a local learning
stack to a bounded single-node operations profile**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Grafana](https://img.shields.io/badge/Grafana-13.1-F46800?logo=grafana&logoColor=white)](https://grafana.com)
[![Prometheus](https://img.shields.io/badge/Prometheus-3.7-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Collector-000000?logo=opentelemetry&logoColor=white)](https://opentelemetry.io)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docker.com)

Part of the [@teo-garcia/templates](https://github.com/teo-garcia/templates)
ecosystem

</div>

---

## Features

| Category | Technologies |
| --- | --- |
| **Dashboards** | Grafana with per-backend dashboards and stack health dashboard |
| **Metrics** | Prometheus scraping app `/metrics` endpoints and stack health |
| **Traces** | Tempo with TraceQL metrics support for Traces Drilldown |
| **Logs** | Loki with Alloy Docker log discovery and service labels |
| **Collection** | OpenTelemetry Collector as the shared OTLP gateway |
| **Correlation** | Tempo trace-to-logs links and Loki trace-id derived fields |
| **Alerts and SLOs** | Prometheus multi-window burn alerts with Alertmanager-compatible routing |
| **Static delivery** | Blackbox probes for availability, latency, TLS, and certificate expiry |
| **Operations** | Separate durable, private, sampled, resource-bounded Compose profile |

---

## Requirements

- Docker and Docker Compose
- Active backend template repo with `docker-compose.observability.yml`
- Shared Docker network named `templates-observability`
- One of the active backend monolith templates:
  `nest-template-monolith`, `adonis-template-monolith`,
  `fastapi-template-monolith`, `django-template-monolith`,
  `spring-template-monolith`, or `gin-template-monolith`

---

## Quick Start

```bash
make up
```

Run an app template with its observability override, then send traffic:

```bash
cd ../fastapi-template-monolith
docker compose -f docker-compose.yml -f docker-compose.observability.yml up --build
curl http://localhost:8000/health/live
curl http://localhost:8000/
```

Local Grafana starts on `http://localhost:3002`, leaving port 3001 free for
the paired backend. Anonymous Viewer access is enabled for local use.
To choose a different port, run `GRAFANA_PORT=13002 make up` and substitute
that port in the local URLs below. The smoke test reads the published port
from Docker Compose.

For the compact operations profile, set a Grafana password and start the
separate production Compose file:

```bash
export GRAFANA_ADMIN_PASSWORD='replace-with-a-secret'
make production-up
```

This profile binds its UIs to loopback, preserves data in named volumes, routes
alerts through Alertmanager, probes static releases with Blackbox, and applies
documented retention, sampling, cardinality, CPU, and memory limits. Read the
[production operations runbook](docs/production-operations.md) before using it.

---

## Services

| Tool | URL | Role |
| --- | --- | --- |
| Grafana | `http://localhost:3002` | Dashboards, Explore, logs, traces, and metrics UI |
| Prometheus | `http://localhost:9090` | Metrics storage, queries, targets, and alert rules |
| Tempo | `http://localhost:3200` | Distributed traces and TraceQL metrics |
| Loki | `http://localhost:3100` | Container logs from backend templates |
| Alloy | `http://localhost:12345` | Docker log discovery and Loki shipping |
| OTel Collector | `4317`, `4318`, `8889` | Shared OTLP gateway for backend traces |

---

## Scripts

| Command | Description |
| --- | --- |
| `make check` | Validate Compose, service configs, generated dashboards, and dashboard JSON |
| `make compose-check` | Validate the Docker Compose configuration |
| `make config-check` | Validate Prometheus, Tempo, Loki, Collector, and Alloy configs with their pinned images |
| `make dashboard-check` | Regenerate dashboards and fail on committed-output drift or invalid JSON |
| `make dashboard-generate` | Regenerate provisioned dashboard JSON files |
| `make up` | Create the shared network and start the stack |
| `make down` | Stop the stack and remove its local volume |
| `make smoke` | Boot an isolated stack, verify its runtime contracts, and clean it up |
| `make production-check` | Validate the production Compose and every production service config |
| `make production-up` | Start the password-protected, durable operations profile |
| `make production-down` | Stop the operations profile without deleting its data |
| `make production-destroy` | Stop the operations profile and explicitly delete its named volumes |
| `make failure-drill` | Prove outage detection, Alertmanager routing, recovery, and resolution |

---

## Dashboards

| Template | Dashboard |
| --- | --- |
| NestJS | `http://localhost:3002/d/backend-nest-template-monolith/nestjs-template-observability` |
| AdonisJS | `http://localhost:3002/d/backend-adonis-template-monolith/adonisjs-template-observability` |
| FastAPI | `http://localhost:3002/d/backend-fastapi-template-monolith/fastapi-template-observability` |
| Django | `http://localhost:3002/d/backend-django-template-monolith/django-template-observability` |
| Spring Boot | `http://localhost:3002/d/backend-spring-template-monolith/spring-template-observability` |
| Gin | `http://localhost:3002/d/backend-gin-template-monolith/gin-template-observability` |

Stack health is available at:

```text
http://localhost:3002/d/observability-stack-health/observability-stack-health
```

Production reliability and static delivery are available at:

```text
http://localhost:3002/d/production-reliability/production-reliability-and-error-budgets
http://localhost:3002/d/static-web-delivery/static-web-delivery
```

Traces Drilldown is available at:

```text
http://localhost:3002/a/grafana-exploretraces-app/explore
```

Known backend service names:

- `nest-template-monolith`
- `adonis-template-monolith`
- `fastapi-template-monolith`
- `django-template-monolith`
- `spring-template-monolith`
- `gin-template-monolith`

---

## How To Use The Signals

| Signal | Use it when | Start with |
| --- | --- | --- |
| Metrics | You need rates, error percentages, latency, or target health | Repo dashboard, then Prometheus targets |
| Logs | You need exact request events, exception text, or request context | Recent Logs panel or Loki Explore |
| Traces | You need request timing, slow spans, DB/Redis/external-call cost, or causality | Recent Traces panel or Traces Drilldown |

The fastest workflow is usually:

1. Check the repo dashboard for health, traffic, errors, and latency.
2. Use the route panels to identify the affected endpoint.
3. Open a trace when the route is slow or confusing.
4. Jump from the trace to logs when you need the exact request message or error.

Request logs include `request_id`, `trace_id`, `span_id`, `method`, `path`,
`status`, and `duration_ms`. Traces can jump to matching Loki logs through the
Tempo trace-to-logs link, and Loki can jump back to Tempo when a log line
contains a `trace_id`.

---

## Dashboard Concepts

### Service Health

`up{job="<service>"}` tells whether Prometheus can scrape the app's `/metrics`
endpoint from inside the Docker network.

- `1`: metrics endpoint is reachable.
- `0`: the app is down, the shared network alias is wrong, the metrics endpoint
  is failing, or the service is not currently running.

Start here when a dashboard is empty. If `up` is `0`, route/error/latency panels
will be stale or empty even if the app works from your browser.

### Availability %

Availability is calculated as non-5xx traffic over total traffic. It is not a
formal SLO, but it gives the same quick read you want in production: "are users
getting server errors right now?"

Local traffic is tiny, so one failing request can move this number sharply. Use
it as a debugging signal, not as a release gate.

### Traffic and Errors

`sum(rate(http_requests_total[5m]))` shows throughput. It answers whether the
app is receiving traffic, whether a smoke test hit the service, and whether
traffic stopped after a restart.

The Traffic and Errors panel splits total requests, 4xx, and 5xx. A 4xx spike
usually means bad input, auth, routing, or rate limiting. A 5xx spike means the
server or one of its dependencies failed.

### Latency Percentiles

Latency panels use `http_request_duration_seconds`.

- `p50` is the normal request.
- `p95` is the slow tail most users will notice.
- `p99` catches rare outliers that often hide DB, Redis, or external-call pain.

If p95 rises but p50 stays low, only some requests are slow. Open traces and
look for the slow span. If p50, p95, and p99 all rise together, the whole route
or service is slower.

### Route Breakdown

Requests by route shows `method`, `route`, and `status`. Use it to see which
route is busy, which route is failing, and whether health checks or metrics
scrapes dominate local traffic.

p95 latency by route answers the follow-up question: "which endpoint is slow?"
Open a trace from the same time window to see where the time went.

### Runtime Resources

The Runtime Resources row surfaces process-level stress metrics sourced from the
app's `/metrics` endpoint. No extra infrastructure is required.

**Node.js backends (NestJS, AdonisJS)**

| Panel | Metric | What to look for |
| --- | --- | --- |
| CPU Usage | `rate(process_cpu_seconds_total[5m])` | Sustained values near 1.0 (100% of one core) mean the process is compute-bound |
| Heap Used | `nodejs_heap_size_used_bytes` vs `nodejs_heap_size_total_bytes` | Heap used climbing toward heap total without levelling off indicates a memory leak |
| Event Loop Lag | `nodejs_eventloop_lag_seconds` | Any value above a few milliseconds means synchronous work is blocking the event loop; latency spikes follow |
| GC Duration Rate | `rate(nodejs_gc_duration_seconds_sum[5m])` by kind | A rising major-GC rate while heap used stays flat is normal churn; a rising rate while heap used also grows points to allocation pressure |

**Python backends (FastAPI, Django)**

| Panel | Metric | What to look for |
| --- | --- | --- |
| CPU Usage | `rate(process_cpu_seconds_total[5m])` | Same as Node; values above 1.0 are possible if the framework spawns threads |
| Process Memory (RSS) | `process_resident_memory_bytes` | A steadily growing RSS without a matching traffic increase suggests a leak |
| GC Collection Rate | `rate(python_gc_collections_total[5m])` by generation | Gen-2 collections are expensive; a spike here often precedes latency increases |
| Open File Descriptors | `process_open_fds` | A monotonically rising count without a traffic increase means file handles or connections are not being closed |

**JVM backend (Spring Boot)**

| Panel | Metric | What to look for |
| --- | --- | --- |
| CPU Usage | `process_cpu_usage` | Sustained values near 1.0 mean the process is compute-bound |
| JVM Memory Used | `jvm_memory_used_bytes` by area | Heap usage that keeps rising after GC can indicate retained objects or an undersized heap |
| GC Pause Rate | `rate(jvm_gc_pause_seconds_sum[5m])` | A rising pause rate signals allocation pressure and often tracks latency increases |
| Live Threads | `jvm_threads_live_threads` | Persistent growth can indicate blocked work or a thread leak |

**Go backend (Gin)**

| Panel | Metric | What to look for |
| --- | --- | --- |
| CPU Usage | `rate(process_cpu_seconds_total[5m])` | Sustained values near 1.0 mean one core is saturated |
| Heap Allocated | `go_memstats_heap_alloc_bytes` | A rising baseline after GC can indicate retained allocations |
| GC Duration Rate | `rate(go_gc_duration_seconds_sum[5m])` | A rising rate alongside heap growth indicates allocation pressure |
| Goroutines | `go_goroutines` | Persistent growth without matching load can indicate leaked goroutines |

### Stack Health

The stack dashboard watches the observability tools themselves. Use it when app
dashboards look empty or stale:

- Prometheus target health tells whether scraping works.
- Scrape duration shows whether targets are slow to answer.
- Collector span export rate confirms traces are leaving the collector.
- Tempo and Loki request rates confirm the storage/query path is alive.

---

## Debugging Recipes

| Symptom | Checks |
| --- | --- |
| Dashboard is empty | Check Scrape Health, Prometheus targets, the app observability override, then hit `/health/live`, `/metrics`, and `/`. |
| Request is slow | Inspect p95 latency, open a recent trace for the route, find the longest child span, then jump to logs if needed. |
| Route is failing | Check 5xx % and Requests By Route, identify the route/status series, then filter logs or use trace-to-logs. |
| Traces Drilldown errors | Check Tempo logs for `empty ring`, `localblocks`, or `metrics-generator`, then smoke-test TraceQL metrics. |
| Logs do not link to traces | Confirm request logs include `trace_id`, then check the Loki datasource derived field named `TraceID`. |

## Operations Profiles

The local profile models the signal workflow with low friction:

- Keep app instrumentation in the app repo and shared telemetry storage in this
  repo.
- Use stable service names through `OTEL_SERVICE_NAME`; dashboards, logs, and
  traces depend on that label.
- Prefer low-cardinality labels such as route templates, method, status, job,
  and service. Do not add user IDs, emails, request bodies, or raw URLs as
  metric labels.
- Use metrics for trends, traces for causality, and logs for exact context.
- Treat alert rules here as examples. The thresholds are intentionally small so
  template regressions are visible during practice.

The separate operations profile makes durability, access, retention, trace
sampling, cardinality, resources, SLOs, and alert routing executable. It is a
compact single-node path, not high availability. TLS ingress, real notification
receivers, backups, public target URLs, CDN access logs, and live cost review
remain deployment-owned. The exact boundaries and runbook are documented in
[`docs/production-operations.md`](docs/production-operations.md).

TraceQL metrics smoke:

```bash
now=$(date +%s)
start=$((now - 1800))
curl -G http://localhost:3200/api/metrics/query_range \
  --data-urlencode 'q={resource.service.name != nil} | rate() by(resource.service.name)' \
  --data-urlencode "start=$start" \
  --data-urlencode "end=$now" \
  --data-urlencode 'step=30s'
```

---

## Verification

| Command | Description |
| --- | --- |
| `make check` | Validate committed configuration and generated dashboards |
| `make smoke` | Boot the stack and verify readiness, provisioning, rules, and TraceQL metrics |
| `docker compose config` | Validate Compose configuration |
| `curl -fsS http://localhost:9090/-/ready` | Check Prometheus readiness |
| `curl -fsS http://localhost:3200/ready` | Check Tempo readiness |
| `curl -fsS http://localhost:3002/api/health` | Check Grafana health |
| `curl -fsS http://localhost:3100/ready` | Check Loki readiness |
| `curl -fsS http://localhost:12345/-/ready` | Check Alloy readiness |

Provisioning smoke:

```bash
curl -fsS 'http://localhost:3002/api/search?query=Observability'
curl -fsS 'http://localhost:3002/api/datasources'
```

Trace smoke:

```bash
curl -G http://localhost:3200/api/search \
  --data-urlencode 'tags=service.name=fastapi-template-monolith'
```

Log smoke:

```bash
curl -G http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service_name="fastapi-template-monolith"}'
```

---

## Project Structure

| Path | Purpose |
| --- | --- |
| `docker-compose.yml` | Local Grafana, Prometheus, Tempo, Loki, Alloy, and OTel Collector stack |
| `docker-compose.production.yml` | Durable, private, resource-bounded operations profile |
| `grafana/provisioning/datasources/` | Provisioned Prometheus, Tempo, and Loki datasources |
| `grafana/provisioning/dashboards/` | Provisioned per-backend Grafana dashboards |
| `prometheus/` | Local/production scrape configs, target enrollment, SLOs, and alerts |
| `alertmanager/` | Default local routing policy; deployments inject a real receiver |
| `blackbox/` | HTTP/TLS probe modules for static distributions |
| `loki/` | Explicit production log retention and ingestion limits |
| `tempo/` | Tempo 3 local trace storage and TraceQL metrics configuration |
| `otel-collector/` | OTLP receiver and Tempo exporter pipeline |
| `alloy/` | Docker log discovery and Loki forwarding config |

---

## Stack Components

| Area | Tooling |
| --- | --- |
| Local metrics | Prometheus scrape targets for active backend monoliths |
| Local traces | OpenTelemetry Collector plus Tempo |
| Local logs | Alloy Docker discovery plus Loki |
| Dashboards | Grafana file provisioning at the root folder |
| Alerts | Prometheus rule examples for common backend symptoms |
| Production alert routing | Alertmanager with bounded grouping and inhibition |
| Static delivery | Blackbox HTTP/TLS probes and a generated delivery dashboard |
| Network | Shared `templates-observability` Docker network |

---

## Related Templates

| Template | Description |
| --- | --- |
| `nest-template-monolith` | NestJS backend with OpenTelemetry SDK wiring |
| `adonis-template-monolith` | AdonisJS backend with OpenTelemetry SDK wiring |
| `fastapi-template-monolith` | FastAPI backend with OpenTelemetry SDK wiring |
| `django-template-monolith` | Django backend with OpenTelemetry SDK wiring |
| `spring-template-monolith` | Spring Boot backend with OpenTelemetry SDK wiring |
| `gin-template-monolith` | Gin backend with OpenTelemetry SDK wiring |

---

## License

MIT

---

<div align="center">
  <sub>Built by <a href="https://github.com/teo-garcia">teo-garcia</a></sub>
</div>
