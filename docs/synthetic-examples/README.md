# Synthetic Examples

This folder is reserved for public-safe synthetic examples.

At this stage, the repository does not include detailed example payloads. That is intentional. In an interoperability project, even example structures can start to look like real API contracts or implementation details if they become too specific.

## Example policy

Any example added here should be written from scratch and kept generic.

Examples may describe:

- a synthetic source event at a conceptual level
- a synthetic clinical context response at a conceptual level
- generic validation or error scenarios
- clearly fake identifiers and timestamps

Examples must not include:

- real or realistic patient data
- private implementation details
- exact API routes
- exact DTOs or field names from the private project
- mappings, templates, profiles or query logic
- partner-specific terminology
- internal system names or URLs

## Why this matters

Synthetic examples should explain ideas, not mirror private implementation structure. Keeping them generic protects the publication boundary while still making the architecture understandable.
