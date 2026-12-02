---
domain: conformance
kind: guide
reviewed: 2026-12-01
---

# Queries and Visibility Conformance

Use with `dwn/queries-and-sync.md`, `dwn/records.md`, and `dwn/protocols.md`.

## Query correctness

- [ ] Filters use logical Record/message semantics rather than incidental storage layout.
- [ ] Pagination/cursor results are deterministic for the targeted contract.
- [ ] Query results do not expose superseded Record versions as current Records.
- [ ] Deleted Records follow the expected visibility rules.
- [ ] Protocol/context/path filters match only the intended scope.
- [ ] Attester, recipient, author, schema, tags, and other supported filters have positive and negative fixtures.

## Authorization and disclosure

- [ ] Query authorization is evaluated independently from write admission.
- [ ] Unauthorized callers cannot infer hidden Records through counts, pagination gaps, errors, or timing-sensitive existence checks beyond the allowed contract.
- [ ] Live subscriptions re-evaluate continuing disclosure authority where required.
- [ ] Live subscription delivery rechecks mutable grant/role authority and occupant status; terminal failures close the stream with a defined error.

## Unified visibility

- [ ] Read, Query, Count, and Subscribe apply the same visibility/occupancy semantics when they expose the same logical Record population.
- [ ] Any record-limit behaviour is exercised consistently across those surfaces for the targeted spec/parity contract.
- [ ] Occupancy winners are deterministic per protocol path and direct-parent group (`dateCreated`, then `recordId`), independent of insertion and replication order.
- [ ] Nested `contextId` selections cannot escape the authorized context boundary (`a/b` never matches `a/bc`).
- [ ] The encryption-control current-audience projection is the documented exception to unified visibility: the collection surfaces apply it, direct Read does not, and a fixture asserts that difference rather than reconciling it (`DWN-REC-008`, `ENBOX-ENC-004`).
- [ ] A broad Count over a population that may contain projected Records counts what Query would return, rather than counting through the store.
- [ ] Both snapshot entry points — the ordinary subscribe reply and any event-log snapshot — agree with Query at the same durable head.

## Pages versus storage pages

A reply page is not a storage page: projection and per-Record authorization
both remove candidates after the store has answered.

- [ ] A page that loses candidates to projection or authorization refills rather than coming back short, including when the whole first storage page is removed.
- [ ] Each refill requests only the capacity still unfilled, so no candidate is fetched, discarded, and left behind a cursor that has already advanced past it.
- [ ] Paging a mixed population returns every visible Record exactly once across pages, and never more than the requested limit in one page.

## Stability

- [ ] Identical retained message sets produce identical query-visible populations regardless of arrival order.
- [ ] Index rebuild/reopen reproduces the same logical results.


## MessagesQuery CID wire coverage

Native evidence: Rust `01c9fc29feaa1decd3245a58e392ef349c78f2a2`
([374](https://github.com/enboxorg/enbox-rust-core/issues/374)); TS pin
`1d02b19555f256ecb9f7df5a47048425c549a6d7`. Checked items refer to that
feature revision, not execution of the captured fixture corpus.

- [x] Real nonempty handler replies expose string messageCid through JSON value
  and string serialization, with full/default and cidsOnly payload shaping.
- [x] Direct QueryEntry parsing accepts CIDv0/CIDv1 strings with parsed identity,
  version and canonical Display form preserved; malformed strings and old byte
  arrays are rejected without a fallback.
- [x] Empty feed, cursor/drained, scope/fingerprint, authorization shaping and
  existing gap/unavailable-reader behavior remain covered by native handler tests.

Anchors in `crates/dwn-rs-core/src/handlers/messages/query.rs`:
`message_cid_is_a_string_on_every_egress`,
`cids_only_wire_entry_keeps_string_message_cid_and_omits_payload`,
`empty_feed_wire_shape_is_unchanged`, and
`query_entry_parses_cid_strings_and_rejects_arrays_and_malformed_values`.
The old array form round-tripped in Rust while conformant strings failed, so a
typed-only/array round-trip was not wire-conformance evidence. The string rule
comes directly from aligned draft/TS reply shapes; ENBOX-SYNC-001 remains
Enbox parity, and DWN-SYNC-004 retains normative cursor semantics.

## Method-bound reply regression coverage

Native evidence: Rust `5268b19d96adb5729e207c603d6200085e180a54`
([375](https://github.com/enboxorg/enbox-rust-core/issues/375)), including the
query-CID revision above. The policy is documented in
[Typed Rust reply decoding](../implementation/error-model.md#typed-rust-reply-decoding).

- [x] Every supported method selects its expected body, with status-only defaults,
  unit-body Empty, zero count and empty-versus-absent entries preserved.
- [x] Modeled body fields and structured status/gap metadata survive; malformed
  known fields fail without fallback, while additive/unmodeled names are ignored.
- [x] Valid overlapping shapes are decoded under the expected method, without
  pretending their bytes can identify another method or the original producer variant.
- [x] Nonempty full/cidsOnly query entries use conformant string CIDs after 374;
  missing/malformed status and nested known-field failures remain explicit errors.
- [x] A compile-fail doctest establishes removal of context-free Reply Deserialize;
  concrete response parsing and original egress serialization remain available.
- [x] Both HTTP response branches use the tested shared decoder, preserving data
  streams and JSON-RPC errors; all six active stubReply fixtures assert their
  method-bound variant/status rather than only a serialized subset.

Anchors: `interfaces::replies::tests::method_bound` and the Reply compile-fail
doctest in core; `wire_decode_*` tests and `wire_call_rejects_a_request_without_a_known_method`
in `crates/dwn-rs-remote/src/jsonrpc/http.rs`; the process-reply helper test in
`crates/dwn-rs-core/tests/conformance_fixtures.rs`. Literal bodies are valid
model/type-derived cases, not mislabeled captures of a live TS-server exchange.
Subscription nesting and generic position/support fields remain separate model
parity work. ENBOX-ERR-001/ENBOX-SYNC-002 retain Enbox-parity class; no new stable
ID is assigned to the Rust trait or decoder organization.

## MessagesQuery fixture execution

Native evidence: Rust `f2b1b977e403e6e1e48c243c987ab3404340f4b9`
([376](https://github.com/enboxorg/enbox-rust-core/issues/376)); TS pin
`1d02b19555f256ecb9f7df5a47048425c549a6d7`; draft
`e3f64910206b41a393c097b87137277d733772df`. All eight stable IDs in
`fixtures/dwn/messages/query-replies.json` execute in declared lanes:

- `query`, against a real SQLite node: empty feed, full-entry inline-data
  detachment, cidsOnly pagination with resume, filtered high-water without an
  entry, and the 410 progress gap. Requests are signed for the declared
  tenant/author and answered by the production handler and serializer.
- `storeTransition`, against the real durable store: same-CID data completion
  retains three memberships, exactly one for the target CID, at its original
  position; a distinct CID allocates a new position. Reply observations are
  enumerated, so an unclassified transition member fails instead of passing
  unasserted.
- `grant`: a real alice-to-bob module-scoped `Messages.Read` grant admitted
  through normal DWN admission suppresses payload bytes; an unscoped full-data
  grant control includes them; missing, wrong-grantee and out-of-scope grants
  cannot return the protected successful reply, and each denial names its
  distinct authorization reason.
- `readerLess`: the production handler without a feed reader returns `501`
  with the normal status/detail and no structured `error`.

Fixture repair is explicit rather than harness reconstruction: seed messages
carry complete descriptors and signatures with recomputed CIDs, case 2 admits
its payload inline before detachment, and resume uses the captured page cursor,
not the position-only fragment. cidsOnly controls assert `message`,
`encodedData` and `initialWrite` absence. ProgressGap actuals retain the draft
fields even where the projected expectation lists fewer.

The corpus remains a derived projection of TypeScript at the pinned commit, not
a captured 501 exchange. The 501 status is draft-normative; its former fixture
error projection was unsourced and was removed rather than manufactured in
product code. Module-scope fingerprint membership follows the DWN Sync
Protocol (`dwn-sync-spec@28932d9`, `spec/spec.md:123–188`) as delegated to by
the base draft (`dwn-spec@52a42f5`, `spec/spec.md:1174–1188`). The historical
`e3f6491` embedded fingerprint section listed only the global, protocol, and
`perm:` domains and remains historical provenance rather than parity
authority. A canonical module-only filter set composes
`module:M ^ perm:M ^ enc:M`, any filter naming the Permissions or Encryption
module fails closed with no fingerprint, and an encryption-module record
tagged `module: M` joins `enc:M` at write time.

Two behaviours are settled. An empty-string `module: ""` filter is refused a
fingerprint by Rust while TypeScript folds it into the domain set; Rust keeps
the refusal as a documented divergence. Module-root `Messages`/`Read` grants
(`module` set, no `modulePath`/`contextId` selector) are full access in both
implementations — payload data plus the auxiliary Permissions and Encryption
shadow filters — whereas grants narrowed by `modulePath` or `contextId` are
metadata-only and cannot reach core-module support records or
`ModulesConfigure`.

Rust proves the canonical scope set, the shadow inventory, and the grant tiers
end to end against signed admission on Memory and SQLite, including replay and
live delivery. Wider live TypeScript-server transport remains part of issue
195, and a Sync Protocol vector carrying an encryption-module delivery step,
with `entries` assertions, is a separate spec follow-up rather than part of
this corpus.

Classes: DWN-SYNC-004, DWN-REC-001 and DWN-AUTH-003 are normative;
ENBOX-SYNC-001 and ENBOX-ERR-001 are enbox-parity (adjacent covered-admission
guidance, not authority for a 501 code); DWN-REC-005 and DWN-REC-007 are
implementation-contract. No new stable ID is assigned.
