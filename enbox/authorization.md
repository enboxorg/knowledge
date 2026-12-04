---
domain: enbox
kind: implementation
repositories:
  - enboxorg/enbox
  - enboxorg/enbox-rust-core
upstream-baseline: c63bf424ac0997583db825e8a5fddf1507d30c40
module-type-admission-upstream-baseline: 1d02b19555f256ecb9f7df5a47048425c549a6d7
reviewed: 2026-12-03
related-issues:
  - enbox-rust-core#186
  - enbox-rust-core#177
  - enbox-rust-core#213
---

# Authorization Implementation

## Effective principal model

Rust's `AuthorizationContext` separates:

- `signer`: the DID/key that produced the cryptographic signature,
- `author`: the semantic principal whose authority is being exercised,
- signed payload commitments,
- invoked Permission Grant,
- optional author-delegated grant.

Without delegation, Author and Signer are the same. With author delegation, the delegate signs while the grantor remains the semantic Author.

This distinction must survive all protocol actor checks.

## Authorization cascade

The Records authorization path is effectively:

```text
validate signature
    |
    +--> delegated-author resolution, if present
    |
    +--> tenant-owner authority
    |
    +--> invoked Permission Grant
    |
    `--> Protocol authorization
```

A successful earlier branch establishes authority for the operation; cryptographic validity alone is never authorization.

## Delegated grants

The embedded delegated grant is itself a signed DWN capability artifact. Rust binds it by CID in the outer signed payload and verifies the embedded grant signature without recursively allowing unbounded delegation.

The important result is:

```text
Signer = delegate
Author = grantor
```

Protocol rules such as `who: author` therefore evaluate against the effective Author rather than the raw signing key.

## Permission Grant time semantics

Ordinary message admission evaluates the grant against the incoming message's signed timestamp, including grant start/expiry and revocation-as-of that time.

A later revocation does not retroactively invalidate an already-valid historical operation. Live disclosure/subscription authorization is different and may be re-evaluated against current time/state.

## Protocol actions

Protocol authorization derives actions from operation type and Record authorship. Updates and deletes by the original semantic Author differ from co-update/co-delete operations by another principal.

Role-based authorization is live state: a role record must currently satisfy the role/path/context requirements when a new operation invokes it.

## Module type admission and governing timestamp

This section uses the feature-specific admission baseline in front matter; the
older page-wide upstream-baseline is retained for the rest of the page.

For a `RecordsWrite` that declares a module, Rust resolves the module
definition and dependency graph at the record's governing timestamp
(`governing_timestamp` in `crates/dwn-rs-core/src/handlers/records/common.rs`):
the incoming message's timestamp for an initial write, and the retained initial
write's `messageTimestamp` for an update. `EffectivePolicy` and module
authorization use that one snapshot for rule sets, type lookup, key agreement,
and `encryptionRequired`.

Current Rust enforces that the module path resolves to a declared local record
type (`ModuleAuthorizationInvalidType`). It does not yet compare the
descriptor's `schema` or `dataFormat` with the resolved type definition;
current TypeScript Enbox does, in `verifyType`
(`packages/dwn-sdk-js/src/core/module-authorization-validation.ts`).

Current TypeScript Enbox also resolves the module graph at the **incoming
message's** timestamp, so an update is evaluated against the newest
configuration rather than the configuration that governed the initial write.
That is a divergence from the DWN draft; Rust follows the draft and treats
TypeScript as the diverging side for this rule. See
`decisions/0011-governing-timestamp-divergence.md`.

Observable consequence: when a module type's `schema`, `dataFormats`, or rule
set changes between an initial write and an update, Rust and current TypeScript
Enbox can disagree on admission, because they resolve different configuration
versions. Treat either outcome as source-specific, not as universal DWN
semantics. The structural constraint is normative (`DWN-PROTO-001`,
`DWN-PROTO-004`); the `ModuleAuthorizationInvalidType`,
`ModuleAuthorizationInvalidSchema`, and `ModuleAuthorizationIncorrectDataFormat`
reply spellings are `enbox-parity` (`ENBOX-ERR-001`, ADR 0010 §3).

## Implementation caution

Do not collapse authorization into a generic `is_signed_by(DID)` helper. Any refactor must preserve:

- Signer vs Author,
- delegated grant binding,
- historical grant-time checks,
- current role/protocol state,
- Records scope/path/context conditions.

Rust typing/refactoring work is tracked separately from semantic parity so architecture cleanup does not silently change capability behavior.