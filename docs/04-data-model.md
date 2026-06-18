# 04 — Data model: on-chain encoding

## `gyotak-catch` public state

| Field | Type | Purpose |
|-------|------|---------|
| `gpsHash` | `Bytes<32>` | hash commitment of the witnessed coordinates |
| `region` | `Bytes<32>` | self-declared region label |
| `fishManifest` | `Vector<10, Bytes<32>>` | up to 10 ASCII slots: species/weight tokens |
| `photoHash` | `Bytes<32>` | SHA-256 of the catch photo (image stored off-chain) |
| timestamp | integer | when the catch was recorded |

### `fishManifest` encoding

Species and weight are written as **plaintext ASCII**, packed into a fixed
`Vector<10, Bytes<32>>` — up to 10 slots, each 32 bytes, one short token per slot,
unused slots empty. Plaintext is deliberate: provenance data is meant to be read by
anyone (including an agent), so there's no reason to encrypt species or weight. The one
value that *is* protected — the exact coordinates — never enters public state.

Worked example (the first real record inscribed on mainnet):

```
Hishi-Kaiwari : 18.5
Umadsura-Aji  : 30
Koro-Dai      : 19
```

→ three 32-byte ASCII slots inside the `Vector<10, Bytes<32>>`, the rest empty.

## `gyotak-komon` record (`KomonRecord`)

| Field | Type | shielded (pm=0) | disclosed (pm=1) |
|-------|------|-----------------|-------------------|
| `komonCommit` | `Bytes<32>` | public (per-item fingerprint) | public |
| `photoHash` | `Bytes<32>` | public | public |
| `region` | `Bytes<32>` | public (label, e.g. "Pranburi") | public |
| `privacyMode` | `Uint<8>` | public (`0`) | public (`1`) |
| `gpsHash` | `Bytes<32>` | public (hash of coords) | public |
| `lat` | `Uint<32>` | `0` (hidden) | real latitude (plaintext) |
| `lng` | `Uint<32>` | `0` (hidden) | real longitude (plaintext) |
| `committedAt` | `Uint<64>` | public (timestamp) | public |

Plus the range-proof booleans (always public) and the box bounds
(`latMin/latMax`, `lngMin/lngMax`, public circuit parameters).

## Shared notes

- **Fixed sizes everywhere** (`Bytes<32>`, `Vector<10, …>`). Circuits want bounded,
  fixed-width data. Design records around fixed slots up front.
- **No in-place schema migration in Compact.** Changing an on-chain data structure means
  **redeploying at a new address** — that's why `gyotak-catch` went v1 → v2 rather than
  being upgraded.
- **Hash domain separation.** `komon` prefixes its hash inputs with a domain separator
  string so hashes from different contexts can't collide.
- **Block-time tolerance.** A `±600`-second window on `blockTime` is a deliberate
  security parameter (it bounds how stale a submitted timestamp may be); it is embedded
  in the already-public contract and is not a secret.
