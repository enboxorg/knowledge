---
domain: conformance
kind: guide
reviewed: 2026-11-30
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

## Captured fixture coverage still open

All eight `fixtures/dwn/messages/query-replies.json` cases remain known_gap. The
runner skips those statuses and executable query cases currently require an
empty seedSet. Their expected replies are normalized projections, sometimes
with partial status/cursor fields or expectation-only metadata, not complete
wire envelopes to feed to a typed decoder.

[376](https://github.com/enboxorg/enbox-rust-core/issues/376) owns durable-feed
seeding and projection-aware assertions for that corpus, including reconciling
source/fixture inconsistencies such as the unavailable-feed error projection.
Promote only cases that genuinely execute and assert the sourced behavior.
Do not infer fixture completion from the passing native wire/decoder regressions,
accept malformed known members, or flip the corpus status wholesale. Wider live
TS-server transport interoperability remains part of issue 195; it was not run
as evidence for these native regressions.
