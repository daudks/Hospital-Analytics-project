# Scope Authorization — <MODULE>

**Status:** DRAFT — NOT AUTHORIZED
**Module ID:** <ID>
**Capability:** <CAPABILITY>
**Prepared by:** <NAME>
**Date:** <DATE>

> This artifact is a prerequisite for implementation. Existing code, prior reports, feature flags, UI routes, or metadata do not constitute authorization.

## 1. Business Problem

<Describe the specific hospital/business problem being solved.>

**Evidence source:** <document/report/decision reference>

## 2. Target Persona

**Persona:** <PERSONA-ID / NAME>

**Need:** <What decision or action does this persona need to perform?>

**Evidence source:** <persona/capability specification>

## 3. Certified Data Source

**Source report/file:** <exact source filename>

**Location:** <exact repository/data location>

**Dataset ID:** <DST-XXXX>

**Certification status:** <status>

**Verification performed:** <date + method>

**Independent reviewer:** <name>

## 4. KPI Definition

| KPI | ID | Formula | Source | Status |
|---|---|---|---|---|
| <name> | <KPI-ID> | <formula> | <dataset/report> | <status> |

Every KPI must have a real source and executable business definition. Unsupported KPIs must be explicitly marked unavailable rather than scaffolded.

## 5. Expected Outcome

<Measurable business outcome and how it will be observed.>

**Measurement source:** <dataset/system/evidence>

## 6. Scope

### In scope

- <item>

### Out of scope

- <item>

## 7. Authorization Decision

- [ ] All six data-first gate items are complete.
- [ ] Certified data source independently verified.
- [ ] KPI definitions independently verified.
- [ ] Expected outcome is measurable.
- [ ] Scope/non-goals are explicit.
- [ ] No deferred/CUT capability is being reintroduced implicitly.

**Decision:** `PENDING INDEPENDENT REVIEW`

**Reviewer:** <name>

**Date:** <date>

**Signature / approval reference:** <reference>

## Revocation Clause

Authorization is provisional on the certified-data-source verification succeeding. If source availability, integrity, certification, or provenance fails during implementation, this authorization is automatically suspended and the module returns to `DEFER / JUSTIFY` until the issue is resolved and independently reviewed.
