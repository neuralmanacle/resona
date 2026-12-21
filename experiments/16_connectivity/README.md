# USB audio, Bluetooth, conferencing application and latency

Status: **planned — no results collected**.

## PeopleLink relevance
PL-01 PL-23 PL-26 — UVC35B, Quadro, Alpha, soundbars.

## Procedure
- Home: on Mac inspect Audio MIDI Setup and record negotiated input/output sample rates and channels. Compare wired audio and Bluetooth headset call vs media mode using same signal; capture known stimulus locally and remotely if authorized. Use cross-correlation on synchronized recordings or loopback and distinguish acoustic travel, buffering and codec delay. Repeat 10 times; report median/p95, jitter and dropouts. If clocks differ, estimate drift or report round-trip only. Test mute, reconnect, host sleep/wake at safe volume.
- DUT: compare USB, Bluetooth and dongle where documented; measure negotiated profile/rate, capture band, receive quality, reconnection and full-duplex operation on approved conferencing software. Record host enhancements; test app processing enabled/disabled only where exposed. Separate UAC and UVC; video lip-sync needs common timestamp reference.
- Lab: audio analyzer and timestamped capture/test endpoints, controlled RF/network conditions and approved host matrix; measure latency, dropouts and channel/format compatibility.
- Output: format/profile table, latency distribution and reconnection log; no codec guessed from marketing.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
