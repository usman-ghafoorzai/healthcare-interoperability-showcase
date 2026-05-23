# Architecture Overview

This document describes the architecture at a conceptual level. It is part of a sanitized public showcase and does not include source code, exact contracts, mappings, templates, profiles, private infrastructure details or partner-specific implementation details.

## Integration boundary

The proof-of-concept uses an integration boundary to keep connected systems loosely coupled.

In healthcare interoperability work, this kind of boundary helps separate application-specific behavior from standards-oriented exchange concerns. Instead of making every connected application responsible for healthcare-specific representation and exchange logic, the boundary gives that responsibility a clearer place in the architecture.

This makes the system easier to reason about, especially when the connected systems have different data models, responsibilities and assumptions.

## Source application

A generic source application represents a system that produces synthetic events or context.

Its role is to submit information to the integration boundary without needing direct knowledge of how the simulated EHR environment stores or represents that information.

## Consumer application

A generic consumer application represents a system that needs selected synthetic clinical context.

Its role is to request context through the same integration boundary, so retrieval remains conceptually consistent even when source and consumer systems have different internal structures.

## Simulated EHR environment

The simulated EHR environment represents where synthetic clinical context is stored and made available in the proof-of-concept.

Using a simulated environment made it possible to explore interoperability ideas without depending on live clinical systems or real patient data.

## Reducing coupling

The integration boundary reduces coupling by keeping responsibilities separate:

- the source application produces synthetic events or context
- the integration boundary handles standards-oriented exchange concerns
- the simulated EHR environment represents the clinical context store
- the consumer application requests selected context through the boundary

This separation makes changes easier to reason about and avoids embedding interoperability concerns directly into every connected application.

## Standards-oriented thinking

The proof-of-concept was framed around healthcare interoperability standards and a FHIR/openEHR-based architecture.

At a high level, this helped structure the thinking around representation, semantics and exchange across system boundaries. In this public showcase, standards alignment is described conceptually only. Exact mappings, templates, profiles, queries and implementation-specific details are intentionally excluded.

## Synthetic data and local simulation

Synthetic data and a local simulated test environment were used to explore architecture decisions safely.

This made it possible to test data flow, boundary behavior and integration assumptions without exposing real patient information or relying on production infrastructure.

