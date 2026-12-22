# Enbox Implementation Knowledge

Agent runtime references: `agent-vault.md` (vault/key lifecycle) and
`agent-runtime.md` (generic sessions, permissions, caches and host boundaries).
Connect references: `connect.md` (Connect handshake, approval and lifecycle semantics).

This directory maps DWN semantics onto the current Enbox implementations.

Implementation pages should distinguish:

- current `enboxorg/enbox` TypeScript behaviour,
- current `enboxorg/enbox-rust-core` behaviour,
- known parity gaps,
- intentional divergence from the DWN draft.

Where possible, record the reviewed upstream commit and link the owning GitHub issue for non-parity behaviour.
