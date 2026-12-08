---
title: 'Architectural Overview & End-to-End Workflow: How Kubernetes, Filebeat, Logstash,
  and OpenSearch Work Together for Centralized Logging'
slug: architectural-overview-end-to-end-workflow-how-kubernetes-filebeat-logstash-and-opensearch-work
date: '2026-12-08'
status: published
description: Ephemeral container filesystems present a fundamental architectural challenge
  in distributed environments. Because containers are transient, any logs written
  directly to a local…
tags: []
section: 7
topic: kubernetes
cover_image: https://spmahapatra.github.io/recordings/architectural-overview-end-to-end-workflow-how-kubernetes-filebeat-logstash-and-opensearch-work/kubernetes_log_journey_architecture.svg
canonical_url: https://spmahapatra.github.io/architectural-overview-end-to-end-workflow-how-kubernetes-filebeat-logstash-and-opensearch-work-
---

## Introduction to Centralized Logging in Kubernetes

Ephemeral container filesystems present a fundamental architectural challenge in distributed environments. Because containers are transient, any logs written directly to a local writable layer vanish the moment the pod restarts, reschedules, or terminates. This impermanence necessitates externalized log aggregation to ensure auditability, debugging capability, and historical analysis.

Relying solely on node-level stdout and stderr collection limits observability. While standard node logs capture stream output, they remain fragmented across disparate cluster nodes, lack long-term retention policies, and lack cross-node correlation capabilities. Centralized indexing strategies solve this by routing logs away from volatile node storage into a dedicated search and analytics cluster.

The high-level data pipeline governs the journey of every log entry:
1. **Container Runtime:** Emits stdout/stderr streams to node storage (`/var/log/pods/`).
2. **Filebeat DaemonSet:** Harvests raw node logs, appends vital Kubernetes metadata, and ships payloads.
3. **Logstash:** Receives, parses, filters, and routes the ingested stream into structured documents.
4. **OpenSearch:** Indexes and stores the structured documents for low-latency querying.
5. **OpenSearch Dashboards:** Provides visual interfaces for SREs and platform engineers to query and analyze telemetry data.

Each tier maintains strict operational boundaries. Kubernetes node logging handles native stream capture; Filebeat provides lightweight, zero-loss shipping; Logstash acts as the heavy-lifting transformation engine; and OpenSearch delivers distributed persistence and search execution.

![End-to-End Kubernetes Centralized Logging Architecture](/recordings/architectural-overview-end-to-end-workflow-how-kubernetes-filebeat-logstash-and-opensearch-work/kubernetes_log_journey_architecture.svg)
*Complete architectural overview of the log journey from container stdout/stderr through Filebeat, Logstash, OpenSearch, and OpenSearch Dashboards.*

## Kubernetes Node Logging and Container Runtime Mechanics

Every containerized application running in Kubernetes writes standard output (`stdout`) and standard error (`stderr`) streams. The container runtime—such as `containerd` or CRI-O—intercepts these streams and writes them directly to the underlying worker node's disk. Understanding this low-level write path is critical for designing reliable log collection pipelines.

* **Runtime Capture to Host Disk:** The container runtime manages the redirection of `stdout` and `stderr` from the container namespaces down to the host operating system. These streams are written to flat files on the node filesystem, stripping away container abstraction layers and capturing raw application output.
* **Standard Host Directory Structures:** Container runtimes and Kubernetes maintain predictable directory layouts on the worker node. Typically, container logs reside under `/var/log/pods/`, where Kubernetes structures directories using the Pod's UUID and namespace. Within these directories, symlinks point to the actual container log files located under `/var/log/containers/`. This hierarchical mapping ensures that log paths remain discoverable.
* **DaemonSet Coverage:** To harvest these node-level files reliably, log collection agents are deployed as a Kubernetes `DaemonSet`. A `DaemonSet` guarantees that exactly one pod instance of the log shipper runs on every eligible worker node. As new nodes join the cluster or pods scale across nodes, the `DaemonSet` automatically binds the collector to the node's local `/var/log` mount paths, ensuring zero-gap cluster-wide visibility.
* **Edge Cases and Data Loss:** Production environments introduce operational challenges. Log rotation policies managed by the container runtime can truncate or delete active files rapidly under high throughput, requiring log shippers to track file inodes carefully. Furthermore, sudden pod terminations or node crashes can truncate final buffer flushes, presenting a inherent risk of data loss before the log shipper reads the trailing bytes from the host filesystem.

## Filebeat: Lightweight Shipping and Metadata Enrichment

Filebeat serves as the resource-efficient edge shipper in a centralized logging architecture. Running as a DaemonSet across every cluster node, it operates close to the infrastructure to capture telemetry without consuming excessive compute resources.

* **Host-Level Tailing Mechanism:** Filebeat does not read directly from container runtimes via an API for primary log collection. Instead, it directly tails the standard container log files written by the container runtime to the host node's local filesystem (typically under `/var/log/pods/`). It maintains internal registry files to track harvesting offsets persistently. This ensures that even if Filebeat restarts or the node experiences unexpected reboots, log ingestion resumes precisely where it left off, preventing data loss or duplication.
* **Kubernetes API Metadata Enrichment:** Raw container logs lack cluster context, containing only raw strings and timestamps. Filebeat solves this by leveraging the Kubernetes autodiscover feature and querying the local kube-apiserver. It intercepts the filepath of the container log, extracts the Pod UID and container ID, and dynamically injects crucial contextual metadata—including Pod names, namespaces, custom labels, and annotations—directly into the log event JSON structure.
* **Resource Footprint and Throttling Strategies:** Because Filebeat runs on every node, keeping its memory and CPU footprint minimal is critical for platform stability. Filebeat achieves this through a Go-based binary architecture with low memory overhead. To handle high-throughput logging nodes safely, administrators configure backpressure-sensitive settings. Filebeat automatically throttles its reading speed when downstream ingestion layers (like Logstash or OpenSearch) slow down, preventing the shipper from overwhelming local node disk I/O or exhausting its own memory buffers.
* **Failure Modes and Network Partitions:** When a network partition severs the connection between a node's Filebeat instance and the downstream Logstash pipeline, Filebeat enters a robust buffering state. It holds unacknowledged logs in local memory and spills over to local disk buffers depending on configuration. Once network connectivity is restored, Filebeat automatically resumes transmission from its last confirmed registry offset, guaranteeing at-least-once delivery semantics across transient network failures.

## Logstash: Parsing, Filtering, and Conditional Routing

The Logstash layer acts as the heavy data-processing engine of the centralized logging architecture. While lightweight shippers handle transport, Logstash ingests raw log streams, normalizes schemas, drops unwanted noise, and routes data securely to appropriate downstream persistence layers.

### Pipeline Architecture: Inputs, Filters, and Outputs

A standard Logstash pipeline consists of three sequential processing stages:

*   **Inputs:** Accept incoming log data streams. In this architecture, Logstash typically listens for incoming logs pushed by Filebeat via secure TCP (using the Beats input plugin).
*   **Filters:** Execute deterministic mutations on the event stream. This stage is where unstructured log lines are parsed, enriched with custom fields, and stripped of unnecessary metadata.
*   **Outputs:** Deliver the processed documents to their final destinations. For centralized logging, this stage writes structured JSON documents directly into OpenSearch indices.

### Grok Parsing and Schema Normalization

Raw application logs frequently arrive as unstructured strings containing timestamps, log levels, messages, and arbitrary stack traces. Logstash uses the **Grok** filter plugin to match these strings against regular expression patterns, converting unstructured text into structured JSON fields.

For example, a standard Apache access log or custom JSON-like text string is parsed into

discrete attributes such `clientip`, `timestamp`, `verb`, `response`, and `message`. Standardizing these fields ensures that queries across microservices remain uniform, regardless of how individual programming languages or frameworks format their console output.

### Conditional Routing and Namespace-Based Indexing

In multi-tenant Kubernetes clusters, distinct applications reside in separate namespaces with varying compliance, retention, and security requirements. Logstash uses conditional `if/else` logic to examine metadata injected earlier by Filebeat, routing logs dynamically based on criteria like the Kubernetes namespace.

```ruby
filter {
  # Common parsing filters apply here
}
output  {
  if [kubernetes][namespace] == "production-fintech" {
    opensearch {
      index => "k8s-prod-fintech-%{+YYYY.MM.dd}"
      # OpenSearch cluster endpoint configuration
    }
  } else {
    opensearch {
      index => "k8s-general-%{+YYYY.MM.dd}"
    }
  }
}
```

This conditional routing ensures that high-volume, sensitive namespaces can be indexed into dedicated OpenSearch storage tiers with isolated access controls and retention policies.

### Memory Management and Backpressure Handling

Because Logstash performs CPU-intensive parsing operations, tuning its runtime environment is critical for platform stability. Operators must configure JVM heap sizing carefully to avoid memory pressure and excessive garbage collection pauses.

Logstash implements backpressure handling natively via persistent queues. If the downstream OpenSearch cluster experiences high load or temporary network degradation, Logstash buffers incoming data to disk rather than accepting more data than it can process. This mechanism prevents Out-Of-Memory (OOM) crashes and eliminates data loss at the aggregation boundary.

![Logstash Pipeline Architecture and Processing Flow](/recordings/architectural-overview-end-to-end-workflow-how-kubernetes-filebeat-logstash-and-opensearch-work/logstash_pipeline_flow.svg)
*Detailed view of the Logstash processing engine, highlighting Beats inputs, Grok parsing filters, conditional routing, and persistent queue backpressure handling.*

## OpenSearch: Distributed Indexing, Sharding, and Storage

OpenSearch acts as the analytical and storage backbone of the centralized logging pipeline, receiving structured log payloads from Logstash, indexing them for rapid full-text search, and managing long-term data retention.

### Index Lifecycle and Templates
Log data written to OpenSearch is organized into time-series indices, typically following a pattern like `logs-app-YYYY.MM.DD`. Index templates automate the configuration of newly created indices by pre-defining mappings, settings, and aliases. As log volumes grow, rollover policies automatically transition active write indices to read-only states once they reach specific age or size thresholds (e.g., 30 days or 50 GB), ensuring predictable index sizing and preventing performance degradation.

### Shards, Fault Tolerance, and Scale
To handle massive log throughput, OpenSearch distributes indices across a cluster using primary and replica shards:
*   **Primary Shards:** The initial containers for indexed documents, responsible for write operations and initial search queries. The number of primary shards must be defined upon index creation and dictates the write parallelism limit.
*   **Replica Shards:** Exact copies of primary shards distributed across different cluster nodes. Replicas provide high availability by failing over automatically if a node crashes, while also scaling read performance by distributing search queries across multiple nodes.

### Storage Optimization and Tiering
Maintaining years of log data in hot storage is cost-prohibitive. Index Lifecycle Management (ILM) automates data migration through tiered storage architectures:
*   **Hot Tier:** High-performance SSD storage optimized for rapid ingestion and frequent querying of recent logs.
*   **Warm/Cold Tiers:** Cheaper storage nodes with higher density and lower-performance disks, where read-only indices are moved as query frequency drops.
*   **Frozen Tier:** Searchable snapshots stored in object storage (like AWS S3), significantly reducing infrastructure costs for archival compliance data.

### Cluster Health and Operational Bottlenecks
Monitoring OpenSearch requires tracking specific performance indicators to maintain cluster stability:
*   **Cluster Health:** Monitored via Green, Yellow, or Red states, reflecting whether all primary and replica shards are successfully allocated.
*   **JVM Heap Considerations:** Garbage collection pauses can trigger node dropouts if the JVM heap exceeds 75-85% utilization, making proper heap sizing critical.
*   **Shard Allocation Bottlenecks:** Imbalanced shard counts per node or unassigned shards resulting from disk watermark thresholds being breached require proactive rerouting and capacity planning.

## OpenSearch Dashboards: Querying and Observability

OpenSearch Dashboards serves as the visualization and user interface tier in your centralized logging architecture. It connects directly to the underlying OpenSearch cluster via REST APIs, acting as the primary control plane for data exploration, visual analytics, and security configuration. Rather than interacting with raw indices directly, users query the cluster through abstracted patterns that aggregate structured log documents into cohesive operational views.

Transforming raw logs into actionable insights begins within the Discover interface, where platform engineers construct saved searches using OpenSearch Query Language (OSQL) or Lucene query syntax. You can filter logs by severity, service name, or Kubernetes namespace, then transition these filtered states into visual panels. By grouping metrics over time—such as error rate spikes or container restart frequencies—teams build structured time-series dashboards that track cluster health and application behavior across environments.

Securing access to these insights requires strict implementation of role-based access control (RBAC) and multi-tenancy within OpenSearch Dashboards. RBAC maps users to specific backend roles, restricting which indices they can query. Multi-tenancy isolates saved objects, dashboards, and visualizations so that distinct engineering teams or business units only access their designated operational data, preventing unauthorized cross-tenant data exposure.

As log volumes scale, operators must actively debug query performance issues to maintain interface responsiveness. High search request latency often stems from unoptimized time-range selections, deep pagination, or wildcard queries on unindexed text fields. Analyzing the OpenSearch cluster's slow logs and inspecting index mapping constraints—such as avoiding high cardinality text fields in aggregations—ensures queries execute efficiently against heavily populated shard structures.

## End-to-End Lifecycle Trace and Troubleshooting Blueprint

Tracing a log line from its origin to a searchable dashboard reveals how every layer collaborates. When an application writes `{"level":"error","msg":"connection refused"}` to `stdout`, the container runtime writes it to a host-level log file under `/var/log/pods/`. Next, the Filebeat DaemonSet detects the file write, injects Kubernetes pod metadata, and streams the event over the network. Logstash receives the payload, applies parsing filters to structure the JSON fields, and forwards the document to OpenSearch. Finally, OpenSearch commits the record to an index, making it immediately queryable in OpenSearch Dashboards.

Network boundaries between tiers frequently introduce performance bottlenecks. If Logstash experiences high CPU saturation or slow disk I/O, its internal queues fill up. This backpressure flows back to Filebeat, causing it to throttle ingestion and hold pointers locally to prevent data loss. Operators must monitor Logstash queue metrics and Filebeat registry files to detect these stalls early.

Silent data drops represent another critical failure mode during high-throughput events. Unparsed Grok patterns cause Logstash to tag events with `_grokparsefailure` and send them forward, or drop them depending on pipeline rules. Alternatively, OpenSearch mapping conflicts occur when an incoming field type—such as a string—clashes with an existing integer index mapping. OpenSearch rejects these documents, which are often silently discarded if dead-letter queues are misconfigured.

Maintaining pipeline health requires strict operational practices:
* Monitor queue depth and pipeline latency across Filebeat, Logstash, and OpenSearch continuously.
* Validate Logstash Grok patterns against sample payloads in staging environments before rolling out filter updates.
* Enforce strict index template management in OpenSearch to prevent unexpected dynamic mapping changes.
* Set up alerting on rejected index requests and log shipper connection drops.

![Step-by-Step Log Lifecycle and Data Transformation Sequence](/recordings/architectural-overview-end-to-end-workflow-how-kubernetes-filebeat-logstash-and-opensearch-work/end_to_end_log_lifecycle_sequence.svg)
*Sequential data transformation stages of a single container log line as it is captured, enriched, structured, indexed, and visualized.*
