# Limitations

This document describes the main limitations of the sanitized PoC.

## Local PoC scope

The project was built as a local PoC to explore architecture, data flow, and interoperability thinking in a controlled environment.

It can show that an idea is technically possible, but it does not prove readiness for real users, real patient data, or operational healthcare infrastructure.

## Simulated environment

The EHR environment in this showcase is simulated. This made the project safer and more realistic for a bachelor thesis, because the work could be tested without depending on live clinical systems.

The limitation is that a simulated environment cannot represent all the legal, organizational, operational and technical complexity of a real healthcare setting.

## Synthetic data

The project used synthetic data only. This was necessary and appropriate for the scope, but it also limits what the PoC can prove.

Synthetic data can test structure and flow, but it cannot fully capture the complexity, inconsistency and sensitivity of real clinical information.

## Security and governance

The PoC treated security and privacy as important architectural concerns, but it did not attempt a complete production security model.

A real deployment would require stronger security controls, monitoring, governance, and formal risk assessment.

## Standards depth

The project was framed around healthcare interoperability standards and a FHIR/openEHR-based architecture. In this public showcase, those standards are described only at a conceptual level.

Exact contracts, mappings, templates, profiles, queries and implementation-specific decisions are intentionally excluded.

## Scope takeaway

This PoC is best read as an architectural learning project, not as a deployable integration plan. Its value is in showing how an integration boundary, synthetic data, and standards-based thinking can be explored safely in a controlled setting.
