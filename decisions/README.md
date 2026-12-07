# Architecture Decisions

Use this directory for durable architecture decisions that are not simply restatements of the DWN specification or current implementation.

A decision should capture:

- context and problem,
- decision,
- consequences,
- alternatives considered,
- links to relevant spec sections, implementation PRs, and issues,
- whether the decision intentionally diverges from the draft or current TypeScript Enbox.

Prefer focused ADR-style documents over broad design essays.

## Accepted decisions

- [ADR 0001: Separate Spec, TypeScript Reference, Rust Implementation, and Decisions](0001-source-hierarchy.md)
- [ADR 0002: Durable Message Feed Is the Authoritative Replication Substrate](0002-durable-feed-replication.md)
- [ADR 0003: Replication Reuses Normal DWN Admission](0003-unified-admission.md)
- [ADR 0004: Latest Record State Transitions Are Store-Owned and Atomic](0004-store-owned-record-transitions.md)
- [ADR 0005: Read-Time Record-Limit Occupancy Follows Current Enbox Parity](0005-read-time-record-limit-occupancy.md)
- [ADR 0006: RecordsDelete Carries a Grant Invocation Per Current Enbox Parity](0006-records-delete-grant-invocation-parity.md)
- [ADR 0007: Structural Parent Ancestry Uses Retained Writes; Only Prune Removes Ancestry](0007-retained-parent-ancestry.md)
- [ADR 0008: did:dht Targets External Spec with Selective Enbox Parity](0008-did-dht-external-spec-parity.md)
- [ADR 0009: Agent Vault HD Derivation Moves to BIP-43 v2 with Dual-Derive Fallback](0009-vault-hd-derivation-v2.md)
- [ADR 0010: Adopt Enbox `Modules` Wire Vocabulary as Enbox Parity](0010-protocols-to-modules-parity.md)
- [ADR 0011: Updates Resolve Module Authorization at the Initial Write's `messageTimestamp`](0011-governing-timestamp-divergence.md)

## Lifecycle

Do not rewrite an accepted ADR to make history look cleaner. If a decision changes, mark the old ADR superseded and link to the replacement.

Knowledge provenance and review-date policy lives in [`maintenance/freshness.md`](../maintenance/freshness.md).
