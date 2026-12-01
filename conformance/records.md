---
domain: conformance
kind: guide
reviewed: 2026-12-01
---

# Records Conformance

Use with `dwn/records.md` and `dwn/distributed-semantics.md`.

## Identity and integrity

- [ ] Initial write establishes a stable `recordId`.
- [ ] Updates preserve immutable Record identity fields.
- [ ] `dataCid` / data-size commitments are verified.
- [ ] Descriptor and authorization payload commitments are verified before admission.
- [ ] Exact duplicate delivery is idempotent.
- [ ] A data-bearing replay of an already-retained CID remains a non-mutating duplicate, including after a newer write or delete; it cannot complete data or change latest state.
- [ ] Internal same-CID data/index replacement, where separately authorized, preserves durable feed identity and fingerprint membership (`DWN-REC-007`).

## Lifecycle

- [ ] Valid update replaces visible mutable Record state.
- [ ] Invalid mutation of immutable fields is rejected.
- [ ] Delete produces the expected tombstone/terminal state.
- [ ] Under current-Enbox parity, prune beats plain delete, plain delete beats every write, and timestamp/CID orders candidates within a class (`ENBOX-REC-001`).
- [ ] Write-after-delete cannot resurrect the Record under the current-Enbox contract.
- [ ] Permission request, grant, and revocation Records reject updates with the structured immutable-record failure (`ENBOX-REC-002`, `ENBOX-ERR-001`).
- [ ] Historical retained messages do not become independently visible Records.

## Determinism

- [ ] Competing writes converge regardless of arrival order.
- [ ] Write/delete permutations converge regardless of arrival order.
- [ ] Equal-timestamp/tie cases use deterministic comparison.
- [ ] Mixed write/plain-delete/prune candidate sets converge across every arrival permutation.
- [ ] Replica convergence is based on message semantics, not storage insertion order.

## Context and protocol relationships

- [ ] Parent/context relationships are validated.
- [ ] Protocol path cannot be changed illegally across updates.
- [ ] Missing required parent/initial dependencies are classified as repairable when applicable.

## Persistence

- [ ] Crash/reopen after accepted transitions preserves query-visible state.
- [ ] Accepted state and replication-feed publication cannot diverge across a committed transition.
- [ ] Injected cleanup failure leaves the durable winner committed and live data intact; retry is safe and idempotent.
- [ ] A superseded resumable prune task rechecks the winner and performs no destructive cleanup.


## Typed factory regression coverage

Evidence is Rust revision `4b7a039f8b11c672983a9922f040fc088b28069d` for
[373](https://github.com/enboxorg/enbox-rust-core/issues/373), with TS pin
`1d02b19555f256ecb9f7df5a47048425c549a6d7`. Checked items below refer to the
native tests at that feature revision, not blanket fixture or main-branch status.

- [x] Real public factory -> signed payload -> serialized message -> normal
  ingress/handler admission for valid root and child initial writes and updates.
- [x] Root/child/full-ancestor context and supplied/derived recordId agreement;
  updates seed their real initial write and parent dependencies.
- [x] A TypeScript-signed record anchors entry identity externally; protocol CID
  vectors anchor the data importer. Raw data covers empty, small and multiblock
  payloads, while explicit dataCid/dataSize values survive construction.
- [x] Real grantor/delegate separation, direct grant invocation, encryption/role
  commitments and post-signing identity mutation rejection.
- [x] Exactly one data branch and dataSize iff dataCid, with module/path
  presence and validation precedence; valid derivable inputs no longer fail
  merely because record/context IDs were omitted.
- [x] Unsigned explicit-ID compatibility and failure when required author
  identity cannot be derived; missing dependencies remain ordinary admission
  failures, not claimed successful initial writes.

Source: `crates/dwn-rs-core/src/handlers/records/tests/typed_construction.rs`.
Representative anchors include `root_initial_with_data_cid_derives_identity_and_admits`,
`root_initial_with_raw_data_commits_unixfs_cid_for_every_size`,
`entry_identity_matches_a_typescript_signed_record`,
`delegated_initial_derives_identity_from_the_grantor`,
`root_and_child_updates_keep_identity_and_context`,
`unsupported_input_combinations_fail_before_signing`, and
`unsigned_construction_invents_no_identity_or_authorization`.

DWN-REC-002 and DWN-AUTH-001/002 retain normative class; DWN-AUTH-007 remains
implementation-contract. Constructor option rules are Enbox parity and unsigned
object staging is Rust-local. No new invariant ID is needed for the Rust helper
or trait organization: cite these existing invariants and the direct derivation
sources in [Records construction](../enbox/records.md#typed-recordswrite-construction).
The historical DIF identity/context ledger is provenance, not a conformance
case or an unimplemented constructor behavior:
[377](https://github.com/enboxorg/enbox-rust-core/issues/377). Its DIF
`fbde42a6` vectors keep their historical classes and proof; the current Enbox
target `e3f6491` is asserted separately by `ledger_divergences_still_hold` and
the provenance-gate cases, with both scoped formulas pinned exactly. See
[Records construction](../enbox/records.md#historical-identitycontext-ledger).
