---
domain: conformance
kind: guide
reviewed: 2026-12-03
---

# Protocols and Authorization Conformance

Use with `dwn/protocols.md` and `dwn/authorization.md`.

## Protocol definitions

- [ ] Protocol definition schema is validated.
- [ ] Structure paths and rule sets are resolved deterministically.
- [ ] Record writes must match the declared protocol/path structure.
- [ ] Cross-context parent/path violations are rejected.
- [ ] A parent-bearing write resolves its parent from the retained initial write; a soft-deleted parent still satisfies ancestry.
- [ ] A child of a pruned parent is rejected terminally, not as a retryable missing dependency.
- [ ] Unsupported or malformed protocol definitions do not become active authorization policy.

## Module type admission

- [ ] A write at a declared module path is admitted only when the resolved type definition permits it; an undeclared path or type is rejected (`DWN-PROTO-001`).
- [ ] When a type declares `schema`, the descriptor `schema` matches it; current Enbox compares exactly, without normalization, and an omitted `schema` leaves the descriptor schema unconstrained. At admission, no schema document is fetched or applied to payload data.
- [ ] When a type declares `dataFormats`, the descriptor `dataFormat` must be a member of that list; when the type omits `dataFormats`, the data format is unconstrained.
- [ ] A `$ref` position takes its type `schema`/`dataFormats` from the referenced module's `types`, not the composing module's.
- [ ] An update resolves the module definition, rule set, and type definition at the retained initial write's `messageTimestamp`, not the update's own timestamp (`DWN-PROTO-001`, `DWN-PROTO-004`; draft-faithful — see ADR 0011).
- [ ] Current-Enbox parity replies for these failures use `ModuleAuthorizationInvalidType`, `ModuleAuthorizationInvalidSchema`, and `ModuleAuthorizationIncorrectDataFormat` (`ENBOX-ERR-001`, ADR 0010 §3); the spellings are `enbox-parity`, never normative DWN requirements.

Where an implementation resolves the governing configuration at a different
timestamp (current TypeScript Enbox resolves at the incoming message timestamp),
label the fixture with that implementation's expected outcome as
implementation-parity and link `decisions/0011-governing-timestamp-divergence.md`;
only the draft-anchored resolution rule is normative conformance.

## Actor semantics

- [ ] Signer and semantic Author are distinguished when delegation is present.
- [ ] Tenant authority is checked independently from signature validity.
- [ ] Recipient-based rules apply to the intended Record relationship.
- [ ] Role-based rules require valid role state in the correct scope/context.
- [ ] Cross-protocol actor references obey their declared constraints.

## Time and mutable state

- [ ] Historical authorization uses the intended operation timestamp semantics.
- [ ] Later grant revocation does not retroactively invalidate earlier valid admission where the contract is historical.
- [ ] Live/current disclosure paths re-evaluate continuing authority where required.
- [ ] Exact replay does not accidentally become invalid solely because mutable unrelated authorization state changed after original acceptance, where idempotent replay is the intended contract.
- [ ] Protocol configuration history is retained and temporal lookup selects the configuration governing the relevant Record time; exactly one canonical newest configuration is indexed latest.

## Negative cases

- [ ] Valid signature without authorization is rejected.
- [ ] Wrong protocol path is rejected.
- [ ] Wrong context/parent is rejected.
- [ ] Role from another context does not leak authority.
- [ ] Parent-bearing child admission is identical across arrival permutations (parent-first, child-first, soft-delete-first, prune-first).
- [ ] Delegation outside its scope is rejected.
