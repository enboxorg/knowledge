---
domain: implementation
kind: guide
reviewed: 2026-11-30
---

# Error Model

A DWN engine's error model is part of interoperability because callers, sync engines, and agents need to know whether to retry, repair, or stop.

## Useful classes

At minimum distinguish:

- malformed/unsupported message,
- integrity or signature failure,
- authorization failure,
- semantic conflict/state rejection,
- repairable incomplete dependency,
- not found,
- transient storage/transport failure,
- internal implementation failure.

## Properties

Errors should be:

- stable enough for machine handling,
- specific enough to identify the failed semantic stage,
- safe to expose without leaking sensitive authorization state unnecessarily,
- independent of incidental database exception strings.

For covered current-Enbox parity failures, the public boundary carries a structured error code plus optional structured information (`ENBOX-ERR-001`). Internal code should use typed errors/outcomes and perform the status/wire mapping once at the boundary. Unknown storage or implementation errors remain internal/transient failures; they must not be converted into client validation errors by string matching.

## Replication implications

A sync engine needs to know whether a destination result means:

```text
retry later
fetch dependency then retry
permanently reject this message
already have it / idempotent success
```

Do not advance durable sync progress merely because an error was returned; classify whether the message has actually settled according to the replication contract.

## Security boundary

Avoid turning authorization errors into an oracle that reveals existence of hidden Records, role membership, grants, or encrypted metadata beyond what the requesting principal is allowed to know.

See `implementation/message-processing-pipeline.md` and `implementation/dependency-resolution.md`.


## Typed Rust reply decoding

Rust revision `5268b19d96adb5729e207c603d6200085e180a54`
([375](https://github.com/enboxorg/enbox-rust-core/issues/375)) includes the
query-CID correction at `01c9fc29feaa1decd3245a58e392ef349c78f2a2`. These
feature references document reviewed implementations, not their main-branch
publication status.

Reply shapes share optional fields and can be byte-identical for empty/status-only
outcomes. The originating request's inner DWN interface/method selects the typed
body; neither status nor a permissive trial parse can recover the producer's
original enum identity. This is a Rust API contract over the draft/TS wire forms,
not a normative DWN enum rule or a new wire discriminator.

- Reply no longer implements Deserialize. Direct serde parsing into Reply or
  Response<Reply> must migrate at compile time; Serialize and concrete
  Response<body type> parsing remain supported.
- `Reply::decode_for_method(kind, body)` parses only the expected MessageKind.
  Body-bearing methods use their expected default for status-only bytes; unit-body
  Delete/Configure use Empty. Existing legacy Sync DTO mapping is mechanical
  compatibility only (ENBOX-SYNC-002, enbox-parity), not current replication.
- Required status code/detail and optional errorCode/info survive independently
  of body selection (ENBOX-ERR-001, enbox-parity). A local parse failure must not
  fabricate a success status or be relabeled as a server admission error.
- Malformed modeled members fail without trying another variant. Optional
  members remain optional and unmodeled/additive names are ignored. A wrong-method
  body valid under the expected model may yield sparse data; this decoder does
  not promise semantic-misrouting detection or full protocol/schema validation.
- Both legacy remote HTTP branches use the same decoder with the request kind;
  stream bytes, JSON-RPC error envelopes and public Service bounds are preserved.
  The current agent verifier already parsed concrete types on a raw-body seam.

Only actual Reply serde consumers require the compile-time migration; custom
transports returning already-typed replies are not inherently broken by trait
removal. No raw-wrapper API, subscription nesting/position/support parity or
unknown-property round-trip preservation is implied.

Rust anchors: `crates/dwn-rs-core/src/interfaces/replies/mod.rs`;
`crates/dwn-rs-remote/src/jsonrpc/{client,http}.rs`; and the method-known
process-reply helper in `crates/dwn-rs-core/tests/conformance_fixtures.rs`.
See [regression coverage](../conformance/queries-and-visibility.md#method-bound-reply-regression-coverage).
The source shapes are the per-method draft reply sections and pinned TS reply
types/dispatch; existing status/cursor invariants constrain preservation without
being promoted into a new invariant for a Rust trait.
