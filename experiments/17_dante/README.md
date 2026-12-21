# Dante, network audio, PoE and clocking

Status: **planned — no results collected**.

## PeopleLink relevance
PL-24 PL-25 — AOE 128/R32, Dante DSP/USB adapter/ceiling speakers.

## Procedure
- Home/simulation: model 48 kHz PCM frames, packet timestamps, clock drift, bounded jitter buffer, loss/reorder; vary receiver buffer and plot delay vs late drops. This is a generic network audio model, not a Dante implementation. Study Dante Controller subscriptions, PTP leader/follower, latency histogram, multicast/unicast, PoE budgeting.
- DUT (authorized isolated wired LAN): inventory compatible devices, switch/PoE budget and firmware; route 2×2 channels and verify remote vs local mixing; observe clock lock, subscription status, latency and errors in official software. Measure time from defined synchronized audio input to automatic-mix output including Dante; separate endpoint, receiving buffer and acoustic delay. Check reconnect following planned link/power cycle with approval. Do not alter production VLAN/QoS, inject malicious traffic or claim AV-over-IP measurements without actual equipment.
- Lab: synchronized transducers/analyzer, controlled switches/network load, clock and latency logs; measure p50/p95/max delay, loss/dropouts, recovery; compare 128 ≤25 ms and R32 <30 ms only with matched endpoint definitions.
- Output: routing diagram, synthetic jitter trade-off, authorized device logs and delay table.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
