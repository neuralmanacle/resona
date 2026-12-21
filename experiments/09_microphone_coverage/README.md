# Microphone sensitivity, directional response and pickup coverage

Status: **planned — no results collected**.

## PeopleLink relevance
PL-03 PL-04 PL-05 PL-06 — Quadro, UVC 35B, AIO Alpha, conventional ceiling mic, R32.

## Procedure
- Home: fix speaker level and mic gain; move speaker on a marked semicircle/full circle at constant radius (e.g. 0.5 or 1 m). Record speech-like signal and quiet baseline every 30°, three repeats; compute band RMS and out-of-zone rejection relative to 0°. Repeat distance grid E03. Use polar/heatmap plots. Do not claim true free-field directivity if room reflections dominate.
- DUT: use matched source height, angle and far-end capture; repeat with built-in processing settings logged, and extension microphones where supported. Test mute/coverage zones and individual seats with constant source playback.
- Lab: calibrated reference sound source at 1 kHz/1 Pa, measure output voltage sensitivity (20log10(V/1 V) at 1 Pa) or digital sensitivity with defined reference; characterize self-noise/SNR, frequency response and overload with calibrated equipment per applicable method. Only qualified lab personnel perform high-level overload tests.
- Output: polar plot, distance/angle matrix, repeatability; compare only against correctly defined model claim.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
