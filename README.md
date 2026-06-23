# Neuro Core

## Persistent Context and Cognitive Ingestion System

Neuro Core is a modular research system designed to provide operational memory
and structured context for language models and agent workflows.

It captures communication events, preserves an append-only source history,
normalizes records into operational storage and constructs contextual views for
local inference and inspection.

The source repository, credentials and captured communication data remain private.
This repository documents the architecture and verified system boundaries.

## Core capabilities

- real-time event ingestion from the Discord Gateway
- append-only NDJSON event logging
- replayable and deterministic event reprocessing
- parsing, normalization and relational synchronization
- SQLite operational memory
- contextual window construction for inference
- model-agnostic bridge for local LLM runtimes
- Flask interface for inspection and interaction
- runtime monitoring and cognitive introspection

## Architecture

```mermaid
flowchart LR
    SOURCE[Discord Event Source] --> COLLECTOR[Collector]
    COLLECTOR --> EVENTS[Append-Only NDJSON]
    EVENTS --> PARSER[Parser and Normalizer]
    PARSER --> MEMORY[(SQLite Operational Memory)]
    MEMORY --> CONTEXT[Context Builder]
    CONTEXT --> BRIDGE[LLM Bridge]
    BRIDGE --> LOCAL[Local LLM Runtime]
    MEMORY --> WEB[Flask WebUI]
    BRIDGE --> WEB
    COLLECTOR --> MONITOR[Runtime Monitoring]
    MEMORY --> MONITOR
    BRIDGE --> MONITOR
    MONITOR --> IIS[Cognitive Introspection Layer]
    IIS --> WEB
```

## Layer responsibilities

- **Collector:** captures events without making inference decisions
- **Event stream:** preserves chronological source records for replay
- **Parser:** converts heterogeneous events into normalized records
- **Operational memory:** supports structured retrieval and temporal analysis
- **Context builder:** selects and assembles inference-ready context
- **LLM bridge:** isolates model-specific integration from the memory pipeline
- **Monitoring:** exposes runtime health and execution signals
- **Introspection:** produces bounded interpretations without controlling runtime

## Engineering principles

- append-first and replayable data flow
- separation of raw history from normalized operational state
- deterministic transformations where practical
- modular boundaries between ingestion, memory, context and inference
- local-first model integration
- explicit distinction between interpretation and authority
- inspectable runtime behaviour

## Current verified phase

Phase 10.3 completed semantic stabilization of the Cognitive Introspection Layer.

- explanations use proportional language instead of diagnostic assertions
- confidence values are deterministic, bounded and rounded
- stale cadence and partial telemetry reduce interpretative confidence
- dominant signals use a stable ordering
- introspection has no scheduling, execution or policy authority
- introspection produces no runtime side effects

## Development approach

Neuro Core is developed through AI-assisted software engineering.

My responsibilities include system direction, data-flow design, authority
boundaries, requirements, agent coordination, review of semantic behaviour and
approval of stable Git checkpoints. AI agents implement scoped changes while
architectural authority and acceptance decisions remain human-controlled.

## Technology

Python, Flask, SQLite, NDJSON event streams, Discord Gateway integration, local
LLM runtimes, Git and Linux.

## Current boundaries

Neuro Core is a research-grade experimental system, not a production monitoring
service or autonomous decision engine. The introspection layer is descriptive
only. Captured datasets, credentials, prompts, memory records and deployment
configuration are intentionally excluded from this showcase.

## Source availability

The production source code and all operational data remain private. Sanitized
screenshots and additional architecture notes may be published separately.
