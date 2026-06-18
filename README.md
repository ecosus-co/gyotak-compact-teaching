# gyotak — Compact Teaching Edition

Two production [Compact](https://docs.midnight.network/) contracts from **GYOTAK**, a
flash-frozen sashimi-grade fish business, extracted for study at the request of the
Midnight developer team.

This repo contains **only** the `.compact` contract sources and their circuit design.
None of the production business code (pricing logic, customer database, secrets,
Worker/GAS app) is included — see
[`docs/05-trade-secret-boundary.md`](docs/05-trade-secret-boundary.md).

> 本リポジトリは Midnight 開発チーム向けの**教材抽出版**です。`.compact` 本体と
> 回路設計のみを収録し、本番の業務コードは一切含みません。

---

## Two contracts, two jobs

| Contract | What it does | The teaching point |
|----------|--------------|--------------------|
| **`gyotak-catch`** | Records a catch's provenance. Hides the exact GPS coordinates (private witness), publishes only their **hash** plus species/region/timestamp/photo-hash. | A minimal **commitment** pattern: bind a secret value immutably on-chain without revealing it. **No range proof here.** |
| **`gyotak-komon`** | Proves a catch is **inside a declared region** *without revealing the coordinates*, via a ZK **range proof**, with a two-mode privacy switch. | The part the Midnight engineers asked to see: **prove "within the box," disclose only the boolean.** |

If you only read one file, read
[`docs/03-komon-range-proof.md`](docs/03-komon-range-proof.md) — that is the
"prove-it-without-revealing-it" circuit.

> ⚠️ **Honest scope note:** the range proof (proving the point is inside a region)
> lives in **`gyotak-komon`**, not in `gyotak-catch`. `gyotak-catch` only commits a
> hash of the coordinates. Don't conflate the two.

---

## Repository layout

```
gyotak-compact-teaching/
├── README.md
├── LICENSE                       ← Apache-2.0
├── NOTICE                        ← attribution + defensive-publication notice
├── .gitignore
├── src/
│   ├── gyotak-catch.compact      ← provenance (hash commitment)
│   └── gyotak-komon.compact      ← range proof + 2-mode privacy switch
├── docs/
│   ├── 01-overview.md            ← the problem, and how the two contracts split it
│   ├── 02-catch-design.md        ← catch: witness coords → gpsHash commitment
│   ├── 03-komon-range-proof.md   ← komon: the bounding-box range proof + privacyMode
│   ├── 04-data-model.md          ← record fields; public vs. private per mode
│   └── 05-trade-secret-boundary.md ← what is included vs. deliberately excluded
└── examples/
    └── sample-records.md
```

## Reading order

1. [`docs/01-overview.md`](docs/01-overview.md) — the *why*, and the two-contract split.
2. [`docs/03-komon-range-proof.md`](docs/03-komon-range-proof.md) — the headline ZK
   technique (read `src/gyotak-komon.compact` alongside it).
3. [`docs/02-catch-design.md`](docs/02-catch-design.md) — the simpler commitment pattern.
4. [`docs/04-data-model.md`](docs/04-data-model.md) — the on-chain encoding.
5. [`docs/05-trade-secret-boundary.md`](docs/05-trade-secret-boundary.md) — what a
   producer can safely open-source, and what they must not.

---

## On-chain reference (already public)

| Item | Value |
|------|-------|
| `gyotak-catch` mainnet (v2) | `5f87dd3078d5938ae83a54161e549ee9f3e1a6ebd7640a527f0d674fb43741f7` (block `1106629`, 2026-06-04) |
| `gyotak-catch` mainnet (v1) | `e88a2a00…` (2026-05-31) |
| Defensive publication | `ECOSUS-DP-2026-001` — perma.cc/J9GD-MRE5 |
| Technical report | gyotak-tr.pages.dev |

---

## Who built this

GYOTAK's entire stack — both contracts included — was built by a **non-engineer
founder** working with Claude (chat) for design and Claude Code for implementation, on
top of the official **Midnight Code Assistant** MCP. The hope is that this repo lowers
the bar for the next producer — across fisheries, agriculture, manufacturing, and
beyond — to ship their own verifiable-provenance contract.

## License

Apache License 2.0 — see [`LICENSE`](LICENSE). Apache-2.0 was chosen for its explicit
**patent grant / defensive-termination** terms, which align with the project's
defensive-publication strategy (ECOSUS-DP-2026-001).
