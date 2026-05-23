# Standards in the PoC

This document explains how healthcare interoperability standards informed design choices in the PoC.

In this showcase, I keep this high-level. Details are kept generic; see the publication boundary.

## Why standards mattered

The main challenge in the project was not only moving data. The data also had to keep meaning outside the system where it was first created.

That is where healthcare standards became useful. They gave me a way to think about structure, meaning, and exchange between systems instead of treating integration as a normal API connection.

## FHIR and openEHR at a high level

The PoC was framed around a FHIR/openEHR-based architecture.

In simple terms, FHIR was useful for thinking about exchange between systems and APIs. openEHR was useful for thinking about structured clinical information and how clinical meaning can be preserved over time.

In the actual project, this helped separate two questions:

1. How should information move between systems?
2. How should clinical information be represented once it enters the simulated EHR environment?

## What I learned from using standards

Using standards changed my design thinking early in the project. Instead of only asking how to move data, I had to ask how information should keep meaning across system boundaries.

I also learned that standards do not replace architecture judgment. They are most useful when responsibilities, boundary behavior, and validation intent are clear.

## Role of the integration boundary

The integration boundary was important because it kept healthcare interoperability concerns away from source and consumer applications.

Instead of making every application understand simulated EHR details, the boundary handled exchange in one controlled place.

## Synthetic data

Synthetic data was important because the project explored a sensitive domain.

It made it possible to test ideas around flow and structure without using real patient information.
