# Room acoustics

Status: **planned — no results collected**.

**Question:** How do reflections and decay differ between recording conditions?

1. Capture a sweep in a stable room configuration and derive an impulse response (REW is suitable).
2. Inspect direct arrival, reflections and energy decay. Compare two positions or room conditions.
3. Estimate decay using a valid fitting range above the noise floor (e.g. T20, extrapolated from -5 to -25 dB). If insufficient dynamic range or diffuse-field assumptions fail, report the limitation instead of a confident RT60.
4. Document room dimensions and furnishings.

**Deliverable:** impulse response and decay plot, valid decay estimate if available.

## Trial log

Record session ID, hardware, room, signal settings, calibration, trial filenames, anomalies and analysis parameters. See [methodology](../../docs/methodology.md).

## Results

Pending actual execution.

## PeopleLink role-preparation extension (PL-14 PL-26)

Reference ceiling microphone/DSP and AOE arrays. Record direct and late decay, octave bands and C50 = 10 log10(energy 0–50 ms / energy after 50 ms) using valid IR. Repeat at multiple seats; compare room conditions before/after soft furnishings. Qualified lab follows ISO 3382-2.

Evidence tiers: home proxy/simulation; authorized actual DUT; calibrated lab where necessary. See [product atlas](../../docs/peoplelink/product-atlas.md), [validation matrix](../../docs/peoplelink/validation-matrix.md), and [test record](../../templates/test-record.md).
