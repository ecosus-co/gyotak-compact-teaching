# 03 — `gyotak-komon`: prove "inside the region," reveal only the boolean

This is the headline contract — the *prove-it-without-revealing-it* circuit the
Midnight engineers asked to study. Read this alongside
[`../src/gyotak-komon.compact`](../src/gyotak-komon.compact).

## The range proof

The exact coordinates come in as a private witness. The declared region is a public
bounding box (`latMin/latMax`, `lngMin/lngMax`, all public circuit parameters). The
circuit proves the point lies inside the box and **discloses only the boolean outcomes**:

```
// bounds sanity
assert latMin <= latMax
assert lngMin <= lngMax

// range proof: discloses only the boolean (which must be true),
// never the coordinate values themselves
assert disclose(gps[0] >= latMin)   // latitude  >= lower bound
assert disclose(gps[0] <= latMax)   // latitude  <= upper bound
assert disclose(gps[1] >= lngMin)   // longitude >= lower bound
assert disclose(gps[1] <= lngMax)   // longitude <= upper bound
```

A verifier (or an agent) learns **"the point is inside this box"** and nothing more
precise. The producer reveals the *region*, never the *spot*.

### Why a box, not a polygon

A rectangle in (lat, lng) is the cheapest membership shape: four range comparisons.
Real coastlines aren't rectangles, but the legally/commercially meaningful unit is
usually an administrative region, which a bounding box approximates well. Keeping the
shape simple keeps the circuit small and easy to reason about. Tighter regions later =
intersect multiple boxes or move to a polygon, at a real cost in circuit size.

## The two-mode privacy switch (`privacyMode`)

`komon` exposes a `privacyMode` flag, recorded on-chain (tamper-proof) and validated to
be `0` or `1`:

| Mode | `privacyMode` | `lat`/`lng` published | `gpsHash` | Range proof |
|------|---------------|-----------------------|-----------|-------------|
| **shielded** | `0` | `0` (coordinates hidden) | yes | yes — only "inside the box" is disclosed |
| **disclosed** | `1` | real coordinates (plaintext) | yes | yes — same proof still runs |

Two things worth highlighting for students:

1. **The range proof runs in *both* modes.** Even in `disclosed` mode, the contract
   still proves the point is inside the box — disclosure and verification are
   independent.
2. **The circuit forces the mode, so neither side can cheat.** Compact has no ternary
   operator, so the contract uses a **multiplication trick** to branch:

   ```
   sel    = privacyMode            // 0 or 1
   latOut = gps[0] * sel           // pm=0 -> 0 ;  pm=1 -> real latitude
   lngOut = gps[1] * sel           // pm=0 -> 0 ;  pm=1 -> real longitude
   ```

   - Claim `shielded` but try to reveal coordinates → impossible (`sel = 0`, so the
     published `lat/lng` are forced to `0`).
   - Claim `disclosed` but try to hide coordinates → impossible (`sel = 1`, so the
     published `lat/lng` are forced to the real values).

   The `privacyMode` value itself is on-chain, so the mode that was used can't be
   rewritten after the fact.

## What is public vs. private (komon)

| Data | shielded (pm=0) | disclosed (pm=1) |
|------|-----------------|-------------------|
| exact `lat`/`lng` | hidden (witness only; published as `0`) | published in cleartext |
| `gpsHash` (hash of coords) | public | public |
| range-proof result ("inside the box") | public (the assert passing *is* the proof) | public |
| box bounds (`latMin/Max`, `lngMin/Max`) | public (circuit params) | public |
| `region` label | public | public |
| `privacyMode` | public (`0`) | public (`1`) |
| `komonCommit` (per-item fingerprint), `photoHash`, timestamp | public | public |
| owner-key check | discloses only a `true/false` (key matches owner) | same |

## Why this is the interesting teaching artifact

It is a compact, real, mainnet-adjacent example of **selective disclosure**: prove a
useful property of a secret (it's in this region), optionally reveal the secret itself,
and make the choice itself tamper-evident — all without a ternary, using only asserts
and one multiplication trick.
