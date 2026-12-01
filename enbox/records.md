---
domain: enbox
kind: implementation
repositories:
  - enboxorg/enbox
  - enboxorg/enbox-rust-core
upstream-baseline: c63bf424ac0997583db825e8a5fddf1507d30c40
typed-construction-upstream-baseline: 1d02b19555f256ecb9f7df5a47048425c549a6d7
rust-typed-construction-baseline: 4b7a039f8b11c672983a9922f040fc088b28069d
divergence-ledger-rust-baseline: d42be4f00916c2953017c6536f1fb72b53f82e9f
reviewed: 2026-12-01
related-issues:
  - enbox-rust-core#189
  - enbox-rust-core#190
  - enbox-rust-core#245
  - enbox-rust-core#373
  - enbox-rust-core#377
---

# Records Admission and Lifecycle

## Current Rust pipeline

The Rust `RecordsWrite` handler performs integrity, referential, authorization, lifecycle, data and store work in one handler-oriented flow. Important checks include:

- authorization signature validation,
- RecordsWrite integrity and record/context identity,
- parent/protocol referential integrity,
- tenant/grant/protocol/delegated authorization,
- immutable-field validation for updates,
- newest-message comparison,
- terminal delete handling,
- data CID/size validation,
- protocol preprocess/postprocess hooks,
- index construction and durable storage.

## Typed RecordsWrite construction

This section uses the feature-specific construction baselines in front matter;
the older page-wide upstream-baseline is retained for the lifecycle mapping.
Rust revision `4b7a039f8b11c672983a9922f040fc088b28069d` implements the public
`Message::create(WriteParameters, Some(signer))` path tracked by
[373](https://github.com/enboxorg/enbox-rust-core/issues/373). A reviewed source
revision is not a claim that the change is already on main.

| Rule | Source classification |
| --- | --- |
| Derive an absent initial recordId from the finalized normalized descriptor plus semantic Author; preserve supplied recordId on later writes | Current Enbox draft and pinned TS align; DWN-REC-002 governs identity preservation. |
| Author delegation uses grantor Author while the delegate remains Signer; a normal permissionGrantId alone does not rewrite Author | Normative Author/Signer distinction, DWN-AUTH-001/002; existing signed invocation remains constrained by DWN-AUTH-007 (implementation-contract). |
| Root contextId is recordId; child contextId appends recordId to the full parentContextId; parentId is its final nonempty segment | Current Enbox draft and pinned TS context derivation align. |
| Require module/modulePath, exactly one of data/dataCid, and dataSize iff dataCid | Pinned Enbox constructor input-domain parity; not a new universal DWN factory API. |
| Raw data commits to its protocol UnixFS CID and byte length; the explicit dataCid/dataSize pair is preserved | Data commitment semantics align with the draft/TS; small UnixFS imports may have a raw-codec root, so not every data CID is forced to DAG-PB. |
| Unsigned construction preserves explicit recordId but invents no author-derived ID/context/authorization | Rust intermediate-object compatibility, not an admissible signed operation. |

The factory prepares identities before the authorization payload is signed. It
does not infer parent dependencies or change admission/authorization policy.
A caller-supplied foreign recordId can construct an update-shaped message yet
fail admission because the initial write is missing. Positive child/update tests
therefore admit actual parent/initial-write dependencies first. Equal finalized
descriptor/Author/parent inputs derive equal IDs; unspecified timestamps are not
a promise of deterministic messages or signatures.

Sources: pinned Enbox draft `e3f64910206b41a393c097b87137277d733772df`,
`spec/spec.md:645-655,1151-1169,1395-1428`; TS
`packages/dwn-sdk-js/src/interfaces/records-write.ts:303-425,522-560` at the
section's upstream pin. Rust anchors are
`crates/dwn-rs-core/src/interfaces/messages/descriptors/records/parameters.rs`,
`src/interfaces/messages/mod.rs`, `src/permissions/mod.rs`, and
`src/handlers/records/tests/typed_construction.rs`. See the
[conformance matrix](../conformance/records.md#typed-factory-regression-coverage).
Modules vocabulary retains ADR 0010's Enbox-parity classification.

### Historical identity/context ledger

`fixtures/spec/divergence/ledger.json` is a historical provenance ledger, not a
conformance suite and not a current-Enbox defect list. It preserves two dated
DIF DWN vectors and separately maps their scoped formulas to the current Enbox
target.

| Role | Source | Pin | Source class |
| --- | --- | --- | --- |
| Historical oracle | [DIF DWN draft](https://github.com/decentralized-identity/decentralized-web-node) | `fbde42a6c26eafe895f9bb6eb60bfaf02a401a4b`, verified 2026-06-11 | historical external-spec evidence |
| Current target | [Enbox DWN draft](https://github.com/enboxorg/dwn-spec) | `e3f64910206b41a393c097b87137277d733772df` | normative for this implementation |
| Supporting TypeScript | [enbox](https://github.com/enboxorg/enbox) | `1d02b19555f256ecb9f7df5a47048425c549a6d7` | Enbox parity evidence |
| Supporting Rust | [enbox-rust-core](https://github.com/enboxorg/enbox-rust-core) | ledger/provenance `d42be4f00916c2953017c6536f1fb72b53f82e9f`; admission `5268b19d96adb5729e207c603d6200085e180a54`; constructor `4b7a039f8b11c672983a9922f040fc088b28069d` | implementation evidence |

The ledger's `source.spec` is the historical DIF identity (`organization`,
`repository`, `commit`, `verifiedOn`, and anchors at `spec/spec.md:375-377`,
`:1028`, `:1174-1178`, `:1186`). `source.currentTarget` is the current Enbox
target (`enboxorg/dwn-spec@e3f6491`, anchors `spec/spec.md:645-655`,
`:1151-1152`, `:1395-1428`) with TypeScript and Rust supporting pins. They are
distinct machine-readable objects, and the consumer test fails if they collapse.
On 2026-12-01 the DIF main-branch `spec/spec.md` was retrieved and found
byte-identical to the file at `fbde42a6`
(sha256 `d9e468c9569baa0c1696986126e2f50efdbb2953b2df1c6e7e94c1006bcfc416`).
That observation is scoped to that one file: it does not claim that other DIF
files, the rendered site, or future upstream revisions are frozen.

`records-write-recordid-author` and `records-write-contextid-todo` keep their
historical DIF classes (`spec-wrong`, `spec-todo`), proof literals, and
`contribute-upstream` disposition. Their current-target status is `aligned` for
the scoped formulas only: the pinned Enbox draft already specifies the
Author-inclusive hash (`CID({ ...descriptor, author })`) and the root/child
context derivation. This is not a conformance PASS and does not prove
signed-message admission (`DWN-REC-001`); `DWN-REC-002` governs initial-write
identity, and `DWN-AUTH-001` keeps semantic Author distinct from Signer.

The ledger records an archival/provenance disposition: Enbox is based on DIF
DWN, but the current Enbox draft governs this task. The inspected DIF difference
is lineage evidence, not active Enbox contribution work or a current-Enbox
failure. The 2026-06-11 verification basis is preserved as dated history; a
2026-12-01 annotation records current behaviour — typed construction derives
`contextId` unconditionally, and admission validates the signed value and
requires a parent-less initial write to carry `contextId == recordId` without a
protocol/module gate. The stale "protocol is set" wording in the historical
`impl.behavior` is marked as historical, not current. The Author-inclusive
identity formula is defined at
`crates/dwn-rs-core/src/interfaces/messages/descriptors/records/mod.rs:51-60`
(`entry_id`) and applied at admission through `common.rs`.

The Rust consumer `ledger_divergences_still_hold` and its negative controls
assert the two distinct source identities, required pins and anchors, scoped
statuses, stable IDs, byte-identical proof literals, and each entry's exact
scoped formula. The `recordId` mapping must name
`CID({ ...descriptor, author })`; the context mapping must name the root/child
derivation, and a mapping that substitutes `contextId = entryId` is rejected.
The `recordId` entry's proof must stay executable; validation rejects a
non-executable proof for it, so the preservation controls cannot be skipped by
clearing that flag. A coordinated regeneration of the descriptor and every
derived literal still fails because the input vector is pinned independently.
`tools/conformance/check-fixture-provenance.sh`
validates the ledger's two source roles without weakening the TS-parity
`.enbox-version` rule or other spec fixtures. This frozen-vector check cannot
detect an upstream edit without a source refresh; it is not a live upstream
watcher. See the
[Spec Divergence Ledger](https://github.com/enboxorg/enbox-rust-core/blob/d42be4f00916c2953017c6536f1fb72b53f82e9f/docs/SPEC_DIVERGENCE.md).

Fixture/report maintenance is tracked by
[377](https://github.com/enboxorg/enbox-rust-core/issues/377).

## Current TypeScript reference

Current TypeScript has moved more of the latest-state transition into store-owned atomic operations. Its storage controller computes one state transition containing the new put, retained writes that must be reindexed, and displaced messages that must be removed.

The key invariant is:

```text
handler decides the valid transition
store commits the transition atomically
```

not a sequence of independently visible mutations.

## Convergent winner lattice

Current TypeScript and Rust use the same delete-wins Records lattice:

1. prune delete;
2. plain delete;
3. write.

Within one class, canonical message timestamp and then message CID determine the winner. A winning delete is terminal, so neither stale nor newer writes resurrect the Record. This is current-Enbox parity (`ENBOX-REC-001`), not a claim that the stronger class ordering is normative DWN draft behaviour.

The required invariant is:

```text
same valid message set
+ any arrival permutation
-> same retained/visible Record state
```

Tracked by `enbox-rust-core#189`.

Rust implemented this ordering and store-owned atomic latest-state transitions under `enbox-rust-core#189`.

## Parent ancestry and deletes

Current TypeScript and Rust resolve a structural parent from its **retained
initial write** in the expected protocol, not from current liveness. A soft
`RecordsDelete` does not remove ancestry: a child written under a soft-deleted
parent is admitted and remains addressable by its own Record ID, path, and
context, while the parent itself reads as absent. A `prune: true` delete removes
ancestry and settles the rejected descendant terminally (replication classifies it
superseded rather than a repairable dependency), so a pruned subtree leaves no
dead letter. Role and grant lookups stay current-state, so soft-delete revocation
still wins.

Recorded as ADR 0007; implemented in `enboxorg/enbox#1685` and
`enbox-rust-core#304`.

## Visibility gap

Physical retained state and application-visible state are separate concerns. Query/Count/Subscribe route through a shared visibility model including read-time record limits, context boundaries, published selection and initial-write attachment. Rust alignment landed under `enbox-rust-core#190` (PR #262) and is pinned by `ENBOX-REC-003` and `DWN-REC-008`.

Current TypeScript Read is a known exception: it selects a raw `LIMIT 1` candidate before applying requester visibility and record-limit occupancy, so an ineligible top candidate can shadow an eligible record. This is tracked as `enboxorg/enbox#1665`. Rust deliberately selects the top record from the eligible population under `enbox-rust-core#268`.

### Read-time record-limit occupancy (`ENBOX-REC-003`)

For one concrete protocol path, matching latest live writes partition by direct-parent group (records without a parent form the root group; an explicitly selected parent list spans only those groups). Each group ranks by `dateCreated` ascending then `recordId` ascending and admits the first `max` before caller filters, sort, and pagination; counts run over the same admitted set. Message CID and update timestamps do not participate. A missing protocol definition or absent rule means no restriction; any other resolution or projection failure is an error, never unrestricted visibility.

This is explicitly *not* the draft's admission-time `reject`/`purgeOldest` strategy; see `decisions/0005-read-time-record-limit-occupancy.md` for the recorded divergence.

### Nested-scope selection

`protocolPath` matches exactly. `contextId = X` matches only `X` or `X + "/" + suffix`, never a sibling sharing a lexical prefix. Collection filters over a nested protocol path must pin a direct parent (`parentId`), the target path, or an ancestor context; only an explicitly bounded Subscribe initial page may omit that scope. Outstanding `$recordLimit` policy derivation follows the same scoping: root paths carry no scope, `parentId` passes through, and a `contextId` at target depth contributes its direct parent while deeper selections scope the subtree itself.

## Exact replay

Current TypeScript recognizes an already-retained exact message CID before mutable admission state can reject historical replay. This matters for protocol-role and other mutable authorization context. Historical grant revocation is different: grant authorization evaluates against the signed message time and is not retroactively revoked.

A replay newly carrying `encodedData` or a data stream remains an exact-CID duplicate: it does not complete the retained operation, rerun mutable admission, or change latest state. An initial write admitted without data therefore remains incomplete through exact replay.

Separately, an authorized internal store-level replacement of an existing CID's representation or indexes preserves its durable feed identity and membership contribution (`DWN-REC-007`). It does not allocate a second logical feed event.

## Permission Records and failures

The built-in permissions protocol makes permission request, grant, and revocation Records immutable after their initial write (`ENBOX-REC-002`). A changed permission is represented by a distinct Record or the defined revocation/reissue lifecycle.

Covered admission failures expose current-Enbox structured error codes and associated information at the public reply boundary (`ENBOX-ERR-001`). Storage and unexpected internal failures remain internal classes rather than being relabeled as client validation errors.

## Attestation

Rust already contains attestation payload/binding/query surfaces, but complete verification/index parity is being audited under `#245`. Do not assume attester filters are trustworthy until the attestation signatures and descriptor commitment are known to have been verified and indexed.

## Agent checklist

When modifying Records admission, test at least:

- direct vs replicated admission,
- every relevant arrival permutation,
- exact duplicate replay,
- delete/write competition,
- crash/reopen around the state transition,
- visibility through Read/Query/Count/Subscribe.
