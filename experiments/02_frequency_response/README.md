# Frequency response

Status: **planned — no results collected**.

**Question:** How does the measurement chain respond across frequency?

1. Fix loudspeaker, microphone position and orientation; note distance and room.
2. Use REW or a known sweep and capture the response, keeping gains fixed and avoiding clipping.
3. Repeat at least three times. Use sweep deconvolution or a suitable transfer-function estimate; do not treat a raw recording spectrum as frequency response.
4. Plot relative magnitude vs logarithmic frequency using the same normalization and smoothing; restrict interpretation to reliable bandwidth.

**Deliverable:** response plot, repeatability and likely resonances; full-chain limitations.

## Trial log

Record session ID, hardware, room, signal settings, calibration, trial filenames, anomalies and analysis parameters. See [methodology](../../docs/methodology.md).

## Results

Pending actual execution.

## PeopleLink role-preparation extension (PL-02 PL-17)

Target Quadro, UVC35B, AIO Alpha and Pro DSP. Test send and receive paths independently. Use separate calibrated stimulus/capture for mic and speaker in lab; home proxy is the whole chain. Document tolerance rather than treating bandwidth endpoint as flatness.

Evidence tiers: home proxy/simulation; authorized actual DUT; calibrated lab where necessary. See [product atlas](../../docs/peoplelink/product-atlas.md), [validation matrix](../../docs/peoplelink/validation-matrix.md), and [test record](../../templates/test-record.md).
