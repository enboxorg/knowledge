---
domain: enbox
kind: implementation
repositories:
  - enboxorg/enbox
  - enboxorg/enbox-rust-core
upstream-baseline: 1d02b19555f256ecb9f7df5a47048425c549a6d7
rust-baseline: e37cd466de9030e100f65eddccd8f455cfdf9f09
rust-authorization-baseline: 8a74ad514ad77a1ed2cf754fb67c4e811d61857b
rust-typed-construction-baseline: 4b7a039f8b11c672983a9922f040fc088b28069d
rust-query-cid-baseline: 01c9fc29feaa1decd3245a58e392ef349c78f2a2
rust-reply-decoding-baseline: 5268b19d96adb5729e207c603d6200085e180a54
rust-query-fixture-baseline: f2b1b977e403e6e1e48c243c987ab3404340f4b9
reviewed: 2026-12-01
related-issues:
  - enbox-rust-core#434
  - enbox-rust-core#199
  - enbox-rust-core#311
  - enbox-rust-core#312
  - enbox-rust-core#193
  - enbox-rust-core#371
  - enbox-rust-core#373
  - enbox-rust-core#374
  - enbox-rust-core#375
---

# Agent Sessions and Permissions

This page records the pinned TypeScript runtime and the Rust implementation in
merged [enbox-rust-core PR 370](https://github.com/enboxorg/enbox-rust-core/pull/370),
reviewed at `rust-baseline`. The typed authorization-encoding section separately
records merged [PR 372](https://github.com/enboxorg/enbox-rust-core/pull/372) at
`rust-authorization-baseline`. The typed core API sections use separate feature
revisions below; they are not a claim that those changes have merged to main.

The agent-runtime contracts here are implementation contracts or Enbox parity,
not normative DWN rules. The draft does not prescribe agent sessions, caches,
host credential providers or auth-session persistence. Its string-valued signed
commitments are identified separately in the encoding section. ADR 0010
classifies Modules wire spelling as Enbox parity; `dwn/permissions.md` owns the
underlying permission semantics.

## Ownership

- `@enbox/agent` and Rust `dwn-rs-agent` supply the generic session shape,
  permission Records/API, and injected vault/DWN/sync/credential capabilities.
- Headless authentication, identity discovery, password/platform providers,
  recovery orchestration and durable session/revocation-retry bindings belong
  to `@enbox/auth` and the Rust work tracked by #312.
- Connect approval, refresh selection, revocation and disconnect policy belong
  to #193 and are specified in [connect.md](connect.md). Generic runtime
  controls execute the owner's decisions; they do not infer Connect status or
  duplicate that state machine.
- Host UI, secure platform implementation and background scheduling remain
  host concerns. Managed DWN tenant registration is explicit, never a side
  effect of constructing a session or querying permissions.

## Session lifetime and guarded operations

The TypeScript `AgentSession` carries the platform agent, connected DID,
optional delegate DID/recovery phrase, identity metadata and a mandatory
externally owned AbortSignal. It is a shared data shape, not an enforcement
wrapper around every raw agent operation.

Rust exposes guarded credential, permissions, sync and DWN facades. A session
checks both its irreversible lifetime and the shared vault's lock truth before
dispatch, cancels in-flight work and rejects late results after retirement.
Unlock creates no authority for an old lifetime. Reopen metadata alone creates
no active session. Recovery phrases are creation-only values and are redacted
from diagnostics. These are implementation contracts (`ENBOX-AGENT-014`), not
claims that the draft or the passive TS class specifies the enforcement.

A host that independently retains an injected raw capability retains its own
authority outside those facades. The session does not expose raw bypass
accessors. Ending a lifetime cannot retract an already submitted/admitted DWN
operation or erase key material a host independently copied.

## Credential isolation and replacement

`ENBOX-AGENT-015` governs declared credential ownership, cleanup and replacement.
Guarded get/put/delete accept only keys declared for that lifetime and not
retained for a separate retry owner. Lock/failure preserves encrypted persisted
credentials; disconnect/replacement/shutdown remove scoped keys except retained
keys and keys deliberately re-declared by the replacement.

Credential mutation must settle before teardown can pass the same key. Scoped
cleanup finishes before the replacement is published. Rust realizes this with
a shared per-lifetime lock and serialized owner transitions. Comparing payload
bytes does not establish write ownership: a replacement can write identical
bytes, and compare followed by restore/delete races with a later writer.

The contract allows an already-submitted write to land during a preserving
lock/failure path; retirement rejects its result, without promising rollback
of an already-submitted effect. Deliberate same-key reuse carries the existing
value forward until the replacement overwrites it. A host wanting a clean value
must not re-declare an old key blindly. A host that declares a retained key for
a new lifetime explicitly exercises its own authority; this declaration boundary
is not a cryptographic partition against that host.

The decisive conformance cases park a store write before it lands, then assert
that teardown cannot finish and replacement cannot be published until the old
operation settles. Both tests must fail when serialization is removed. A fake
store that parks only after writing can prove removal of unsafe compensation
while entirely missing the load-bearing ordering rule.

## Permissions API and record handling

The eight operations create request/grant/revocation, fetch requests/grants,
inspect revocation, select a grant and clear caches. Requests, grants and
revocations are signed Records in `https://identity.foundation/dwn/permissions`,
using request, grant and grant/revocation paths with the current module fields.
They remain immutable (`ENBOX-REC-002`); revocations are grant children.

Creation defaults to `store=false` and request/grant `delegated=false`.
No-store signs and returns an artifact without dispatch or cache mutation;
stored creation requires normal DWN admission with status 202. Preserve the
actual signed Record, its Record ID, data, signer and semantic Author, including
delegated revocation invocation. Metadata-only local helper IDs are not DWN
Record IDs. Foreign-authored grants in a delegate tenant use the general
authenticated processing boundary, without weakening owner-store isolation.

Fetches default to local, and revoked filtering defaults off. Explicit remote
reads authenticate the returned material; they never admit it locally merely
by fetching it. A successful fetch requires status 200 and parseable data.
An authenticated revocation 404 means false; 200 with a valid record means true;
other statuses, malformed/missing Records and transport failures are errors.
Transport/DID failures never establish authoritative absence or expiry.

## Grant selection

`ENBOX-AGENT-016` is agent-selection parity, not engine admission policy.
Require exact grantor/grantee, `dateGranted <= now < dateExpires`, the requested
delegated flag when true, and a legal typed scope. `Records.Read` covers Records
Read/Query/Subscribe/Count; `Messages.Read` covers Messages Read/Query/Subscribe.
Other operations require their legal exact interface/method, including Modules.
Module equality is exact; path/context matching is exact or a slash-delimited
subtree, not a lexical prefix. Invalid scopes cannot widen authority.

Rank matches by exact requested interface/method, then the numeric scope
specificity score (modulePath: 2000 plus slash-segment count; contextId: 1000
plus slash-segment count; module-only: 1; unscoped: 0), later expiry, then later
grant date. Scores are compared numerically, including unusually deep scopes;
do not substitute an unconditional category ordering. A complete tie keeps
the first supplied entry. A selected grant is only a candidate: normal admission still
checks signed invocation, scope/time/revocation and Signer/Author semantics.
Selection never rewrites historical admission or supplies decryption keys.

## Catalogs, revocation and invalidation

`ENBOX-AGENT-017` records pinned catalog behavior: per-instance, per-connected/
delegate DID pair, 60-second TTL and at most 100 catalogs. Each use rechecks
activity, scope and known revocations. A cached no-match refreshes before the
typed no-grant error. Ordinary concurrent refreshes coalesce; forced refresh
waits for an older read then makes its own later read.

Successful stored grant/revocation changes invalidate catalogs; a stored
revocation also records a positive revoked ID. Failed/no-store mutations do
neither. Clear removes catalogs and known revocations. Invalidation prevents an
older in-flight fetch from repopulating the new cache generation. Lifecycle
retirement also invalidates the session's caches and fences its late results.
A pre-clear caller may receive its old snapshot, matching TS, but a subsequent
lookup cannot use that snapshot as the new cached catalog. Inspection failures
are never converted into positive revocation or a successful empty response.

TTL is not instantaneous discovery of external authority changes. Cached grant
selection never bypasses DWN admission/current disclosure checks.

## Consumer integration requirements

Sync controls target the exact connected DID, delegate and lifetime generation.
Stopping before registration must make a delayed registration stopped, without
affecting a replacement. Explicit reapproval can refresh a current registration;
transport outages or incomplete coverage alone never establish expiry/revocation.

The in-memory Rust sync control keeps retired bindings for its process lifetime.
A production consumer must define a safe serving window before pruning old
generations: removing a fence while old startup work can still arrive reopens
the race. Bound/prune with that proof or use a suitable production control;
do not introduce an arbitrary TTL that silently resurrects old authority.

Hosts must bound injected vault/store I/O, because serialized transitions wait
for it, including unlock key derivation. During replacement cleanup, `current()`
may be absent; consume the replacement returned by `SessionStart`. These are
integration duties for #312/#193, not new automatic runtime policies.

## Typed RecordsWrite authorization CID encoding

The RecordsWrite-specific typed encoder at `rust-baseline` (`e37cd466`) used
the default serde representation for CIDs and emitted JSON byte arrays. The
merged correction in PR 372 applies the established string serializers to
`RecordsWriteAuthorizationPayload::new`, preserving its public typed inputs,
fallibility and pre-serialized JWS payload API. The general authorization
encoder was already correct. The working agent permission backend, which builds
its string-valued payload directly, is unchanged.

| Member | Encoding rule | Source classification |
| --- | --- | --- |
| descriptorCid | Required supplied CID's string form | Draft signature-payload prose/schema and pinned TS agree. |
| attestationCid / encryptionCid | Each present supplied CID's string form; omit when absent | Draft RecordsWrite commitment schema and pinned TS agree. |
| delegatedGrantId | Present supplied typed value's string form; omit when absent | Pinned Enbox signature schema; this correction does not reinterpret the grant identifier or its binding model. |

Distinct inputs remain distinct. Representative CIDv0 and CIDv1 inputs retain
their canonical `Cid::to_string()` forms with CID identity/version preserved;
arbitrary original multibase spelling retention is not promised.
Absent optional CID and non-CID members are omitted, not null; recordId,
contextId and supplied permissionGrantId/moduleRole values remain intact.
Modules/moduleRole spelling stays Enbox parity under ADR 0010, not a new
normative draft rule. No decoder for the rejected array representation,
persisted-message migration or identifier-selection change is introduced.

The regression proves the public `WriteParameters::authorization_payload`
helper, `Jws::create`, a typed Message and normal DWN ingress/handler admission
work together with string-valued commitments. It does not replace the failing
payload with handwritten JSON. The encoder tests cover distinct values,
optional combinations and both CID versions; all three positive tests fail
when only the production serializer correction is removed. Post-signing
encryption-envelope mutation still fails commitment validation, and generic
authorization tests/fixtures remain unchanged.

## Typed core construction and reply APIs

The reviewed implementation revisions are pinned independently. The reply-decode
revision includes the query-CID revision; the construction revision is a separate
branch. The public PR heads have source trees identical to the previously
reviewed revisions; no new behavior is implied by the history-only rebase.
Publication/merge status is tracked by the linked Rust issues and PRs.

| Surface | Rust source revision | Tracking |
| --- | --- | --- |
| Public typed RecordsWrite factory | `4b7a039f8b11c672983a9922f040fc088b28069d` | [373](https://github.com/enboxorg/enbox-rust-core/issues/373) / [PR 378](https://github.com/enboxorg/enbox-rust-core/pull/378) |
| MessagesQuery entry CID representation | `01c9fc29feaa1decd3245a58e392ef349c78f2a2` | [374](https://github.com/enboxorg/enbox-rust-core/issues/374) / [PR 379](https://github.com/enboxorg/enbox-rust-core/pull/379) |
| Method-bound dynamic reply decode | `5268b19d96adb5729e207c603d6200085e180a54` | [375](https://github.com/enboxorg/enbox-rust-core/issues/375) / [PR 380](https://github.com/enboxorg/enbox-rust-core/pull/380) |

### Typed RecordsWrite factory

At its construction revision, `Message::create(WriteParameters, Some(signer))`
validates the supported data branches, finalizes the descriptor, derives absent
recordId from that descriptor plus semantic Author, and derives root/child
contextId before signing. Author delegation uses the grantor as Author while the
delegate remains Signer. Supplied recordId is preserved for updates; raw data
uses the protocol UnixFS importer and byte length. Unsigned construction retains
an explicit recordId without inventing identity or a signature.

This closes the factory limitation discovered alongside the encoder correction;
the encoder's helper-level admission test remains a separate proof. Construction
success still does not supply a missing parent/initial write or grant authority.
See [Records construction](records.md#typed-recordswrite-construction) for source
classification and [its native matrix](../conformance/records.md#typed-factory-regression-coverage).
The permissions backend's existing direct payload construction is unchanged.

### MessagesQuery entry CID

At its query-CID revision, QueryEntry retains a typed CID while messageCid emits
and accepts canonical CID strings. CIDv0/v1 identity and version are preserved;
malformed strings and the old byte-array representation are rejected. The old
array form could round-trip in Rust even though conformant strings failed, so
Rust-only round-trips were insufficient evidence of wire compatibility.

Real nonempty handler replies now assert the string member through both JSON
value/string egress forms, full/default and cidsOnly shaping, with direct entry
parse controls. Feed ordering, authorization, cursor/gap data and payload
omissions retain their previous semantics. See the
[wire regression checklist](../conformance/queries-and-visibility.md#messagesquery-cid-wire-coverage).

### Method-bound replies and API migration

At its reply-decoding revision, Reply no longer implements Deserialize; serde
calls targeting Reply or Response<Reply> must migrate at compile time. Serialize
and Response<concrete body> parsing remain available. `Reply::decode_for_method`
selects the body using the originating request's MessageKind. Status-only bytes
use that method's default body; unit-body methods use Empty. A malformed known
member returns an error instead of falling through to another optional-field
variant. Unknown/unmodeled members retain existing ignore behaviour; overlapping
valid shapes do not prove semantic misrouting.

Both legacy remote-client HTTP branches share the method-bound decoder, and the
six existing conformance fixture stubs decode by their known handler. The
transport Service bounds and stream handling are unchanged. The current agent
verifier already used concrete parsing on a raw body, and native DWN/FFI/desktop
paths construct or serialize replies rather than using the old enum decoder.

This API/empty-body policy is a Rust implementation detail, not normative DWN
or a new wire discriminator. No subscription nesting, position/support parity,
unknown-property preservation, client retirement or legacy sync expansion is
claimed. See [typed Rust reply decoding](../implementation/error-model.md#typed-rust-reply-decoding)
and [its regression coverage](../conformance/queries-and-visibility.md#method-bound-reply-regression-coverage).

### Coverage owned by fixture infrastructure

The native regressions above pass at their pinned revisions. The eight
`query-replies` scenario IDs now execute through the production handler, real
store transition, admitted grant and reader-less lanes described in
[MessagesQuery fixture execution](../conformance/queries-and-visibility.md#messagesquery-fixture-execution);
that section pins the implementing revision. The historical DIF
identity/context ledger mapping is separately tracked by
[377](https://github.com/enboxorg/enbox-rust-core/issues/377). Neither task is
silently declared complete by these native regression tests.

Source anchors at the authorization reference revision:
`crates/dwn-rs-core/src/auth/jws.rs`, `src/ser.rs`,
`src/interfaces/messages/descriptors/records/parameters.rs`, and
`src/handlers/records/tests/mod.rs`. Controlling schema/prose references are
the draft RecordsWrite authorization-payload schema and signature-payload
section, plus the pinned TS `records-write-signature-payload.json` and
`records-write-signing.ts`. See `conformance/permissions.md` for the precise
regression expectations.

## Source and test anchors

At the TS pin: `packages/agent/src/agent-session.ts`, `types/permissions.ts`,
`permissions-api.ts`; `packages/dwn-sdk-js/src/utils/permission-scope.ts`;
`packages/auth/src/connect/{lifecycle,session-state}.ts`;
`packages/agent/src/sync-engine-level.ts`.

At the Rust revision: `crates/dwn-rs-agent/src/session/{mod,sync,tests}.rs`,
`permissions/{mod,backend,tests}.rs`, `tests/permissions_dwn.rs`,
`tools/conformance/typescript-permissions-records.test.ts` and
`docs/AGENT_SESSIONS_AND_PERMISSIONS.md`.

See `conformance/permissions.md` for the observable matrix and
`invariants/agent-runtime.json` for stable classes/IDs. The separate typed CID
encoder correction is recorded above; it does not require changing the working
permission backend or broadening the generic runtime contract.
