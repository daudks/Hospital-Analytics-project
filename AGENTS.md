# Healthcare Intelligence Platform — Agent Engineering Contract

This repository uses a governed, specification-driven product delivery model. Its purpose is to prevent architecture-first or demo-first implementation from being mistaken for a production business capability.

## Mandatory flow

`GOVERN → GRILL → SPECIFY → TICKET → IMPLEMENT → REVIEW → INDEPENDENTLY VERIFY → HUMAN SIGN-OFF`

## GOVERN — Data-First Authorization

Before implementation, confirm an approved scope authorization exists under `docs/scope/`.

It must establish:
1. Module/capability
2. Business problem
3. Target persona
4. Certified real data source
5. KPI/business definition
6. Expected measurable outcome

Existing code, YAML, routes, feature flags, UI, previous walkthroughs, or historical architecture completion are not authorization. If the gate is incomplete: **STOP**.

Current release context:
- `REL-0001` — Certified Revenue Intelligence
- `CAP-0001` — Revenue Assurance
- `PER-0001` — Finance Manager

## GRILL — Resolve Ambiguity First

Use Matt Pocock's `grill-with-docs` discipline for ambiguous or cross-cutting work. Resolve terminology, assumptions, data meaning, edge cases, scope boundaries, and important decisions before implementation.

Keep stable vocabulary in `CONTEXT.md`. Record architectural decisions in `docs/architecture/adr/`.

## SPECIFY — Specification Is the Source of Truth

Create an approved specification under `docs/specs/` before implementation.

Every spec must define:
- problem and desired outcome
- persona and use cases
- scope and explicit non-goals
- certified data sources and provenance
- business rules
- API/UI/state behaviour
- security and governance constraints
- failure/unavailable states
- objectively testable acceptance criteria
- evidence requirements

Developer prompts and implementation plans must not silently become the specification.

## TICKET — Vertical Slices

Break the specification into small, vertically valuable tickets. Prefer end-to-end tracer bullets crossing the real stack, for example:

`Certified Dataset → EDRE Rule → Rule Result → Investigation → Workspace → Decision → Outcome`

Each ticket references its originating spec, declares dependencies, and defines acceptance/evidence criteria.

## IMPLEMENT — Build Only Authorized Behaviour

Implement only what the approved specification and tickets authorize. Prefer TDD where a stable seam exists. Use tests, type checks, runtime/API checks, browser checks, and real-source reconciliation as appropriate.

Never create fabricated business data to unblock a demo. Never silently expand scope.

## REVIEW — Two Axes

Every material implementation receives:

**Standards review:** design, code quality, tests, maintainability, repository conventions.

**Specification review:** faithful conformance to the approved specification.

An elegant implementation that violates the specification fails review.

## INDEPENDENT VERIFICATION — Evidence Must Be Opened

The implementing agent cannot be the sole verifier of a release-significant claim.

The verifier must inspect cited evidence directly and, where applicable, the running system.

The following are not evidence on their own:
- source file exists
- function exists
- YAML exists
- test file exists
- test was written
- compiler succeeded
- walkthrough says PASS
- sidebar item is hidden

Preferred evidence:
- direct source inspection
- database query
- real API response
- real TriMed report comparison
- executed test output
- dataset manifest/provenance
- independently opened evidence artifact

## HUMAN SIGN-OFF

An agent cannot approve production readiness for itself. Automated PASS authorizes preparation for review, not release. Required human approval must be recorded in the certification artifact.

## Data-First Rules

- Real data availability precedes module implementation.
- Unsupported metrics return an explicit unavailable state; they are never fabricated.
- Mock/demo/synthetic/placeholder/hardcoded/simulated business output is never production evidence unless explicitly a test fixture.
- AI cannot manufacture unavailable numeric KPIs.
- Feature-flag state is not authorization.
- UI invisibility is not API security.
- Previous sprint reports are not evidence of current runtime behaviour.
- A version number or filename is not evidence of substantive change.

## Frozen Architecture

The platform baseline is frozen across:

`EMP → EDP → ERCP → BCL → EOS`

Architectural changes require a formal ADR. Product work should compose existing platform capabilities rather than introduce new infrastructure paradigms.

## Release 1 Operational Lineage

`Certified Data → EDRE Rule → Rule Result → Investigation → Decision → Outcome → Executive KPI`

## Required Traceability

Every material change must be traceable as:

`Scope Authorization → Spec → Ticket → Code → Test → Evidence → Certification`

If the chain cannot be established, the work is not release-ready.
