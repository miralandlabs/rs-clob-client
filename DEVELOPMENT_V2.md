# CLOB V2 development worktree

This repository is a **second clone** of `rs-clob-client`, dedicated to **Polymarket CLOB V2** changes (EIP-712 exchange domain v2, new `Order` fields, `https://clob-v2.polymarket.com` testing).

- **Upstream reference:** [Polymarket/rs-clob-client](https://github.com/Polymarket/rs-clob-client) (crates.io: `polymarket-client-sdk`).
- **Wire/signing spec:** [Migrating to CLOB V2](https://docs.polymarket.com/v2-migration).
- **Behavior references (optional):** `../clob-client-v2` (TypeScript), `../py-clob-client-v2` (Python).

## Suggested git workflow

```bash
git checkout -b feature/clob-v2-signing
# implement V2; push to your fork; open PR upstream when ready
```

## Point Polystrike at this path (while developing)

In `polystrike` workspace `Cargo.toml` (or `[patch.crates-io]`):

```toml
polymarket-client-sdk = { path = "../polymarket/rs-clob-client-v2", features = ["clob", "ctf", "gamma", "ws", "tracing"] }
```

(Adjust the relative path from your `polystrike` checkout.)

## Naming

- **Directory `rs-clob-client-v2`:** matches your other `*-v2` repos and signals intent; the **Rust crate name** stays `polymarket-client-sdk` until you intentionally rename and publish a forked crate.
