# Conceptual Push Flow

This document describes the inbound flow in high-level terms. Details are kept generic; see the publication boundary.

## Purpose

The push flow shows how a generic source application can submit a synthetic event through an integration boundary so it can be represented as structured clinical context in a simulated EHR environment.

The goal is to show separation of responsibilities, not to describe a production integration.

## Flow overview

In this showcase, the flow has four steps:

1. A generic source application creates a synthetic event.
2. The event is submitted to an integration boundary.
3. The integration boundary validates and prepares the event for standards-based exchange.
4. The simulated EHR environment represents the event as synthetic clinical context.

```mermaid
sequenceDiagram
    participant Source as Generic Source Application
    participant Boundary as Integration Boundary
    participant EHR as Simulated EHR Environment

    Source->>Boundary: Submit synthetic event
    Boundary->>Boundary: Validate and prepare event
    Boundary->>EHR: Store as synthetic clinical context
    EHR-->>Boundary: Confirm conceptual storage
    Boundary-->>Source: Return generic result
```

## Role of the source application

The source application represents a system that produces synthetic event data. In this showcase, it stays generic and does not need direct knowledge of how the simulated EHR environment stores information.

This keeps the source focused on its own domain while the boundary handles exchange concerns.

## Role of the integration boundary

The integration boundary receives the synthetic event, checks that it is suitable for exchange, and prepares it for standards-based representation.

In a real healthcare integration, this boundary would need stronger security and operational controls. Here, those concerns are discussed only in principle.

## Role of the simulated EHR environment

The simulated EHR environment represents where synthetic clinical context is stored in this showcase.

Using a simulated environment supports flow exploration without real patient data or operational healthcare infrastructure.

## Why this flow matters

The push flow shows why a boundary is useful on inbound exchange. It keeps the source focused on its own responsibility and gives one place for exchange preparation and control.

This made integration decisions clearer and reduced tight dependencies between systems.
