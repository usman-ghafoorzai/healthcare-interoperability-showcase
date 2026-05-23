# Standards in the PoC

This document explains how healthcare interoperability standards were used as part of the thinking behind the PoC.

It is intentionally high-level. The public showcase does not include exact mappings, templates, profiles, queries, endpoint contracts or implementation-specific details.

## Why standards mattered

The main challenge in the project was not only to move data from one place to another. The data also had to be represented in a way that made sense outside the system where it was first created.

That is where healthcare standards became useful. They gave the project a way to think about structure, meaning and exchange between systems, instead of treating the integration as just a normal API connection.

## FHIR and openEHR at a high level

The PoC was framed around a FHIR/openEHR-based architecture.

In simple terms, FHIR was useful for thinking about exchange between systems and APIs. openEHR was useful for thinking about structured clinical information and how clinical meaning can be preserved over time.

In the actual project, this helped separate two questions:

1. How should information move between systems?
2. How should clinical information be represented once it enters the simulated EHR environment?

## What I learned from using standards

One thing I learned is that standards are not just something added at the end of a project. They influence the architecture quite early, because they affect how data should be shaped, validated and understood.

I also learned that using standards does not automatically make an integration good. The system still needs clear boundaries, good validation, understandable data flow, and careful decisions about what each component should be responsible for.

The most useful part was that the standards gave the PoC a common language. Instead of inventing a completely custom model for everything, the project could be discussed in terms that are closer to how healthcare interoperability is usually approached.

## Role of the integration boundary

The integration boundary was important because it kept healthcare interoperability concerns away from the source and consumer applications.

Instead of making every application understand the details of the simulated EHR environment, the boundary acted as the place where data exchange could be handled in a more controlled way.

At a conceptual level, this made the architecture easier to understand:

- the source application produces synthetic context
- the integration boundary prepares the exchange
- the simulated EHR environment represents structured clinical context
- the consumer application requests selected context through the same boundary

## Synthetic data

Synthetic data was important because the project explored a sensitive domain.

Using synthetic data made it possible to test ideas around data flow and structure without using real patient information. It also made the proof-of-concept easier to reason about as a local, simulated environment rather than something close to production.