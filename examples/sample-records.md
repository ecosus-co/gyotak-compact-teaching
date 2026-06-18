# Examples — worked records

Uses only already-public data so it can live safely in a teaching repo.

## `gyotak-catch` — a provenance record

```
Species : weight
─────────────────────
Hishi-Kaiwari : 18.5
Umadsura-Aji  : 30
Koro-Dai      : 19
```

| Layer | Content |
|-------|---------|
| Private witness (hidden) | exact GPS lat/lng of the catch; owner secret key |
| Public — `gpsHash` | hash commitment of the coordinates |
| Public — `region` | declared region label |
| Public — `fishManifest` | the species/weight tokens above (ASCII, `Vector<10, Bytes<32>>`) |
| Public — `photoHash` | SHA-256 of the catch photo |
| Public — timestamp | recording time |

What a verifier can confirm: the record exists, at this time, bound to this `gpsHash`
and photo hash. What they **cannot** learn: the exact coordinates. What is **not**
proven here: that the coordinates are inside the region (that's `komon`).

## `gyotak-komon` — the same catch, with a region proof

**shielded mode (`privacyMode = 0`):**

| Published | Value |
|-----------|-------|
| range-proof result | ✅ "inside the declared box" (booleans all true) |
| `lat` / `lng` | `0` / `0` (coordinates hidden) |
| `gpsHash`, `region`, `privacyMode`, `committedAt` | public |

→ A buyer/agent confirms the catch is inside the region **without** learning where.

**disclosed mode (`privacyMode = 1`):**

| Published | Value |
|-----------|-------|
| range-proof result | ✅ still proven |
| `lat` / `lng` | real coordinates (cleartext) |

→ Same proof, but the producer has *chosen* to also publish the exact point. The circuit
forces consistency: the mode on-chain matches what was actually disclosed.

## On-chain reference

- `gyotak-catch` mainnet v2: `5f87dd3078d5938ae83a54161e549ee9f3e1a6ebd7640a527f0d674fb43741f7` (block `1106629`)

> Illustrative only. The authoritative sources are the `.compact` files in
> [`../src/`](../src/).
