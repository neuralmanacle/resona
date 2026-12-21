# Professional DSP analog/digital audio and matrix routing

Status: **planned — no results collected**.

## PeopleLink relevance
PL-01 PL-17 PL-18 PL-19 PL-20 PL-21 — Pro Audio DSP 12 Channel, CM Pro, All-in-One.

## Procedure
- Home: implement a virtual 12×6 mixer; inject orthogonal tones or isolated impulses, verify routing, channel gain, mute, summing headroom, crosstalk as numerical leakage, and independent local/remote mix-minus (no far end returned to itself). Build HP/LP, seven-band PEQ approximation, limiter, compressor/gate and gain-sharing automatic mixer. Plot transfer response, threshold/ratio and transient timing; avoid numerical clipping. Compare 32/48 kHz Nyquist and resampling.
- DUT: use official config interface, save baseline preset, map 8 mic+4 line to 6 outputs on approved device. Verify expected routes, metering, filters, processing, mute/restore and reference routing after reboot. Do not use arbitrary RS-232 commands or change installed system settings.
- Lab: qualified bench with balanced audio analyzer/interface rated for expected voltages; controlled load and +4 dBu stimulus where specified, calibrate loopback floor. Measure response, THD+N residual over defined bandwidth, gain, input/output headroom, dynamic range, noise, crosstalk and latency. Confirm 32 kHz vs 20 kHz path discrepancy before pass/fail. Handle 48 V phantom only with compatible, approved equipment and power off connections.
- Output: routing truth table, filter curves, compression plots, electrical test table and uncertainty.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
