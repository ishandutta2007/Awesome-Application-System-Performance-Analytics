# Awesome-Application-System-Performance-Analytics

# Awesome Application & System Performance Analytics [![Awesome](https://awesome.re)](https://awesome.re)

Top Application System Performance Analytics (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source application & system performance analytics software, full-stack OpenTelemetry APM & observability platforms (Datadog / New Relic / Dynatrace / Honeycomb alternatives), real-time infrastructure & system metrics monitors, distributed tracing & continuous profiling engines, database performance analyzers, and commercial SaaS performance analytics platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Full-Stack Open-Source APM & Performance Observability Suites](#full-stack-open-source-apm--performance-observability-suites)
  - [Real-Time System, Server & Infrastructure Performance Monitoring](#real-time-system-server--infrastructure-performance-monitoring)
  - [Time-Series Metrics Engines & Interactive Analytics Dashboards](#time-series-metrics-engines--interactive-analytics-dashboards)
  - [Distributed Tracing & High-Cardinality Telemetry Backends (Honeycomb Alternatives)](#distributed-tracing--high-cardinality-telemetry-backends-honeycomb-alternatives)
  - [Continuous Profiling, Flamegraphs & eBPF Kernel Performance Tools](#continuous-profiling-flamegraphs--ebpf-kernel-performance-tools)
  - [Database & Query Performance Analytics](#database--query-performance-analytics)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Full-Stack Open-Source APM & Performance Observability Suites

* [SigNoz](https://signoz.io) - Open-source APM, logs, metrics, and distributed tracing platform built natively on OpenTelemetry and ClickHouse for end-to-end latency and throughput analytics. ([Source Code](https://github.com))
* [Apache SkyWalking](https://apache.org) - Mature open-source APM system engineered for microservices, cloud-native, and container architectures with automatic service dependency graphs. ([Source Code](https://github.com))
* [Uptrace](https://uptrace.dev) - Open-source OpenTelemetry APM tool offering distributed tracing, metrics, logs, and SQL-like analytical queries across polyglot services. ([Source Code](https://github.com))
* [HyperDX](https://hyperdx.io) - Developer-friendly open-source observability platform built on ClickHouse and OpenTelemetry unifying session replays, logs, metrics, and traces. ([Source Code](https://github.com))
* [OpenObserve](https://openobserve.ai) - Cloud-native open-source observability platform written in Rust for logs, metrics, traces, and RUM with ultra-low storage overhead. ([Source Code](https://github.com))
* [Pinpoint](https://github.io) - Enterprise-grade open-source APM tool for large-scale distributed systems offering code-level transaction tracking and topology visualization. ([Source Code](https://github.com))

### Real-Time System, Server & Infrastructure Performance Monitoring

* [Netdata](https://netdata.cloud) - Real-time, per-second infrastructure and system performance monitoring console with zero-configuration ML anomaly detection and thousands of collectors. ([Source Code](https://github.com))
* [Zabbix](https://zabbix.com) - Enterprise-class open-source distributed monitoring solution for tracking server, network, VM, and cloud performance metrics with predictive thresholds. ([Source Code](https://github.com))
* [Beszel](https://beszel.dev) - Lightweight, modern open-source server monitoring hub featuring historical resource analytics, Docker container stats, and configurable alerts. ([Source Code](https://github.com))
* [Glances](https://github.io) - Cross-platform open-source system monitoring tool written in Python presenting CPU, memory, disk I/O, network, and container metrics via CLI, Web UI, and REST API. ([Source Code](https://github.com))
* [btop++](https://github.com) - Modern, responsive terminal-based resource monitor displaying live processor, memory, disk, network, and process performance graphs.

### Time-Series Metrics Engines & Interactive Analytics Dashboards

* [Grafana](https://grafana.com) - Industry-standard open-source analytics and interactive visualization platform unifying metrics, traces, logs, and profiles across 150+ data sources. ([Source Code](https://github.com))
* [Prometheus](https://prometheus.io) - CNCF graduated open-source time-series monitoring system and PromQL analytical query engine for system and microservice telemetry. ([Source Code](https://github.com))
* [VictoriaMetrics](https://victoriametrics.com) - Fast, cost-effective, high-cardinality open-source time-series database and monitoring solution drop-in compatible with Prometheus. ([Source Code](https://github.com))
* [Grafana Mimir](https://grafana.comoss/mimir/) - Open-source, horizontally scalable, multi-tenant time-series database engineered for long-term Prometheus metrics storage at massive scale. ([Source Code](https://github.com))
* [InfluxDB (OSS)](https://influxdata.com) - Purpose-built open-source time-series platform designed for high-ingestion system telemetry, IoT sensors, and real-time analytics. ([Source Code](https://github.com))

### Distributed Tracing & High-Cardinality Telemetry Backends (Honeycomb Alternatives)

* [Jaeger](https://jaegertracing.io) - CNCF graduated open-source distributed tracing platform for analyzing service latency, critical paths, and microservice dependencies. ([Source Code](https://github.com))
* [Grafana Tempo](https://grafana.comoss/tempo/) - High-scale, cost-efficient open-source distributed tracing backend utilizing TraceQL for high-cardinality span analytics over object storage. ([Source Code](https://github.com))
* [OpenTelemetry Collector](https://opentelemetry.io) - Vendor-neutral open-source telemetry pipeline for receiving, processing, and exporting high-cardinality traces, metrics, and logs. ([Source Code](https://github.com))

### Continuous Profiling, Flamegraphs & eBPF Kernel Performance Tools

* [Grafana Pyroscope](https://grafana.comoss/pyroscope/) - Open-source continuous profiling platform for analyzing CPU, memory, and goroutine bottlenecks with interactive flamegraphs. ([Source Code](https://github.com))
* [Parca](https://parca.dev) - Open-source eBPF-based continuous profiling system providing always-on, whole-system CPU and memory performance analytics with minimal overhead. ([Source Code](https://github.com))
* [Pixie (CNCF)](https://px.dev) - Open-source Kubernetes observability tool using eBPF to automatically capture protocol latency, throughput, and flamegraphs with zero code changes. ([Source Code](https://github.com))
* [Coroot](https://coroot.com) - Open-source eBPF-powered APM and system performance platform featuring automated root-cause analysis, continuous profiling, and service maps. ([Source Code](https://github.com))
* [bpftrace](https://bpftrace.org) - High-level tracing language for Linux eBPF enabling deep kernel and user-space latency histograms and system performance diagnostics. ([Source Code](https://github.com))

### Database & Query Performance Analytics

* [Percona Monitoring and Management (PMM)](https://percona.com) - Best-of-breed open-source database observability and query performance analytics platform for MySQL, PostgreSQL, MongoDB, and Valkey. ([Source Code](https://github.com))
* [pgBadger](https://darold.net) - Fast PostgreSQL log analyzer generating detailed HTML performance reports, slow query histograms, and lock statistics. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Oracle Cloud Infrastructure (OCI) Operations Insights & APM](https://oracle.com) - Enterprise cloud performance analytics platform providing ML-based capacity planning, SQL warehouse tuning, and full-stack application performance diagnostics.
* [Datadog](https://datadoghq.com) - Cloud-scale monitoring and performance analytics platform unifying infrastructure metrics, APM distributed tracing, database monitoring, continuous profiling, and RUM.
* [New Relic](https://newrelic.com) - All-in-one cloud observability platform offering code-level APM diagnostics, infrastructure monitoring, browser/mobile performance, and NRQL analytics.
* [Dynatrace](https://dynatrace.com) - AI-powered enterprise observability platform featuring OneAgent automatic instrumentation, Smartscape dependency topology, and Davis AI performance analytics.
* [Cisco AppDynamics](https://appdynamics.com) - Enterprise APM and business performance analytics solution correlating infrastructure and code-level telemetry with real-time business KPIs.
* [Grafana Cloud](https://grafana.comproducts/cloud/) - Fully managed composable observability stack uniting hosted Grafana, Mimir metrics, Tempo tracing, Pyroscope profiling, and Loki logs.
* [Honeycomb](https://honeycomb.io) - High-cardinality observability and performance analytics platform built for modern distributed systems with BubbleUp outlier isolation and Query Assistant AI.
* [Elastic Observability & Elastic APM](https://elastic.co) - Unified observability solution built on Elasticsearch combining OpenTelemetry-native APM, system metrics, logs, and AI diagnostics.
