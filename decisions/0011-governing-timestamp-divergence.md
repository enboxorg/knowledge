# ADR 0011: Updates Resolve Module Authorization at the Initial Write's `messageTimestamp`

- Status: Accepted (2026-12-03)
- Date: 2026-12-03

## Context

The DWN draft's protocol authorization algorithm
(`dwn-spec/spec/spec.md`, "Protocol Authorization Evaluation") selects the
governing configuration in two steps:

1. determine the governing timestamp: for an update to an existing record, use
   the **initial write's** `messageTimestamp`; for a new record, use the latest
   configuration;
2. fetch the configuration message with the greatest `messageTimestamp` ≤ that
   governing timestamp, then resolve rules, types, and encryption policy from it.

Step 1 is unambiguous for updates and ambiguous for initial writes. "The latest
protocol definition" as a description of the fetched message conflicts with the
draft's own temporal-governance text: `spec.md:1530` requires config-owned
checks on stored initial writes to be re-evaluated "against the governing
protocol definition now known for each record's initial `messageTimestamp`",
and `spec.md:1773` says records "remain governed by the protocol versions active
at creation time". This ADR therefore reads the initial-write case as the
configuration active at the write's own `messageTimestamp`, not the newest
installed configuration, and records that reading so the update and initial-write
cases are not read as two different rules.

`enbox-rust-core` follows this. `governing_timestamp` in
`crates/dwn-rs-core/src/handlers/records/common.rs` returns the incoming
message's timestamp for an initial write and the retained initial write's
timestamp for an update. Records admission
(`EffectivePolicy::resolve`, `handlers/records/policy.rs`) and module
authorization both load the module definition and dependency graph at that
timestamp.

Current TypeScript Enbox does not. Both entry points that resolve the module
graph — `validateReferentialIntegrity` and `authorizeWrite`
(`packages/dwn-sdk-js/src/core/module-authorization.ts:161`, which fetches the
existing initial write at `:149`) — set
`moduleDefinitionTimestamp` from the **incoming message's**
`descriptor.messageTimestamp`, load the module graph at that timestamp, and then
run `verifyType` against the resolved definition. An update is therefore
evaluated against whatever module configuration is newest at the update's own
timestamp, not the configuration that governed the initial write. Any parity fix
must correct both entry points.

Per ADR 0001's source hierarchy, this is a `TS != Spec` divergence, but in the
opposite direction from the usual parity case: here the draft is the authority
and current TypeScript is the side that diverges. ADR 0010 classifies the
`Modules` wire vocabulary and `Module*` error spellings as `enbox-parity`; that
classification covers wire spelling, not this temporal admission rule.

## Decision

1. **`enbox-rust-core` stays draft-faithful.** For an update, the module
   definition, rule set, type definition, and encryption policy that governed
   the retained initial write remain the governing configuration. A newer
   module configuration does not retroactively re-govern an existing record's
   update admission. For an initial write the governing configuration is the
   one active at the write's own `messageTimestamp`, the reading argued in
   Context from `spec.md:1530`/`:1773`; a configuration installed later does
   not govern a backdated new write.
2. **Current TypeScript Enbox is documented as diverging here**, rather than
   being treated as the parity target for this rule. Rust parity work must not
   "fix" this by adopting incoming-message-time resolution without an explicit
   decision to do so.
3. **Contract classes stay separate.** "A write must satisfy the resolved type
   definition" follows from `DWN-PROTO-001` and is resolved at the governing
   timestamp (`DWN-PROTO-004`). The
   `ModuleAuthorizationInvalidType`, `ModuleAuthorizationInvalidSchema`, and
   `ModuleAuthorizationIncorrectDataFormat` reply spellings are `enbox-parity`
   (`ENBOX-ERR-001`, ADR 0010 §3) and are never promoted to normative DWN
   requirements.

## Consequences

- When a module type's `schema` or `dataFormats` changes between an initial
  write and an update, Rust and current TypeScript Enbox can disagree on
  admission: TypeScript validates the update against the newer type definition,
  Rust against the one that governed the initial write. The same disagreement
  already reaches rule sets, `encryptionRequired`, and key agreement, because
  those also come from the timestamp-resolved configuration.
- Cross-implementation fixtures that compare these outcomes must be labelled
  implementation-parity for the TypeScript result and must state which source's
  semantics they pin. A fixture that only asserts the draft rule is normative
  conformance.
- Rust currently resolves the configuration at the governing timestamp but does
  not yet compare descriptor `schema`/`dataFormat` against the resolved type
  definition; it rejects only undeclared module paths/types
  (`ModuleAuthorizationInvalidType`). Adding that comparison must use the
  governing timestamp established here, not the incoming update timestamp.
- If `dwn-spec` later rewrites the governing-timestamp rule, this ADR is
  reviewed against the new draft text rather than silently amended.

## Alternatives considered

- **Match current TypeScript Enbox (incoming message timestamp).** Rejected:
  it would abandon the draft rule for updates without a documented semantic
  reason, and the draft explicitly names the initial write's timestamp.
- **Treat this as part of the ADR 0010 `Modules` parity decision.** Rejected:
  ADR 0010 decides wire vocabulary and error-code spelling; it does not decide
  which configuration version governs an admission, and folding the two would
  hide a genuine spec divergence behind a naming decision.
- **Pick whichever configuration is newest at read time.** Rejected: it makes
  admission depend on unrelated later configuration installs and breaks the
  requirement that arrival/install order does not decide outcomes.

## Related

- `decisions/0001-source-hierarchy.md`, `decisions/0010-protocols-to-modules-parity.md`
- `dwn/protocols.md`, `enbox/authorization.md`, `conformance/protocols-and-authorization.md`
- `DWN-PROTO-001`, `DWN-PROTO-004`, `ENBOX-ERR-001`
- `enboxorg/dwn-spec` `spec/spec.md`: Protocol Authorization Evaluation, Protocol Types
- `enboxorg/enbox` `packages/dwn-sdk-js/src/core/module-authorization.ts`
- `crates/dwn-rs-core/src/handlers/records/common.rs`, `crates/dwn-rs-core/src/handlers/records/policy.rs`
