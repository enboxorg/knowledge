---
domain: conformance
kind: guide
reviewed: 2026-11-30
---

# Permissions Conformance

Use with `dwn/permissions.md` and `dwn/authorization.md`.

## Grant creation and scope

- [ ] Permission Grant records validate against the Permissions Protocol.
- [ ] Grantor/grantee identity is interpreted correctly.
- [ ] Interface, method, protocol, context, and other scope restrictions are enforced.
- [ ] A grantee cannot widen a grant through message construction.
- [ ] Delegated grants preserve the principal/Author semantics required by the grant chain.

## Time, expiry, and revocation

- [ ] Grant start/expiry boundaries are evaluated consistently.
- [ ] Revocation records are recognized.
- [ ] Historical admission evaluates revocation relative to the operation timestamp where required.
- [ ] Live/current authorization does not continue solely because an older message was once valid.

## Discovery

- [ ] Authorized parties can discover relevant grants through the defined query surface.
- [ ] Unauthorized callers cannot enumerate hidden grants merely by guessing identifiers.

## Negative cases

- [ ] Permission request, grant, and revocation Records are immutable after their initial write (`ENBOX-REC-002`).
- [ ] Direct and replicated update attempts preserve the same structured immutable-record code (`ENBOX-ERR-001`).
- [ ] Wrong grantee is rejected.
- [ ] Wrong method/interface is rejected.
- [ ] Wrong protocol/context is rejected.
- [ ] Expired or not-yet-active grant is rejected.
- [ ] Revoked-at-operation-time grant is rejected.
- [ ] Missing referenced grant is classified consistently as incomplete/not found according to the operation contract.

## Generic agent runtime — classified separately from draft conformance

Use `enbox/agent-runtime.md` at its pinned TS/Rust revisions. The API/cache
cases below are Enbox parity; guarded lifetime and credential-isolation cases
are implementation contracts. Neither category becomes normative DWN semantics.

- [ ] All eight operations return signed/parsed request, grant or revocation
  Records; stored writes use normal admission and real Record IDs, including
  foreign-author grants and delegated revocation (`DWN-AUTH-001/002/003/006/007`).
- [ ] No-store signs without dispatch/cache mutation; creation defaults and
  stored status-202 checks match the pin. Remote fetches are authenticated,
  parseable and never implicitly admitted; malformed 200 and failed inspection
  are errors. Revocation 404 is false; valid authenticated 200 is true.
- [ ] Legal operation mapping, principals, scope subtree boundaries,
  delegated-only lookup, start/expiry boundaries, specificity ordering,
  expiry/grant-date ranking and first-entry ties match `ENBOX-AGENT-016`.
- [ ] Catalog pair/instance isolation, 60-second boundary, 100-catalog bound,
  cached-miss refresh, coalescing and forced later-read match `ENBOX-AGENT-017`.
- [ ] Store/clear/end during an in-flight fetch cannot resurrect a new-generation
  catalog. Failed/no-store mutation leaves caches unchanged; inspection errors
  cannot masquerade as empty or revoked. Cache hits never bypass admission.
- [ ] End-before-call and end-during-read/signing/mutation reject session work;
  lock, failed unlock, disconnect, shutdown and replacement do not reactivate
  old handles. Reopen metadata alone grants no lifetime (`ENBOX-AGENT-014`).
- [ ] A non-empty retained-key set survives teardown and is excluded from the
  session facade; cleanup preserves unrelated and replacement-declared keys,
  errors remain typed, and lock preserves persisted credentials (`ENBOX-AGENT-015`).
- [ ] Same-key equal and differing replacement writes survive old completion;
  a gate before store mutation proves teardown waits for settlement and
  replacement is not published before cleanup. Those tests fail if the ordering
  guarantee is removed (`ENBOX-AGENT-015`), rather than only proving removal of
  a value-comparing compensation branch.
- [ ] Unlock/start transitions serialize; delayed sync startup remains stopped
  for the retired binding and cannot park/stop a replacement. A transient
  DID/transport failure alone never establishes expiry.
- [ ] Permission futures compile and run through task spawning (`Send`), and
  secret-bearing diagnostics remain redacted.
- [ ] TS-produced permission Records work in Rust and Rust-produced Records
  work at the pinned TS baseline, including signatures/CIDs and revocation parent.

Rust evidence: `session/tests.rs`, `permissions/tests.rs`, native
`tests/permissions_dwn.rs` in `dwn-rs-agent`, plus
`tools/conformance/typescript-permissions-records.test.ts`. Consumer integration
must also cover bounded host I/O, safe retired-binding retention and the
temporary absence of `current()` during replacement; durable auth persistence
and Connect decisions belong to their own orchestration tests.
