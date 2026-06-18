# 05 — Trade-secret boundary: what to open-source, what to keep

The single most useful thing this repo can teach a producer is **where to draw the
line**. Open-sourcing your provenance/range-proof contracts is safe and valuable.
Open-sourcing the wrong adjacent thing can hand away your business.

Both contracts here (`gyotak-catch`, `gyotak-komon`) were scanned line-by-line before
release and confirmed clean to publish.

## ✅ Included (safe to publish)

- `gyotak-catch.compact` and `gyotak-komon.compact` — full sources.
- The hash-commitment design (catch) and the range-proof + `privacyMode` design (komon).
- On-chain data models and encodings.
- Already-public facts: mainnet contract addresses, block numbers, the defensive
  publication ID.

Why these are safe: the contracts' purpose is to be publicly verifiable. The sensitive
inputs they touch — **exact coordinates** and the **owner secret key** — are
structurally protected: both are *private witnesses* injected at runtime and never
appear as literals in the source. Publishing the circuit does not leak them.

## ❌ Deliberately NOT included (and why)

| Excluded | Why |
|----------|-----|
| `gyotak-temp-log` circuit + **any temperature threshold** | The flash-freeze temperature is a **trade secret**. The temp circuit only ever exposes PASS/FAIL on-chain — and even the *threshold* (°C / minutes) must never be published. |
| `gyotak-ratio-log` (blend-ratio) circuit | Reveals product/recipe structure. |
| Business app code (Worker / GAS / Pages) | Pricing logic, zone-shipping rules, admin UIs. |
| Customer database, order history | Personal/commercial data. |
| Any secret: API keys, wallet seeds, RPC tokens, `.claude.json` | The easiest accidental leak. See `.gitignore`. |

> Note on coordinates: the real GPS values are **not** in these sources — they enter
> only as a runtime witness. The `"Pranburi"`-style strings in the code are **region
> labels / examples**, not coordinates.

## A reusable checklist for the next producer

Before publishing *your* contract, ask of every file:

1. **Is this input meant to be verified by outsiders?** If yes (region, timestamp,
   species), it can be public. If it's an asset only you should hold (exact location,
   thresholds, recipe, customer list), it must not be.
2. **Does the circuit already hide the sensitive value?** If the secret only enters as a
   private witness and never reaches public state (as with the coordinates and owner key
   here), the circuit is safe to publish.
3. **Is there a threshold/parameter that *is* the trade secret?** Publish the *structure*
   (e.g. PASS/FAIL or range-proof logic) but never the actual protected number.
4. **Did you scan for secrets?** Keys, seeds, `.env`, tokens, config files. Use a
   `.gitignore` and a pre-commit secret scan. (Both contracts in this repo were scanned
   before release.)

The rule of thumb: **publish the proof, keep the asset.** `komon` is the clean example —
it proves region-membership while the exact spot stays secret. `gyotak-temp-log` is the
cautionary one — the same techniques, but wrapped around a number you must never print.
