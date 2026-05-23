# Conceptual Pull Flow

This document describes the outbound flow at a high level. It is part of a sanitized public showcase and intentionally excludes implementation-specific details such as source code, API routes, DTOs, mappings, templates, profiles, private infrastructure details and partner-specific information.

## Purpose

The pull flow represents how a generic consumer application can request selected synthetic clinical context through an integration boundary.

The goal of the flow is to show how clinical context can be retrieved from a simulated EHR environment without tightly coupling the consumer application to the internal structure of that environment.

## Flow overview

At a conceptual level, the flow consists of four steps:

1. A generic consumer application requests selected synthetic clinical context.
2. The request is handled through the integration boundary.
3. The integration boundary retrieves and prepares the relevant context from the simulated EHR environment.
4. The selected context is returned to the consumer in a standards-oriented form.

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

The consumer application represents a system that needs selected synthetic clinical context to support its own workflow.

In this showcase, the consumer is kept generic. It does not need direct knowledge of how the simulated EHR environment stores, structures or retrieves information.

## Role of the integration boundary

The integration boundary keeps retrieval logic separate from the consumer application.

Its role is to receive the request, coordinate retrieval from the simulated EHR environment, and prepare the selected context for standards-oriented exchange. This helps avoid direct dependency between the consumer and the internal representation used by the simulated EHR environment.

## Role of the simulated EHR environment

The simulated EHR environment represents the source of synthetic clinical context in the pull flow.

Using a simulated environment makes it possible to explore retrieval behavior without using real patient data or depending on operational healthcare systems.

## Why this flow matters

The pull flow shows how an integration boundary can support controlled access to selected clinical context.

Instead of exposing the consumer application directly to the internal structure of the simulated EHR environment, the boundary provides a clearer place for retrieval, preparation and validation concerns.

This makes the architecture easier to reason about and helps keep the consumer application independent from healthcare-specific implementation details.
