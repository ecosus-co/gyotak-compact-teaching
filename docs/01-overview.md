# 01 — Overview: the problem, and the two-contract split

## The problem

A fish producer makes claims: *this came from this region, on this day.* Today those
claims are trust-based. In a world where **AI agents (A2A)** increasingly do the buying
and settling, "trust me" is not a machine-readable input — an agent needs to **verify**.

The hard constraint is privacy:

> Prove origin **without revealing the exact fishing spot.**

The exact GPS coordinates of a good fishing ground are a real competitive asset.
Publishing them to prove provenance would be self-defeating.

## How GYOTAK splits the problem across two contracts

These two contracts represent two points on the same design journey. Reading them
together is the lesson.

### `gyotak-catch` — commit the secret, don't reveal it

The first, simpler contract. The exact coordinates go in as a **private witness** and
never reach public state. What's published is only a **hash** of the coordinates
(`gpsHash`), alongside species, a region **label**, a timestamp, and a photo hash.

This gives you tamper-evidence — the producer is immutably bound to a `gpsHash` — but
it does **not** prove the coordinates fall inside the claimed region. The region is a
self-declared label. (This is the honest limitation; see `02-catch-design.md`.)

### `gyotak-komon` — prove "inside the region," reveal only the boolean

The contract that closes the gap. Same private coordinates, but now the circuit runs a
**range proof**: it asserts the witnessed point lies inside a public bounding box
(`latMin/latMax`, `lngMin/lngMax`) and discloses **only the boolean outcome** — never
the coordinate values. It also offers a **two-mode privacy switch** (`privacyMode`):

- **shielded (0):** coordinates stay secret; only "inside the box" is proven.
- **disclosed (1):** coordinates are also published in the clear.

Crucially, the range proof runs in **both** modes, and the circuit *forces* the mode —
you can't claim one and do the other. See `03-komon-range-proof.md`.

## The takeaway

`gyotak-catch` teaches the **commitment** pattern (hide a value, bind it immutably).
`gyotak-komon` teaches the **selective-disclosure range proof** (prove a property of a
hidden value, reveal nothing else). Most producers' *prove-it-without-exposing-it*
problems are some combination of these two.
