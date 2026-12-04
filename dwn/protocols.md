---
domain: dwn
kind: normative
spec: https://dwn-spec.pages.dev/
spec-reviewed: 2026-12-03
---

# Protocols

## Purpose

A DWN Protocol defines application-specific Record structure, type constraints, authorization rules, roles, delivery behaviour, and encryption policy.

A protocol definition is installed through `ProtocolsConfigure` and governs Records that declare its protocol URI.

## Structure and types

Protocol definitions describe:

- `types` — schemas/data formats and type-level constraints,
- `structure` — allowed protocol paths and nested Records,
- rule directives such as `$actions`, `$role`, `$size`, `$tags`, `$immutable`, `$squash`, `$delivery`, `$recordLimit`, `$keyAgreement`, and encryption requirements,
- `uses` / `$ref` for cross-protocol composition.

A Record at a protocol path must satisfy both the type definition and the structural/rule-set constraints that govern that path.

Within a type definition, the structural constraint is normative: a Record must
satisfy the resolved type definition. Current Enbox (`verifyType`) realizes the
comparison as exact descriptor `schema` equality against the declared `schema`,
`dataFormats` membership for the descriptor `dataFormat`, and treats an omitted
`schema` or `dataFormats` as unconstrained; the draft does not specify the
comparison mechanics. At admission, no schema document is fetched or applied to
payload data: `schema` identifies a schema, it does not validate the payload.

A `$ref` position resolves its type definition from the referenced protocol's
`types` map, not from the composing protocol's.

## Authorization rules

`$actions` define which semantic actors may perform operations such as create, update, co-update, delete, co-delete, prune, read, or squash.

Actor selectors may refer to:

- the Record author,
- the Record recipient,
- anyone,
- protocol roles,
- an actor associated with another Record path through `of`.

Protocol authorization evaluates the effective **Author**, not merely the cryptographic Signer. Author delegation can therefore make a delegate act semantically as the grantor where delegation permits it.

## Roles

A `$role` path represents role-assignment Records. Role invocation is context-sensitive: possessing a role outside the relevant protocol context must not authorize unrelated Records.

Role records are authorization capabilities and must be handled carefully by visibility/retention features. Current Enbox, for example, forbids `$recordLimit` on `$role` paths; see the linked spec convergence work rather than assuming draft and implementation semantics are identical.

## Temporal governance

Protocol configuration is temporal state. A Record is validated against the protocol configuration that governs the relevant Record timestamp, not blindly against whatever protocol version is newest today.

The governing timestamp differs by operation. For a new Record it is the
operation's own timestamp — the consistent reading of the draft's
temporal-governance text, not "whatever configuration is newest"; for an update
to an existing Record it is the **initial write's** `messageTimestamp`
(`decisions/0011-governing-timestamp-divergence.md`). The configuration selected
is the one with the greatest `messageTimestamp` at or before that governing
timestamp.
Installing a newer configuration therefore does not retroactively change the
rules, type definition, or encryption policy applied to updates of Records that
already exist.

This matters for:

- replicated historical Records,
- updates to long-lived Records,
- protocol migrations,
- cross-protocol references,
- encryption policy.

Implementations must retain enough protocol configuration history to resolve the governing version deterministically.

## Cross-protocol composition

`uses` maps an alias to another protocol URI. `$ref` allows a position in one protocol to refer to structure/types from another protocol.

Composition turns protocol resolution into a graph rather than one self-contained tree. Runtime code may need to resolve:

- parent Records that belong to another protocol,
- cross-protocol roles,
- `of` actor references,
- encryption audiences/key agreements,
- replication dependencies.

Namespaces do not simply merge across a `$ref`; the referenced position and children can have different governing protocol/type sources.

### Parent ancestry

A child's structural parent is proven by the parent's **retained initial write**
in the expected protocol, not by the parent's current liveness. A soft
`RecordsDelete` does not remove ancestry: a child may be written under a
soft-deleted parent and stays addressable by its own Record ID, protocol path,
and context, while the parent itself reads as absent. A `prune` delete removes
ancestry, because prune is the explicit subtree-removal operation; a child of a
pruned parent is terminal and unrepairable. Roles and grants are separate
concerns and remain current-state, so revocation still wins.

See `decisions/0007-retained-parent-ancestry.md`.

## Encryption policy

Protocols can require encryption and define key-agreement policy. Encryption policy belongs to protocol semantics, while actual decryption key distribution is a separate capability lifecycle.

Do not equate:

```text
protocol authorizes read
```

with:

```text
reader possesses decryption material
```

Both may be required for useful access.

## Delivery and limits

Protocol directives can affect how Records are delivered or selected for visibility. Current TypeScript Enbox and the draft have known divergences around some directives, particularly `$recordLimit`; implementation docs must link the corresponding `dwn-spec` issue instead of presenting one behaviour as universally normative.

## Common traps

- Do not evaluate historical Records only against the newest protocol configuration.
- Do not resolve an update's governing configuration at the incoming message timestamp; the draft uses the initial write's `messageTimestamp` (`decisions/0011-governing-timestamp-divergence.md`).
- Do not fetch or apply a schema document to payload data at admission; `schema` is an identifier there. A decrypting recipient must still validate the plaintext against it.
- Do not treat a protocol role as globally valid outside its context.
- Do not resolve cross-protocol parents using a same-protocol-only query.
- Do not treat a soft-deleted parent as unusable ancestry; only `prune` removes ancestry.
- Do not assume draft directive semantics exactly match current Enbox without checking known divergence issues.
- Do not merge authorization policy and encryption key possession into one concept.
