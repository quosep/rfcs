# RFC 0001: Project-Level Semantic Versioning for Definitions

- **Status:** Proposed
- **Date:** 2026-12-07
- **Scope:** Quosep projects that export reusable definitions, rules, schemas, or catalogs

## Summary

Quosep definitions inherit the Semantic Versioning identity of the project that owns them. Individual definitions MUST NOT carry an independent `_V1` suffix or an independently incremented integer version unless there is a separately versioned protocol boundary that genuinely evolves independently.

For example, QProof owns proof-backed rewrite definitions. A consumer identifies the rule set by the QProof SemVer release, while each rule keeps a stable semantic identifier such as `rotation.rz.compose`.

## Motivation

Per-definition versions multiply bookkeeping across descriptors, consumers, persisted traces, bindings, and tests. They also create ambiguous compatibility questions: a consumer may depend on QProof 0.2.0 while separately checking a rule's version 1.

A project-level version gives the whole public contract one compatibility boundary and lets package managers express compatible dependency ranges.

## Terminology

- **Project version:** The SemVer version of the owning project/package.
- **Definition ID:** A stable semantic identifier for one definition, such as `rotation.rz.compose`.
- **Source revision:** An immutable source-control revision (normally a Git commit SHA) identifying the exact source snapshot.
- **Format version:** A version for an independently evolving serialized format or algorithm, such as a fingerprint encoding. It is not a definition version.

## Policy

1. Every project that exports reusable definitions MUST declare a public contract and a SemVer version.
2. Definitions inherit the owning project's version. Do not add `RULE_V1`, `version: 1`, or equivalent per-definition counters.
3. Definition IDs MUST remain stable while the definition retains the same meaning. A semantic change that is incompatible with the old meaning requires a project-level breaking release; it does not create a second versioned name for the same definition.
4. Consumers MUST record the owning project's SemVer version when definition provenance is relevant.
5. Consumers SHOULD also record the source revision when building from a Git dependency or unreleased source. SemVer and source revision are complementary, not interchangeable.
6. A consumer's own SemVer remains independent. Updating QProof does not automatically imply that QOpt's public API changed, and vice versa.
7. Independently evolving wire formats, database schemas, fingerprints, and algorithms MAY retain their own format/schema versions. Those versions describe the format or algorithm, not individual definitions.

## Compatibility rules

- Before 1.0.0, Quosep uses the minor component as the compatibility boundary: incompatible public-contract changes increment MINOR; compatible fixes and corrections increment PATCH. Additions that require downstream code changes are treated as incompatible before 1.0.0.
- From 1.0.0 onward, follow SemVer 2.0.0: MAJOR for incompatible changes, MINOR for backward-compatible public additions/deprecations, PATCH for backward-compatible fixes.
- A project MUST NOT modify the contents of an already published version. Release a new version instead.
- Rule preconditions, equivalence strength, theorem meaning, and exported descriptor shape are part of QProof's public contract, not private implementation details.

## Provenance model

A proof-backed rewrite record should identify:

- `rule_id`: stable definition ID;
- `qproof_version`: QProof SemVer version;
- `qproof_source_revision`: exact source revision when available;
- theorem references and the circuit-context theorem reference;
- independent format versions such as candidate-fingerprint version, where applicable.

The old per-rule `rule_version` and generic `catalog_revision` fields SHOULD be migrated to these explicit project-level fields. Historical records remain readable through a compatibility migration; their old integer values MUST NOT be reinterpreted as SemVer versions.

## QProof application

QProof will export its package version as the catalog version, expose unversioned rule constants (`RULES`, `CONTROLLED_SWAP_RULE`, `ROTATION_Z_COMPOSITION_RULE`, etc.), and remove per-rule version fields. Consumers will use the QProof version and source revision for provenance.

The QProof API migration is intentionally staged with its consumers (QOpt, QShrink, and pyquosep) so no layer silently drops provenance.

## Out of scope

This RFC does not remove independent versions for:
- QCI/QDB serialized schema formats;
- candidate fingerprint encodings;
- optimizer/shrinker algorithms;
- external oracle configuration versions;
- experiment document schemas.

Those are separate contracts and should be versioned only when they evolve independently.

## References

- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)
