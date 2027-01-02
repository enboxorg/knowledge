---
domain: enbox
kind: implementation
repositories:
  - enboxorg/enbox
  - enboxorg/enbox-rust-core
upstream-baseline: b619c75878b68cd4f21ffa76d60f760d43b0bacd
reviewed: 2026-12-22
related-issues:
  - enbox-rust-core#193
  - enbox-rust-core#434
  - enbox-rust-core#435
  - enbox-rust-core#436
  - enbox-rust-core#437
  - enbox-rust-core#438
  - enbox-rust-core#439
  - enbox-rust-core#440
  - enbox-rust-core#275
---

# Connect handshake

Current TypeScript Enbox Connect semantics at the pinned baseline:
request/response envelopes, the Short Authentication String (SAS),
the wallet approval ceremony, app-side validation and lifecycle, and
the transports that carry them. This is Enbox parity, not normative
DWN behaviour: the DWN draft does not prescribe Connect, and nothing
here promotes a Connect wire spelling to draft semantics. Generic
session, permission and vault behaviour stays in
[agent-runtime.md](agent-runtime.md) and `agent-vault.md`;
`ENBOX-CONNECT-001`…`013` in `invariants/connect.json` are the stable
IDs Rust work cites.

All `file:line` citations are `packages/…` paths in the TS repo at the
pin. The three packages are the shared kernel (`@enbox/connect`),
the wallet side (`@enbox/agent` approval), and the app side
(`@enbox/auth` lifecycle).

## Wire format

A Connect request is a signed EdDSA `did:jwk` JWT carried as the
plaintext (`cty: JWT`) of a Compact JWE (`enc: XC20P`). The request
JWE header is `alg: dir|ECDH-ES`, `typ: enbox-connect-req`
(`envelope.ts:40`, `envelope.ts:430-445`). Signing uses EdDSA with
`kid` equal to the signer's first verification method
(`jwt.ts:53-57`), and verification requires `alg: EdDSA` and resolves
`kid` locally as `did:jwk` (`jwt.ts:99-120`).

The signed payload's `permissionRequests` have an exact shape —
`{moduleDefinition, permissionScopes}` and nothing else
(`packages/connect/src/types.ts:34-44`). Admission rejects extra keys and validates each
module definition with `requireKeyAgreement: false`
(`envelope.ts:269-293`); that validation happens inside the envelope
assert, before any consent UI (`ENBOX-CONNECT-001`).

A response is a Compact JWE sealed to the request's `responseKey`
(the app's fresh ephemeral X25519 public key, `provider.ts:129`):
`alg: ECDH-ES`, `apu` = base64url of the request `state`, and when a
handshake key is supplied `apv` carries `walletEpk.x`
(`envelope.ts:568-585`). A `responseSecret`
is instead mixed into CEK derivation; it is never an `apv` value, and
the two are mutually exclusive — sealing with both throws
(`envelope.ts:560`) (`ENBOX-CONNECT-002`).

Denial is signalled in-band with the token `DENIED`
(`packages/connect/src/types.ts:29`, `CONNECT_DENIED_TOKEN`).

## Open-time checks

Opening a response enforces, in order:

1. JWE decryption under the `ECDH-ES`/`XC20P` allowlist, with `apv`
   rejected outright when no handshake key is expected
   (`envelope.ts:639`, `envelope.ts:654-656`).
2. Context binding: `exp > iat` (`envelope.ts:678`), `iat` no more
   than 60 s in the future (`envelope.ts:49`, `envelope.ts:681`), not
   expired (`envelope.ts:684`), and `aud`/`nonce`/`state`/provider
   equality (`envelope.ts:663-686`) (`ENBOX-CONNECT-002`).

The 600-second response TTL is mint-side only:
`CONNECT_RESPONSE_TTL_SECONDS = 600` sets `exp = iat + 600` when the
provider seals (`provider.ts:23`, `provider.ts:120`,
`provider.ts:151`). Open imposes no maximum lifetime, so a response
with `exp - iat = 3600` opens provided the other checks pass. Do not
encode 600 s as an open-time rule.

## SAS

The SAS is 3 symbols chosen from 9 (`sas.ts:40`, `sas.ts:43`). The
shared secret is X25519 between the two ephemeral keys; an all-zero
secret is rejected (`sas.ts:174-176`). Symbols derive via
HKDF-SHA256 with `salt = SHA256(requestJwe)` and an info string
including `enbox/connect/v2/sas` (`sas.ts:46`, `sas.ts:178-194`), so
the code is bound to the exact request bytes. Selection verification
is unordered-set comparison and strictly single-use
(`sas.ts:257-278`, `sas.ts:307`, `sas.ts:313-319`). Golden vector:
keys `0x11`/`0x22` yield `[31, 23, 30]`
(`packages/connect/tests/sas.spec.ts:86`).

Verification ordering is a caller obligation, not kernel-enforced:
the kernel docs assign it to the wallet side (`sas.ts:11-16`), and no
production caller of `verifySelection` exists in `packages/*/src` or
apps at the pin. The app side separately refuses a relay response
when a handshake was configured but it arrives "without a verified
wallet handshake"
(`client.ts:259-261`). See the gaps table (`ENBOX-CONNECT-003`).

## Wallet approval ceremony

`executeConnectApproval` (`connect-approval.ts:997-1244`) runs in
this true TS order. Sealing the response is not part of it — the
caller passes the result to `provider.sealApprovedResponse`
(`provider.ts:89-127`).

1. Clone the request and assert the exact permission-request shape
   (`connect-approval.ts:1001-1005`).
2. Prepare authentication: establish the expected provider DID
   (rejecting `authenticate` requests here, `connect-approval.ts:964-966`)
   and origin (`connect-approval.ts:1009`, `connect-approval.ts:964-977`).
3. Resolve module URIs/plans, session TTL and the delegate
   (`connect-approval.ts:1029-1037`; TTL at `connect-approval.ts:288-312`).
4. Mint a delegate, or use the caller-supplied one
   (`connect-approval.ts:1044-1061`).
5. Prepare/install modules in `uses`-order levels
   (`connect-approval.ts:1096-1111`, `connect-module-preparation.ts`).
   Prep failure aborts before any grant is created; there is no
   rollback of modules already installed.
6. Create permission grants (`connect-approval.ts:1113-1127`). The
   scope-legality assert lives inside `createPermissionGrants`
   (`connect-approval.ts:488-560`, `connect-approval.ts:314-333`) —
   i.e. after delegate minting and module prep — and rejects
   Records Query/Subscribe/Count and `Modules.Configure`. Granted
   scopes are exactly the requested scopes; the ceremony does not
   subset (`ENBOX-CONNECT-004`).
7. Create grant keys, only when the request requires key agreement
   and includes a `Records.Read` scope (`connect-approval.ts:1137-1163`,
   condition at `connect-approval.ts:340-343`). `requiresKeyAgreement`
   is true when any module type sets `encryptionRequired` or any rule
   set sets `$role`
   (`packages/dwn-sdk-js/src/utils/modules.ts:167-179`) (`ENBOX-CONNECT-007`).
8. Create revocation grants: creation is required locally, fan-out to
   endpoints is best-effort with a 5 s bound
   (`connect-approval.ts:1179-1226`, `connect-approval.ts:96`)
   (`ENBOX-CONNECT-006`).

TTL resolution: `approved ?? requested ?? 3600`, floored, rejecting
non-finite or ≤ 0 values, clamped to 90 days (7 776 000 s)
(`connect-approval.ts:288-312`, defaults `connect-approval.ts:107`,
`connect-approval.ts:110`) (`ENBOX-CONNECT-005`).

Grant fan-out requires every item to be accepted by at least one
endpoint, else it throws (`connect-approval.ts:545-560`); a quorum
tail grace of 1500 ms bounds stragglers
(`connect-approval.ts:89`, `connect-approval.ts:830-866`)
(`ENBOX-CONNECT-006`).

There is no SAS check in the approval file, and no ceremony-wide time
abort: the bounded-auth work (`enbox#1704`) bounds DID resolution to
10 s only (`connect-network.ts:8`). The wallet caller must verify
the SAS before invoking approval (`ENBOX-CONNECT-003`).

## App side: validation, status, refresh, disconnect, restore

Grant validation (`validate-grants.ts:21-118`) checks, in order:
every grant's grantor equals the connected DID
(`validate-grants.ts:36`) and its grantee equals the delegate
(`validate-grants.ts:43`) — both before the session-revocation
exemption (`validate-grants.ts:27-32`, `validate-grants.ts:69-84`) —
then that each scope is a subset of some requested scope
(`validate-grants.ts:86-118`; extra granted fields do not fail), and
that at least one non-revocation grant exists
(`validate-grants.ts:58-66`) (`ENBOX-CONNECT-008`). The validator
performs no expiry, revoked or superseded check; "usable" here means
only the ≥ 1 in-scope non-revocation grant above.

Status derivation (`connect-status.ts`) admits only an
identical-complete grant set, else `none`
(`connect-status.ts:67-88`). States are `active`, `expiring-soon`,
`expired`, `revoked`, `none` (`connect-status.ts:7-12`). The
expiring-soon threshold is `min(3600, 10% of lifetime)`
(`connect-status.ts:52-53`, `connect-status.ts:245-248`), and
precedence is revoked > expired > expiring-soon > active
(`connect-status.ts:253-261`) (`ENBOX-CONNECT-009`).

Persisted session state is `{connectedDid, delegateDid?,
revocations[]}` (`session-state.ts:9-13`); the revocation retry
journal is capped at 4096 entries (`session-state.ts:143`).

Refresh (`auth-manager.ts:1526-1639`) re-checks same-delegate before
and after the refresh exchange (`auth-manager.ts:1579-1587`,
`auth-manager.ts:1599-1608`); a denied refresh leaves the old session
untouched (`ENBOX-CONNECT-010`).

Disconnect stops sync before revoking
(`auth-manager.ts:842-850`), stages the revocation-retry journal
entry before removing the session (`restore.ts:400-405`,
`restore.ts:407`), runs a single retry pass with no sleep/backoff
(`restore.ts:606-650`), and retires the delegate only when no
revocations remain pending for it (`auth-manager.ts:897-899`).
Restore suppresses work for an interrupted disconnect
(`restore.ts:85-87`, `restore.ts:353-361`, `restore.ts:41-113`).
Delegate keys are cleared on delegate change
(`auth-manager.ts:1866-1868`), on disconnect (`auth-manager.ts:904`)
and on interrupted-disconnect recovery (`restore.ts:188`,
`restore.ts:420`, `restore.ts:599`) — but not on normal restore
(`ENBOX-CONNECT-011`).

Rust (#437, shipped in enbox-rust-core #449/#450/#451; revocation
sending is the remaining packet PR3) implements the above as
`ENBOX-CONNECT-008`…`011` parity with these deliberate Rust-specific
deviations, approved in the #437 packet: the validator also refuses
already-expired grants, accepts no response without a usable grant
even for an empty request, and refuses dangling or duplicate
revocation mappings (revoked/superseded remain status concerns, not
validator checks); refresh keeps earlier unexpired revocation
mappings instead of replacing the map (gap 9); the caller runs
status checks — no built-in timer, auto-refresh, or per-call session
gate — and a check may ask the owner's DWN whether current grants
are revoked, since Rust has no sync engine to observe wallet-side
revocations; expired journal entries settle without sending (gap
10); delegate decryption keys are retained on normal restore but
cleared on vault lock; deleting a delegate also deletes its derived
X25519 key (gap 11); and a failed first connect rolls back its
persisted binding before deleting the created identity, while
admitted grants are left in place. Gap 5's one-pass retry is kept,
bounded at 10 s per request / 20 s total, with gap 10 preventing
permanent stranding. The core records-write ladder treats a
verified tenant `ownerSignature` signer as the owner (matching the
TS `_owner` semantics the import phase relies on), rejects an
`ownerSignature` whose owner is not the tenant, and no longer skips
tenant/module authorization after a delegated-write check passes.

## Transports

Connect is transport-agnostic; three carriers exist at the pin:
relay, redirect, and popup/postMessage.

- **Relay** (`relay-transport.ts`): PAR/callback/complete/token/
  handshake polling against the relay server. `state` values match
  `^[A-Za-z0-9_-]{1,256}$` (`envelope.ts:76`). The wallet URI is the
  relay handoff: the request travels in its fragment as `request_uri`
  plus `encryption_key` (`uri.ts:42-44`); parsing accepts hash-only
  fragments (`uri.ts:73`). The server itself is tracked separately
  from this page.
- **Redirect** (`redirect.ts`, `envelope.ts:172-225`): `redirectUri`
  must be HTTPS or loopback, carry no credentials or fragment, and —
  unlike other URLs — no query (`envelope.ts:210-211`); length ≤ 2048
  (`envelope.ts:58`). The wallet validates the app's
  `/.well-known/enbox-app` manifest whose allowlist binds the return
  origin (`redirect.ts:69`), and return parameters arrive
  fragment-only as `enbox_state`/`enbox_key`/`enbox_error`
  (`redirect.ts:74-76`); `enbox_key` must decode as a canonical,
  non-zero 32-byte base64url secret (`redirect.ts:251-258`). Pending redirect sessions expire after
  10 minutes (`redirect.ts:72`) (`ENBOX-CONNECT-012`).
- **Popup/postMessage** is browser-only
  (`dweb-connect-client.ts:99-101`) and host-owned, not Rust
  behaviour. TS hardening present: origin+source pinning
  (`dweb-connect-messages.ts:111-125`) and outbound `targetOrigin`
  pinned to the wallet origin, never `'*'`
  (`dweb-connect-client.ts:226`, `dweb-connect-client.ts:262`,
  `dweb-connect-client.ts:295`).

Rust (#438, with the #440 owner-authentication proof kernel) carries
connect (including refresh) and authenticate over both the relay and
redirect carriers; popup remains host-owned as above. The relay HTTP client is a host seam (`RelayHttp`) whose
per-request `follow_redirects` flag carries the TS manifest rule: the
app-manifest fetch sets it false and hosts must not follow redirects
for that request, mirroring TS `redirect: 'error'` plus the
`response.redirected` check (`redirect.ts:411-419`); relay routes set
it true and leave redirect handling to the host. Manifest verification
is advisory in both implementations: TS exports
`fetchConnectAppManifest`/`isRedirectUriVerifiedInManifest` with no
production caller in `packages/*/src`, and Rust documents
`verify_redirect_uri_manifest` as an advisory consent-UI flag against
the completion gate — redirect completion enforces the `redirectUri`
shape and fragment binding only.

## Owner authentication

`authenticate` requests must never produce delegate material. The
owner-authentication credential uses typ
`enbox-connect-owner-authentication+jwt` (`owner-authentication.ts:10`),
a 300 s max age (`owner-authentication.ts:11`), 30 s clock skew
(`owner-authentication.ts:14`), and algorithms
EdDSA/ES256K/ES256 (`owner-authentication.ts:16`). Replay protection
exists only when the caller supplies a `replayStore`
(`owner-authentication.ts:195-199`); the app verify path passes none
(`client.ts:430-439`, entry `wallet-connect-client.ts:219-227`).
The authentication response has an exact 8-key shape with no
delegate or grant material possible (`envelope.ts:371-381`)
(`ENBOX-CONNECT-013`). `authenticate` requests never mint delegate
material (`provider.ts:99`, `connect-approval.ts:964-966`).

## Known TS gaps

Behaviour TS does not have, recorded so Rust packets decide
deliberately rather than port blindly. "Deciding child" names the
enbox-rust-core packet that owns the hardening decision.

| # | Gap | Anchor | TS truth | Porting risk | Deciding child |
| --- | --- | --- | --- | --- | --- |
| 1 | SAS verification has no production caller | `sas.ts:11-16` | Wallet-caller obligation; app refuses a relay response when a handshake was configured but unverified (`client.ts:259-261`) | Grants mintable without user-confirmed SAS if the obligation is dropped | #435/#436 |
| 2 | Validator checks no expiry/revoked/superseded | `validate-grants.ts:21-118` | Only grantor/grantee binding, scope subset, ≥ 1 non-revocation grant | Treating validation as "usable" admits expired/revoked grants | #437 — decided: Rust also refuses expired grants, no-usable-grant, and dangling/duplicate mappings; revoked/superseded left to status |
| 3 | Illegal scope caught late, no rollback | `connect-approval.ts:314-333` | Assert runs inside grant creation, after delegate mint + module installs; no rollback anywhere | Blind port leaves minted delegates/installed modules on illegal-scope requests | #436 |
| 4 | No in-ceremony subsetting | `connect-approval.ts:1113-1127` | `delegateGrants` = requested scopes + appended revocation grants | Assuming a subsetting step that does not exist | #436/#437 |
| 5 | Revocation retry is one pass, no backoff | `restore.ts:606-650` | Single pass per disconnect/restore; journal retained across restarts, cap 4096 (`session-state.ts:143`) | Copying the one-pass behaviour strands revocations on transient failure | #437 — decided: keep one pass (10 s/request, 20 s total); gap 10's settling rule prevents permanent stranding |
| 6 | Delegate keys retained on normal restore | `restore.ts:41-113` | Keys cleared only on delegate change, disconnect, interrupted recovery | Assuming restore cleans keys widens key lifetime silently | #437 — decided: parity on normal restore; Rust also clears on vault lock |
| 7 | Owner-auth replay is opt-in | `owner-authentication.ts:195-199` | Caller must supply `replayStore`; app verify path passes none (`client.ts:430-439`) | Replayable authentication responses | #440 |
| 8 | Errors are almost all plain `Error` | `envelope.ts:96-100` | `"Connect: …"` strings everywhere; only `ConnectAuthenticationError` is typed (`owner-authentication.ts:18-28`) | Rust typed errors need a per-child mapping, not a port | #435–#437 |
| 9 | Refresh drops earlier revocation mappings | `session-state.ts:49-83` | Refresh replaces the persisted revocation map (pinned by `connect-refresh.spec.ts:260-261`); disconnect then never revokes the earlier approval's grants | Porting strands live grants after disconnect | #437 — decided: Rust keeps earlier unexpired mappings, prunes expired |
| 10 | Expired journal entries can never settle | `connect-approval.ts:1196`; `grant-authorization.ts:104-110` | Revocation grants expire with the session, so endpoints refuse later revocations; the journal retries forever | Porting strands the journal and blocks delegate retirement | #437 — decided: Rust settles expired entries without sending |
| 11 | Delegate deletion leaves the derived X25519 key | `connect-approval.ts:1047-1055` | The derived key is not in the delegate `did:jwk` document, so key deletion by document IDs misses it | Porting leaves a live private key after the delegate is gone | #437 — decided: Rust deletes the derived key with the delegate |
| — | Clarifications, not gaps | `provider.ts:23`; `envelope.ts:560`; `connect-network.ts:8` | 600 s is mint-side only; `responseSecret` is never an `apv`; `enbox#1704` bounds DID resolution (10 s), not the ceremony | Encoding any of these as an open/ceremony rule breaks valid TS flows | #435/#436 |

## Rust divergences

Role-audience modules are refused in Rust until #275 lands — a
documented divergence, not TS parity. TS does not refuse them:
`requiresKeyAgreement` (`packages/dwn-sdk-js/src/utils/modules.ts:167-179`)
is true when any `$role: true` rule set exists, and such modules
flow through the same approval ceremony. Rust refusal is therefore
recorded here only: no ADR, and no `ENBOX-CONNECT` parity invariant.

The exact rule (settled by the #436 packet, shipped in
`enbox-rust-core` #445/#446): refuse when, in the selected graph of
any module being prepared, a record path declared by that module
has an `encryptionRequired` type and an action naming a role
(local or cross-module) with `read`. This is narrower than "any
`$role`": plaintext modules with roles, and roles that only write,
are accepted. Residual exposure, accepted with the narrow rule: an
out-of-batch dependency's own encrypted role-read paths are not
refused unless a prepared module references the role.

Two further #436 mechanism deviations, accepted sets unchanged:

- **Early legality (D1).** All pure checks, including scope legality
  (`Modules.Configure`), run before any key generation, signing,
  DWN write or network use. TS checks legality inside grant
  creation, after delegate minting and module installs, with no
  rollback (`connect-approval.ts:499-502`); Rust leaves nothing
  behind. When a request has several faults, the reported error
  can differ.
- **SAS evidence (D3).** `direct_post` approval requires a
  `VerifiedHandshake` bound to the request's state, nonce and
  response key, obtainable only from a successful single-use
  `verify_selection`; `redirect` and `post_message` must not
  supply it. TS leaves SAS wholly to the wallet caller (gap 1
  above). The evidence proves the selection ran; trusting the
  wallet UI to show the grid to a person remains the caller's
  obligation.

Module-URI normalization is parity, not divergence: Rust mirrors
TS `isNormalizedModuleUri` (`connect-module-preparation.ts`) —
parse as URL, clear query and fragment, strip one trailing `/`,
compare the exact string. Everything else in this page is a parity
target.

The #437 Rust-specific deviations listed under "App side" above
(expired/no-usable/dangling-mapping refusals, refresh mapping
retention, host-run checks with optional remote revocation query,
expired-entry settling, clear-on-lock) are divergences in the same
sense: deliberate, recorded here, and not claimed as TS parity. No
invariant says private keys stay out of stored delegate DIDs; Rust
treats that as an implementation contract on the import path.

Hybrid requests (delegation plus an `authentication` block) are
admitted at the Rust envelope/provider boundary but refused by the
Rust approval ceremony, and a delegation response carrying
`authenticationProof` is refused app-side — a deliberate fail-closed
divergence recorded under `ENBOX-CONNECT-013` (#436/#440). TS runs
hybrids through `executeConnectApproval`, which prepares and seals the
owner proof alongside the delegate response
(`connect-approval.ts:964-977`, `provider.ts:99`).

On a redirect wallet denial, the Rust helper additionally POSTs the
literal `DENIED` token to the request's `callbackUrl` before returning
the `enbox_error=denied` fragment; TS builds the return URI only
(`redirect.ts:227-249`). The extra POST is inert — it carries no
secret, and a redirect-mode app polls no token route.

## Source anchors

Kernel at the pin: `packages/connect/src/{types,jwt,envelope,provider,sas,uri,relay-transport,redirect,owner-authentication,client}.ts`.
Wallet: `packages/agent/src/connect-approval.ts`,
`connect-module-preparation.ts`, `connect-network.ts`,
`connect-status.ts`. App: `packages/auth/src/connect/{validate-grants,session-state,restore}.ts`,
`packages/auth/src/auth-manager.ts`. Browser popup:
`packages/browser/src/dweb-connect-{client,messages}.ts`.
Permissions semantics behind scopes:
`packages/dwn-sdk-js/src/utils/{modules,permission-scope}.ts`.
See `invariants/connect.json` for the stable IDs and
[agent-runtime.md](agent-runtime.md) for the generic session layer
Connect policy now points here from.
