# Specification-Driven Development Workflow

**Status:** Proposed operating standard
**Applies to:** All new capabilities, material changes, and bug fixes that affect governed business behaviour.

This repository combines the enterprise governance controls already established for the Healthcare Intelligence Platform with the small, composable engineering skills described by Matt Pocock's `mattpocock/skills` repository.

## 1. Operating model

```text
GOVERN
  ↓
GRILL
  ↓
SPECIFY
  ↓
TICKET
  ↓
IMPLEMENT
  ↓
REVIEW
  ↓
INDEPENDENT VERIFICATION
  ↓
HUMAN SIGN-OFF
```

The external skills are an execution aid. They do not replace the Platform Constitution, Data-First Directive, scope authorization, certification, or human approval requirements.

## 2. Stage contracts

### Govern

Required artifact:

`docs/scope/<module>_authorization.md`

The artifact must contain the six mandatory gate items:

1. Module/capability
2. Business problem
3. Persona
4. Certified data source
5. KPI definition
6. Expected outcome

Each item must name its evidence source. Implementation may not begin until the authorization has been independently reviewed.

Approval is provisional. If certified-data-source verification fails during implementation, authorization is revoked and the module returns to `DEFER / JUSTIFY` until resolved.

### Grill

Use `grill-with-docs` for ambiguous or cross-cutting work. Resolve terminology, assumptions, constraints, edge cases, and decisions. Record stable vocabulary in `CONTEXT.md` and significant architectural decisions as ADRs.

### Specify

Create `docs/specs/<SPEC-ID>_<name>.md`.

The specification is the authoritative statement of intended behaviour. It must define scope, non-goals, user stories, data contracts, business rules, acceptance criteria, evidence requirements, and security/governance constraints.

### Ticket

Use `to-tickets` thinking: prefer small vertical tracer bullets that produce end-to-end value. Every ticket references the originating spec and declares blockers.

### Implement

Implement only against the approved spec/tickets. Use TDD where a stable test seam exists. Keep feedback loops short: tests, type checks, runtime checks, and browser/API checks as applicable.

### Review

Use a two-axis review:

- **Standards:** design, code quality, tests, maintainability, repository conventions.
- **Spec:** whether the implementation actually satisfies the approved requirement.

A technically elegant implementation that violates the spec fails review.

### Independent verification

For release-significant claims, the verifier must inspect cited evidence directly. At least one independent artifact check is required for each newly worked/reverified gate. The implementing agent cannot self-certify its own evidence.

Spot-check selection should rotate and should not always be predictable in advance.

### Human sign-off

A passing automated matrix authorizes preparation for review; it does not authorize the next release. The named human reviewer must record explicit sign-off in the certification artifact.

## 3. Evidence standard

The following do not constitute evidence on their own:

- a source file exists
- a function exists
- a YAML record exists
- a test file exists
- a test was written
- a compiler completed without errors
- a walkthrough says PASS
- a UI element is hidden

Preferred evidence includes:

- direct source-file inspection
- direct database query
- real API response
- real source report comparison
- executed test output
- cryptographic provenance/manifest
- independently opened evidence artifact

## 4. Mock-data rule

Keyword searches are insufficient to clear mocks. Operational services must be inspected for literal return objects, unused inputs, fixed outputs, synthetic numbers, and fallbacks that do not derive from real inputs.

A metric with no certified source must return an explicit unavailable state.

## 5. EOS rule

EOS is not blanket-approved merely because its shell exists. Every KPI displayed by EOS must independently satisfy the same data-first gate and provenance requirements.

## 6. Scope protection

Work classified as CUT, DEFER, or LEGACY SHELL must not be silently resurrected. Any request to reactivate it must pass the same governance gate and receive explicit disclosure in the relevant plan/report.

## 7. Recommended Matt Pocock skill mapping

| Stage | Skill |
|---|---|
| Ask which flow fits | `ask-matt` |
| Resolve ambiguity/domain language | `grill-with-docs` |
| Produce specification | `to-spec` |
| Produce vertical tickets | `to-tickets` |
| Implement | `implement` |
| Debug hard failures | `diagnosing-bugs` |
| Research primary sources | `research` |
| Test-driven work | `tdd` |
| Architecture review | `codebase-design` / `improve-codebase-architecture` |
| Final code review | `code-review` |

Install the upstream skills separately using the documented installer for the coding agent. Do not copy the entire upstream repository into the application repository merely to claim adoption.

## 8. Required traceability

Every material capability change must be traceable as:

`Scope Authorization → Spec → Ticket → Code → Test → Evidence → Certification`

If any link is missing, the change is not release-ready.
