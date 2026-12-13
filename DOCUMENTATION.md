# Engineering documentation and implementation retirement

## Mandatory engineering requirement

Design, source, data contracts, documentation, tests and operational behavior are one engineering deliverable. Every meaningful component, operation, field and retained implementation must have a demonstrated current purpose. Engineers and automated contributors must develop and maintain the applicable artifacts alongside the code, not retrospectively at release.

Before implementation, identify the affected responsibilities, authoritative data, dependencies, boundaries, failure behavior and existing implementation to be replaced. Keep documentation in the same project and change it in the same reviewable change as behavior. Prefer a small set of readable, navigable documents and generated inventories over duplicated prose or runtime documentation frameworks.

## Required artifacts

For each relevant subsystem, maintain:

- Data dictionary: field name, native and persisted type, units/encoding, nullability and unknown semantics, constraints, authority, origin, destination, retention and validation.
- Data lineage map: collection, transport, conversion, storage, verification, publication, retention and deletion; identify any loss, aggregation or normalization explicitly.
- Hash and map inventory: distinguish cryptographic hashes from keyed in-memory maps. Document algorithm/domain, canonical inputs and output for hashes; key/value, identity equality, collision or conflict handling, owner, bounds, lifetime and invalidation for maps/caches.
- Readable flowcharts: actual calls and decisions, normal and failure paths, trust/commit/acceptance boundaries and custody/recovery transitions.
- Function and dependency map: entry points, callers/callees, responsibilities, shared components, supported build/configuration modes and test-only paths. Use source-derived inventories where practical.
- Relational or persistent storage map: tables/relationships, key/index and constraint definitions, ownership, write/read authority and lifecycle. Where there is no relational store, document the actual storage model.
- Resource and lifecycle map: workers, queues, memory, connections, locks, disk/IO, ownership, capacity, reclamation and shutdown.
- Acceptance traceability: design claim, exact source/test/procedure, expected result, measured result, environment and remaining uncertainty.

Artifacts may be combined. Mark an inapplicable artifact with a reason; do not invent data or architectural components to satisfy documentation. Generated outputs must be reproducible and tied to the source revision; they supplement rather than replace design intent.

## Replacement and retirement

A replacement is not complete until the obsolete implementation, unused entry points, configuration switches, dependencies and tests solely for retired behavior are removed. Preserve regression tests of the required behavior and verified maintenance/recovery capabilities. Git history is the archive; the active tree is not an indefinite archive of superseded alternatives.

If an old path is genuinely needed for compatibility, migration, recovery or a bounded comparison, document its concrete caller/requirement, owner, removal criterion and verification. An unlinked function is a candidate, not automatic evidence of dead code across all supported builds, tests and recovery modes. Review linked legacy paths as well.

## Completion and release gate

For each material change, the reviewer must verify that affected documentation and code agree, source and persisted data are traceable, every added operation has a purpose, retired paths have been removed or explicitly justified, and existing acceptance/recovery tests still exercise the supported implementation. An unresolved discrepancy, missing applicable artifact or unjustified retained alternative blocks implementation completion and release. CI should validate mechanical checks where practical; a passing mechanical check is not a substitute for engineering review or physical acceptance.

Apply these requirements to the actual platform and project; they mandate evidence and discipline, not a universal architecture, tooling dependency or documentation format.

## Inline source documentation gate

The source-level readability requirement in ENGINEERING.md applies alongside these artifacts. Reviewers must check that changed code explains non-obvious behavior and security, data, lifecycle and failure boundaries in place, with relevant official references where applicable. Stale comments and retired-only documentation must be corrected or removed in the same change. A junior engineer or independent security reviewer must be able to follow the supported implementation without relying on undocumented historical discussions. Use judgment rather than line-count or comment-density targets.
