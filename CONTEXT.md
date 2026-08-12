# Healthcare Intelligence Platform — Shared Context

## Platform identity

The platform is a metadata-first healthcare intelligence system. The current engineering priority is product delivery from certified data, not expansion of platform architecture.

## Frozen architecture

The platform baseline consists of:

1. EMP — Enterprise Metadata Platform
2. EDP — Enterprise Data Platform
3. ERCP — Enterprise Runtime & Control Plane
4. BCL — Business Capability Layer
5. EOS — Executive Operating System

Changes to frozen infrastructure require an ADR.

## Current product direction

Release 1 is Certified Revenue Intelligence, centred on the Revenue Assurance capability and the Finance Manager persona.

## Canonical engineering vocabulary

- **Certified data:** data whose source, parser, schema, quality, provenance, and verification evidence have passed the applicable certification gates.
- **Data Product:** a governed business-facing collection of certified datasets, KPIs, and delivery surfaces.
- **Rule Result:** a deterministic result produced by EDRE rule execution against a certified dataset.
- **Investigation:** the governed operational object created from a Rule Result and progressed through an investigation lifecycle.
- **Decision:** an evidence-backed business decision recorded against an Investigation.
- **Outcome:** the measurable business result attributed to a Decision or platform action.
- **Unavailable:** an explicit state used when a metric has no certified source. It must never be replaced with a fabricated number.
- **Scope authorization:** the reviewed artifact that permits implementation of a module/capability.

## Data-first constraint

Architecture, UI existence, metadata existence, feature flags, prior walkthroughs, or previous claims of completion are not proof of authorization or real data availability.

## Release workflow

`Govern → Grill → Specify → Ticket → Implement → Review → Independently Verify → Sign Off`

## Known lessons from prior delivery

- Do not treat successful code execution as proof of business correctness.
- Verify against real source files and running APIs.
- Multi-section reports, subtotal rows, malformed CSVs, and key-value exports require explicit parser strategies.
- AI features must be grounded in certified data and must expose unavailable states where certified data does not exist.
- Sidebar invisibility is not API security; deferred capabilities must be disabled at the service/API layer.
- A version number, filename, or completion statement is not evidence of a substantive change.
