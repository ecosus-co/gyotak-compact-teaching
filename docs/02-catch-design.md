# 02 — `gyotak-catch`: commit the coordinates, don't reveal them

`gyotak-catch` is the simpler of the two contracts. Its job is to record a catch's
provenance immutably while keeping the exact fishing spot secret.

## The witness / public split

| Role | Value | Notes |
|------|-------|-------|
| **Private witness** | exact GPS coordinates (`getGpsCoords(batchId)`) | Never written to public state; used only inside the circuit. |
| **Private witness** | owner secret key (`localSecretKey()`) | Used for ownership auth; never published. |
| **Public state** | `gpsHash` | A hash of the coordinates — a commitment, not the coordinates. |
| **Public state** | region label (`Bytes<32>`) | A human-readable label (e.g. "Pranburi"), supplied by the caller. |
| **Public state** | `fishManifest` (`Vector<10, Bytes<32>>`), timestamp, `photoHash` | Species/weight tokens, time, and a SHA-256 of the catch photo. |

## What it proves — and what it does not

✅ **It proves:** the producer is immutably bound to a specific `gpsHash` and the
attached record. The record can't be silently rewritten later.

❌ **It does NOT prove:** that the coordinates fall inside the declared region. There is
**no range proof in `gyotak-catch`.** The `region` field is a self-declared label that
the contract stores but does not verify against the coordinates.

> This is stated plainly because it's the easy thing to over-claim. If you need to
> *prove* region membership, that's `gyotak-komon` (see `03-komon-range-proof.md`), not
> this contract.

## Why a hash commitment is still useful

Even without a range proof, committing `gpsHash` on-chain is valuable:

- The exact spot stays secret (only its hash is public).
- The producer can later *reveal* the coordinates to a specific counterparty and let
  them re-hash and check against the on-chain `gpsHash` — proving "these are the
  coordinates I committed to at the time," without having published them to the world.
- It is the minimal building block the range proof in `komon` builds on.

## Coordinate encoding (shared with komon)

Coordinates aren't integers, and circuits work over a field, so they're stored as
scaled integers with an offset to stay unsigned:

```
stored_lat = round(latitude  * 1e7) + 2^31
stored_lng = round(longitude * 1e7) + 2^31
```

The `* 1e7` keeps ~centimeter precision as an integer; the `+ 2^31` offset shifts
negative coordinates into the unsigned range. Pick this scheme once and use it
everywhere — witness, stored values, and (in komon) the box bounds — so comparisons
stay exact. Off-by-scale / off-by-offset bugs are the easy mistake here.
