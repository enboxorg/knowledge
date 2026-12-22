# DWN and Enbox Invariants

`invariants/` is a machine-readable index of high-value rules that humans and agents should be able to cite while reasoning about DWN behaviour.

The files are JSON arrays. Every invariant has:

- `id` — stable identifier; do not recycle it for a different meaning;
- `statement` — compact assertion;
- `contract` — the source class the assertion belongs to;
- `sources` — knowledge pages that explain/support it;
- `related` — optional tests, implementation pages, ADRs, or tracked issues;
- `revisions` — optional list of refinements that kept the ID, each with `date`, `previous` statement, and `summary`;
- `source_notes` — optional map from a source path to why it is cited, for sources that do not themselves state the invariant.

See `maintenance/freshness.md` for when a statement change keeps its ID.

## Contract classes

- `normative` — derived from the DWN draft/spec knowledge layer.
- `enbox-parity` — current TypeScript Enbox behaviour used as the Rust parity target where documented.
- `implementation-contract` — architecture-neutral property required of a correct engine implementation.
- `external-spec` — behaviour governed outside both the DWN draft and Enbox: DID Core, DID methods, BEPs, RFCs, and wire protocols. Sources cite the external specification plus the deployed implementation that anchors it; an `external-spec` invariant must never be presented as normative DWN semantics or as Enbox-owned behaviour.

An `enbox-parity` invariant must not be silently promoted to normative DWN behaviour. If draft and current Enbox semantics converge later, update the contract/source references deliberately while keeping the stable ID when the statement itself remains equivalent.

## Files

- `records.json`
- `errors.json`
- `authorization.json`
- `protocols.json`
- `sync.json`
- `identity-encryption.json`
- `did-dht.json`
- `agent-vault.json`
- `agent-runtime.json` — guarded sessions, credential isolation, grant selection and catalog races
- `connect.json` — Connect handshake, approval, SAS and app lifecycle rules

## Usage

When reviewing code or answering a design question, prefer statements like:

> `DWN-AUTH-002`: protocol authorization evaluates the semantic Author, which may differ from the Signer when valid author delegation is used.

rather than relying on a vague memory of a long document.

The metadata validator checks JSON syntax, required fields, allowed contract classes, source existence, `revisions`/`source_notes` shape, and global ID uniqueness. The advisory semantic check (`tools/check_invariant_semantics.py`) judges statement changes and source support.
