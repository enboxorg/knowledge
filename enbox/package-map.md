---
domain: enbox
kind: implementation
repositories:
  - enboxorg/enbox
  - enboxorg/enbox-rust-core
upstream-baseline: 1d02b19555f256ecb9f7df5a47048425c549a6d7
reviewed: 2026-11-30
---

# Package Map

## TypeScript reference

Relevant current Enbox packages include:

- `@enbox/dwn-sdk-js`: DWN interfaces, handlers, authorization, storage controller, encryption control, schemas.
- `@enbox/agent`: identity/runtime state, durable-feed sync orchestration, endpoint resolution, sessions and caches.
- `@enbox/dwn-clients`: JSON-RPC/HTTP/WS client framing and transport behaviour.
- `@enbox/dwn-server`: server transport, replicated apply, subscriptions, delivery service and rate limiting.
- `@enbox/modules`: current standard module definitions consumed by agent/runtime features; the legacy `@enbox/protocols` package was removed by the Modules cutover. Wire Modules vocabulary follows ADR 0010.
- `@enbox/connect`, `@enbox/auth`, `@enbox/dids`, `@enbox/local-node`: adjacent identity/session/discovery surfaces.

## Rust workspace

`enbox-rust-core` is split roughly into:

```text
crates/
  dwn-rs-core/
    auth/
    dwn/
    encryption/
    events/
    filters/
    handlers/
    interfaces/
    permissions/
    runtime/
    stores/
    sync/

  dwn-rs-agent/
    agent/      (identity, vault key lifecycle, secret-store traits)
    auth/       (tenant registration/setup, legacy connect/delegate helpers)
    stores/     (DWN-backed identity/DID/key/data stores)
    dwn/        (verified remote access, read-through and module caches)
    session/    (guarded lifetimes; PR 370 reference revision)
    permissions/ (generic API and catalog; PR 370 reference revision)
    sqlite secret-store backend (feature `sqlite`)

  dwn-rs-stores/
    sqlite-backed stores
    native node assembly

  dwn-rs-remote/
    legacy/remote transport pieces

  enbox-ffi/
    native/mobile bindings
```

The core handlers are grouped by interface:

```text
handlers/
  messages/
  modules/
  records/
```

## Generic runtime reference status

`enbox/agent-runtime.md` records the reviewed implementation in Rust PR 370,
at `e37cd466de9030e100f65eddccd8f455cfdf9f09`, against the upstream pin above.
Its `session/` and `permissions/` entries describe that reference revision, not
a claim of merge or completed headless authentication. Durable local auth and
revocation-retry bindings remain #312, Connect policy remains #193, and broad
FFI/cross-runtime closure remains #314. Host providers, UI and scheduling stay
outside the generic runtime. `agent-vault.md` retains its separately reviewed
vault provenance; this package-map refresh does not rebaseline every page.

## Important ownership boundaries

- `handlers/records/common.rs` currently carries substantial shared Records validation/admission logic.
- `permissions/mod.rs` carries a large portion of Permission Grant authorization.
- store traits live in core; SQLite implementations live in `dwn-rs-stores`. Exception: agent secret/key backend traits (`SecretStore` and related seams) live in `dwn-rs-agent`; the `agent_secrets` schema is currently defined by the `dwn-rs-stores` migration.
- Agent identity, tenant registration/setup and legacy connect helpers live in `dwn-rs-agent` (`agent/`, `auth/`); stores and verified DWN access live there too. The reviewed runtime reference adds `session/` and `permissions/` without moving grant admission out of core. `dwn-rs-core` no longer carries `identity/`.
- Dependency direction is `dwn-rs-agent` → `dwn-rs-stores`, never the reverse; this is load-bearing for vault and DWN-backed-store work, where secret-schema and file ownership get revisited.
- durable feed ownership belongs to the message store; the event-log adapter observes that feed rather than maintaining a second authoritative history.
- sync orchestration should move toward the durable-feed model owned by `MessagesQuery`/`MessagesSubscribe`, not legacy `MessagesSync`/`StateIndex`.

## Refactoring caution

Large modules are a maintainability concern, but behavioural parity and conformance tests should be pinned first. Refactors should preserve the same externally observable invariants rather than combine structural cleanup with protocol changes.