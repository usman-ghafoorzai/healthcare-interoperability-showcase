# Conceptual Push Flow

This document describes the inbound flow at a high level. It is part of a sanitized public showcase and intentionally excludes implementation-specific details such as source code, API routes, DTOs, mappings, templates, profiles, private infrastructure details and partner-specific information.

## Purpose

The push flow represents how a generic source application can submit a synthetic event through an integration boundary so that it can be represented as structured clinical context in a simulated EHR environment.

The goal of the flow is not to describe a production integration, but to show how an integration boundary can separate application-specific event data from healthcare interoperability concerns.

## Flow overview

At a conceptual level, the flow consists of four steps:

1. A generic source application creates a synthetic event.
2. The event is submitted to an integration boundary.
3. The integration boundary validates and prepares the event for standards-aligned exchange.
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

The source application represents a system that produces synthetic event data. In this showcase, the source application is kept generic on purpose. It does not need direct knowledge of how the simulated EHR environment structures or stores information.

This separation keeps the source application focused on its own domain while allowing the integration boundary to handle interoperability concerns.

## Role of the integration boundary

The integration boundary is the central part of the push flow. Its role is to receive the synthetic event, check that it is suitable for exchange, and prepare it for a standards-oriented representation.

In a real healthcare integration, this type of boundary would need strong validation, authentication, authorization, audit logging and operational monitoring. In this showcase, those concerns are discussed only at a conceptual level.

## Role of the simulated EHR environment

The simulated EHR environment represents where synthetic clinical context is stored in the proof-of-concept.

Using a simulated environment makes it possible to explore the structure and behavior of the flow without using real patient data or depending on production healthcare infrastructure.

## Why this flow matters

The push flow shows why an integration boundary can be useful. Instead of letting the source application communicate directly with a clinical system, the boundary provides a controlled place for validation, transformation intent and standards-oriented exchange.

This makes the architecture easier to reason about and reduces coupling between systems.
