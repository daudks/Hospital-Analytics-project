# Agent Engineering Contract

This repository uses a governed, specification-driven development workflow.

## Mandatory delivery flow

`Govern → Grill → Specify → Ticket → Implement → Review → Independently Verify → Sign Off`

### 1. Govern
Before implementation, confirm the requested module has an approved scope authorization artifact under `docs/scope/`.

The authorization must identify:
- module/capability
- business problem
- target persona
- certified data source
- KPI definition
- expected business outcome

If any item is missing, **STOP**. Do not infer authorization from existing code, routes, YAML, UI components, feature flags, or previous walkthroughs.

### 2. Grill
For ambiguous or cross-cutting work, use the Matt Pocock `grill-with-docs` discipline to resolve terminology, assumptions, constraints, and decisions before implementation.

Recommended external skill source: `mattpocock/skills`.

### 3. Specify
Create an approved feature specification under `docs/specs/` before implementation. The spec is the authoritative statement of intended behaviour.

A spec must contain:
- problem and desired outcome
- scope and explicit non-goals
- user stories/use cases
- inputs and outputs
- data sources and provenance requirements
- business rules
- API/UI/state behaviour where applicable
- acceptance criteria
- evidence requirements
- security/governance constraints

### 4. Ticket
Break the specification into small, vertically valuable tickets. Each ticket must reference its originating spec and state blockers/dependencies.

### 5. Implement
Implementation must follow the approved spec and tickets. Prefer TDD and small feedback loops. Do not silently expand scope.

### 6. Review
Every implementation must receive a two-axis review:
- **Standards:** engineering quality, architecture, tests, maintainability.
- **Spec:** faithful conformance to the approved specification.

### 7. Independent verification
The implementing agent may not be the sole verifier of evidence. Verification must inspect real artifacts and, where required, the running system.

Claims such as "implemented", "generated", "PASS", or "complete" are not evidence by themselves.

### 8. Sign-off
A release/capability cannot be declared ready solely by an agent. Required human approval must be recorded in the relevant certification artifact.

## Data-first rules

- Real data availability precedes module implementation.
- A mock, placeholder, hardcoded dictionary, synthetic KPI, or simulated success is never treated as production evidence unless explicitly declared as a test fixture.
- Unsupported metrics must return an explicit unavailable state rather than an invented value.
- Existing code does not constitute authorization.
- Existing feature flags do not constitute authorization.
- A previous sprint report does not constitute evidence of current runtime behaviour.

## Frozen architecture

Changes to frozen platform infrastructure require the repository's formal ADR process. Do not bypass the architecture governance layer by modifying frozen infrastructure as part of ordinary product work.

## Required traceability

Every substantive change should be traceable:

`Scope Authorization → Spec → Ticket → Code → Test → Evidence → Certification`

If this chain cannot be established, the work is not release-ready.
