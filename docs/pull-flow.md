# Conceptual Pull Flow

This document describes the outbound flow in high-level terms. Details are kept generic; see the publication boundary.

## Purpose

The pull flow shows how a generic consumer application can request selected synthetic clinical context through an integration boundary.

The goal is to show retrieval from a simulated EHR environment without tightly coupling the consumer to internal structure.

## Flow overview

In this showcase, the flow has four steps:

1. A generic consumer application requests selected synthetic clinical context.
2. The request is handled through the integration boundary.
3. The integration boundary retrieves and prepares the relevant context from the simulated EHR environment.
4. The selected context is returned to the consumer in a standards-based form.

```mermaid
sequenceDiagram
    participant Consumer as Generic Consumer Application
    participant Boundary as Integration Boundary
    participant EHR as Simulated EHR Environment

    Consumer->>Boundary: Request selected synthetic context
    Boundary->>EHR: Retrieve relevant context
    EHR-->>Boundary: Return synthetic clinical context
    Boundary->>Boundary: Prepare context for exchange
    Boundary-->>Consumer: Return selected context
```

## Role of the consumer application

The consumer application represents a system that needs selected synthetic clinical context.

In this showcase, the consumer stays generic and does not need direct knowledge of how the simulated EHR environment stores or retrieves information.

## Role of the integration boundary

The integration boundary keeps retrieval logic separate from the consumer application.

Its role is to receive the request, coordinate retrieval from the simulated EHR environment, and prepare selected context for standards-based exchange. This avoids direct dependency between the consumer and internal representation.

## Role of the simulated EHR environment

The simulated EHR environment represents the source of synthetic clinical context in the pull flow.

Using a simulated environment supports retrieval exploration without real patient data or operational healthcare systems.

## Why this flow matters

The pull flow shows how a boundary can support controlled retrieval without coupling the consumer to internal EHR structure.

Keeping retrieval and preparation in one layer keeps the outbound path clear and helps the consumer remain independent.
