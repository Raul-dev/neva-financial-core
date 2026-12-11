# NevaCore

### High-Performance Investment Accounting & Financial Operations Platform

**Precision in accounting. Performance by design.**

*The financial engine of the NEVA ecosystem.*

![C#](https://img.shields.io/badge/Language-C%23-512BD4?style=flat-square)
![.NET](https://img.shields.io/badge/Framework-.NET-512BD4?style=flat-square)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/Messaging-RabbitMQ-FF6600?style=flat-square)
![Kafka](https://img.shields.io/badge/Streaming-Apache%20Kafka-231F20?style=flat-square)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active%20Development-2EA44F?style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary-102B46?style=flat-square)

---
> **Development Status:** Pre-release.
> Initial public preview: v0.1.0-preview.
> Database schemas, deployment packages and container
> images will be published after acceptance testing.

## Overview

NevaCore is a high-performance, modular, event-driven financial platform designed for institutional investment accounting, portfolio operations, securities reference data management, and deterministic tax-lot processing.

Engineered for high-throughput environments, NevaCore is designed to handle **millions of daily transactions** with deterministic precision—targeting the demanding operational requirements of tier-one multi-strategy hedge funds, quantitative firms, and market makers such as **Citadel**, **Millennium Management**, **Two Sigma**, **D. E. Shaw**, **Jane Street**, and **Renaissance Technologies**.

The platform combines distributed in-memory financial computation, centralized reference data management, durable SQL persistence, and reusable enterprise service infrastructure.

Its architecture is built around a fundamental principle:

> **Centralized data ownership. Distributed computation. Deterministic financial results.**

NevaCore is designed for organizations that require financial correctness, operational resilience, horizontal scalability, data sovereignty, and complete control over their deployment infrastructure.

*The organizations referenced above illustrate the intended class of operating environments. No affiliation, endorsement, customer relationship, or verified compliance with their internal standards is implied. Performance targets are subject to reproducible benchmark validation.*

---

## Architecture at a Glance

```mermaid
flowchart TB
    EXT["External Financial Systems<br/>Brokers · Trading Platforms · FIX · Accounting Systems"]

    EXT --> LAND["Landing ODS<br/>Ingestion and Normalization"]

    LAND --> BUS["RabbitMQ / Apache Kafka"]

    BUS --> SM["SecurityManager"]
    BUS --> TM["TaxLotManager"]

    TM <-->|"Instrument Resolution / Cache Miss"| SM

    SM --> SDB[("Security Master ODS")]
    TM --> PDB[("Portfolio Accounting ODS")]

    SM --- SDK["Financial.InstrumentIdentity SDK"]
    TM --- SDK

    SM --- INFRA["mq_ms Service Infrastructure"]
    TM --- INFRA
    LAND --- INFRA

    INFRA --- WORKERS["MQ · IMP · EXP · SVC · Publishers"]

    SDB -.-> DWH["NevaDWH / Analytics"]
    PDB -.-> DWH
```

*Target architecture. Components are developed and released through explicit implementation and acceptance gates.*

---

## Architectural Pillars

| Principle | Description |
|---|---|
| RAM-first | Financial computation performed in memory whenever practical |
| SQL-backed | Durable, transactional and auditable financial state |
| Event-driven | Message-driven processing and event-based orchestration |
| Deterministic | Reproducible financial calculations and historical replay |
| Horizontally scalable | Distributed processing with controlled ownership |
| Reference-data driven | Centralized instrument identity with distributed local caches |
| Metadata-driven | Configurable data ingestion, transformation and routing |
| Self-hosted | Customer-controlled infrastructure and financial data |
| Independently verified | C# financial engines validated against SQL reference implementations |

---

## Core Components

| Component | Responsibility |
|---|---|
| **TaxLotManager** | Portfolio positions, tax lots, cost basis and PnL |
| **SecurityManager** | Centralized securities reference data and instrument identity |
| **Financial.InstrumentIdentity** | Shared financial contracts and instrument resolution |
| **mq_ms** | Universal C# service and messaging infrastructure |
| **Landing ODS** | External data ingestion and normalization |
| **Portfolio ODS** | Authoritative portfolio and accounting state |
| **Security ODS** | Authoritative securities master data |

Each specialized service extends a common infrastructure while maintaining explicit ownership of its financial domain and persistent state.

---

## TaxLotManager

### RAM-First Financial Computation Engine

TaxLotManager is the portfolio accounting and financial computation engine of NevaCore.

Its architecture is designed to support:

- Incremental position accounting.
- FIFO, LIFO and HIFO tax-lot matching.
- Realized and unrealized PnL.
- Cost basis calculations.
- Partial lot consumption.
- Historical trade corrections.
- Deterministic position rebuilding.
- In-memory position and tax-lot registries.
- Microbatch financial processing.
- Atomic SQL persistence.
- Idempotent message processing.
- Partition-based position ownership.
- Controlled horizontal scaling.
- Crash recovery and deterministic replay.

### Financial Processing Pipeline

```mermaid
flowchart LR
    MQ["Durable Messages"]
    CAN["Canonicalization"]
    RAM["RAM Financial Engine"]
    BATCH["SQL Microbatch"]
    DB[("Atomic SQL Commit")]
    ACK["Message ACK"]

    MQ --> CAN --> RAM --> BATCH --> DB --> ACK
```

The authoritative financial state is committed before acknowledging the corresponding input messages.

The RAM-first processing architecture avoids unnecessary per-transaction database operations and eliminates the need for permanent intermediate SQL trade buffers in the new processing path.

### Independent Financial Verification

NevaCore retains independent SQL reference implementations to validate the results of the high-performance C# financial engine.

```mermaid
flowchart TD
    DATA["Canonical Financial Dataset"]

    DATA --> CS["C# RAM-first Engine"]
    DATA --> SQL["SQL Reference Engine"]

    CS --> R1["Financial Results"]
    SQL --> R2["Reference Results"]

    R1 --> TEST["Automated Parity Validation"]
    R2 --> TEST

    TEST --> GATE["Financial Correctness Gate"]
```

The objective is not simply to calculate faster, but to demonstrate that optimized financial calculations remain correct and reproducible.

---

## SecurityManager

### Centralized Securities Master Data

SecurityManager provides a canonical identity layer for financial instruments across the platform.

The architecture is designed to support:

- Global security identifiers.
- Multiple external identification systems.
- Instruments without ISIN.
- Securities and exchange listings.
- Source-specific instrument mappings.
- Historical identifier changes.
- Bitemporal reference data.
- Configurable resolution policies.
- Identity conflict detection.
- Versioned reference data.
- Reliable snapshot and incremental distribution.
- Durable pending resolution for unresolved instruments.

Supported and targeted identification systems include ISIN, CUSIP, SEDOL, FIGI, exchange-specific identifiers, and proprietary source identifiers.

No single external identifier is assumed to provide universal financial instrument coverage.

### Hybrid Instrument Resolution

```mermaid
flowchart TD
    REF["Incoming Instrument Reference"]

    REF --> L0["L0 - Batch Dictionary"]

    L0 -->|Hit| RES["Resolved Instrument"]
    L0 -->|Miss| L1["L1 - Local RAM Registry"]

    L1 -->|Hit| RES
    L1 -->|Miss| L2["L2 - SecurityManager RAM Registry"]

    L2 -->|Hit| RES
    L2 -->|Miss| L3[("L3 - Security Master SQL Resolver")]

    L3 -->|Resolved| RES
    L3 -->|Unresolved| PENDING["Durable Pending Resolution"]
```

Known instruments are resolved locally without per-transaction network or database lookup calls when valid reference data is available.

SecurityManager is contacted only when the consuming service lacks the information required for reliable resolution.

This architecture combines centralized reference data ownership with distributed, low-latency financial processing.

---

## Universal Service Infrastructure

### mq_ms

NevaCore is built on reusable C# infrastructure developed within the NEVA ecosystem.

Rather than repeatedly implementing messaging, database integration, service orchestration, authentication, and connection management, specialized financial services extend a standardized service foundation.

| Component | Responsibility |
|---|---|
| MQ | Message ingestion and processing |
| IMP | Structured data and file imports |
| EXP | Data exports, snapshots and integration feeds |
| SVC | Background and event-driven services |
| Named Publishers | Configurable outbound messaging channels |
| IQueueChannel | Shared RabbitMQ and Kafka transport contract |
| REST API | Synchronous service integration |

### Standardized ODS Architecture

```mermaid
flowchart TB
    HOST["Specialized Domain Service"]

    HOST --> MQ["MQ Worker"]
    HOST --> IMP["IMP Worker"]
    HOST --> EXP["EXP Worker"]
    HOST --> SVC["SVC Worker"]
    HOST --> PUB["Named Publishers"]

    MQ --> DB[("Domain ODS Database")]
    IMP --> DB
    DB --> EXP
    SVC <--> DB

    PUB --> BUS["RabbitMQ / Kafka"]

    DB --> SCHEMA["Standardized Infrastructure Schemas<br/>mq · imp · exp · svc"]
    DB --> DOMAIN["Domain-Specific Financial Schemas"]
```

The same infrastructure can be reused across financial services, data integration systems, and enterprise data warehouse applications.

---

## Event-Driven Architecture

NevaCore is designed to minimize unnecessary database polling through event-driven execution.

The architecture combines:

- RabbitMQ and Apache Kafka.
- SQL Server Service Broker.
- Transactional event notifications.
- Named outbound publishers.
- Publisher confirmations.
- Transactional outbox patterns.
- Versioned reference data distribution.
- Durable retry and recovery mechanisms.

Database polling is reserved for controlled recovery and operational scenarios where event-driven execution is insufficient.

Business-specific processing remains inside the corresponding domain service rather than being embedded in the generic messaging infrastructure.

---

## Financial Correctness & Reliability

Financial correctness is a primary architectural requirement, not a secondary performance metric.

The platform is designed around:

- Atomic financial state transitions.
- Stable transaction and event identities.
- Idempotent processing.
- Durable persistence before acknowledgement.
- Deterministic lot matching.
- Controlled concurrent ownership.
- Dependency-level version fencing.
- Historical replay.
- Reference data consistency.
- Transactional publication of reference data changes.
- Explicit recovery and reconciliation procedures.

NevaCore does not assume broker-level exactly-once delivery.

Instead, financial correctness is achieved through explicit application-level persistence, acknowledgement, idempotency, and recovery contracts.

---

## Performance Engineering

NevaCore targets demanding institutional financial processing workloads, including environments with millions of daily transactions.

Performance engineering focuses on measurable operational characteristics:

| Metric | Measurement objective |
|---|---|
| Transaction throughput | Sustained and peak transactions per second |
| Processing latency | P50, P95 and P99 |
| Daily processing capacity | End-to-end financial transaction volume |
| Memory efficiency | RAM consumption per position, instrument and tax lot |
| SQL efficiency | Database round trips and write amplification |
| Scalability | Throughput across partitions and service replicas |
| Recovery | Restart and state reconstruction time |
| Financial correctness | C# and SQL calculation parity |
| Reference data efficiency | Local cache hit rate and remote resolution frequency |

Performance results will be published following reproducible benchmark and acceptance testing.

No unverified throughput, latency, or production capacity claims are made.

---

## Institutional Standards & Interoperability

NevaCore is designed with institutional financial systems and industry standards in mind.

| Standard / System | Integration objective |
|---|---|
| FIX Protocol | Trading messages and instrument semantics |
| FINOS Common Domain Model | Financial domain modelling reference |
| ISO 6166 / ISIN | International securities identification |
| FIGI / CUSIP / SEDOL | Alternative instrument identification |
| SS&C Advent Geneva | Institutional accounting integration target |
| REST / gRPC | Service interoperability |
| RabbitMQ / Kafka | Event-driven financial integration |

FIX alignment, CDM compatibility research, and Geneva integration are architectural directions, not claims of formal certification or completed interoperability.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Financial services | C# / .NET |
| Persistent storage | Microsoft SQL Server |
| Database development | SQL Database Projects / DACPAC |
| Event orchestration | SQL Server Service Broker |
| Messaging | RabbitMQ |
| Event streaming | Apache Kafka |
| Service integration | REST / gRPC |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Deployment automation | PowerShell |
| Verification | Automated C# tests and SQL UTS |

---

## Deployment

### Your Infrastructure. Your Data. Your Control.

NevaCore is designed as a self-hosted enterprise financial platform.

Target deployment environments include:

- Docker Compose.
- Kubernetes.
- On-premises infrastructure.
- Private cloud environments.
- Customer-controlled enterprise data centers.

```mermaid
flowchart TB
    subgraph CUSTOMER["Customer-Controlled Infrastructure"]
        LB["API / Integration Layer"]

        LB --> SM["SecurityManager"]
        LB --> TM["TaxLotManager"]

        SM <--> MQ["RabbitMQ / Kafka"]
        TM <--> MQ

        SM --> SEC[("Security ODS")]
        TM --> PORT[("Portfolio ODS")]

        MQ --- LAND[("Landing ODS")]
    end

    EXT["External Financial Systems"] --> LB
```

Core financial processing is designed to run without requiring an external NEVA-hosted SaaS service.

Financial data, transaction history, reference data, and accounting state remain under customer control, subject to the deployment configuration.

### Getting Started

Deployment packages are planned to include:

- SQL database definitions.
- Database initialization scripts.
- Prebuilt Neva
