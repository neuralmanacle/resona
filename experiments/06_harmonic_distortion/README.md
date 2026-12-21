# Harmonic distortion

Status: **planned — no results collected**.

**Question:** How does measured harmonic distortion vary with playback level?

1. Play steady sinusoidal tones at several comfortable levels, avoiding clipping and excessive output.
2. Capture repeated recordings with gain fixed. Isolate steady segments and estimate the fundamental and resolved harmonics.
3. Calculate THD = sqrt(sum of squared harmonic RMS amplitudes)/fundamental RMS amplitude. Specify included harmonics, bandwidth and noise limitations; distinguish THD from THD+N.
4. Attribute results to the complete chain unless individual components are independently isolated.

**Deliverable:** THD versus relative playback setting and spectra.

## Trial log

Record session ID, hardware, room, signal settings, calibration, trial filenames, anomalies and analysis parameters. See [methodology](../../docs/methodology.md).

## Results

Pending actual execution.

## PeopleLink role-preparation extension (PL-06 PL-09 PL-18)

Study Pro DSP THD+N claims and transducer distortion; for bench electrical THD+N use calibrated residual with fundamental removed and specified bandwidth; for home acoustic THD note entire chain. Keep loudness comfortable.

Evidence tiers: home proxy/simulation; authorized actual DUT; calibrated lab where necessary. See [product atlas](../../docs/peoplelink/product-atlas.md), [validation matrix](../../docs/peoplelink/validation-matrix.md), and [test record](../../templates/test-record.md).
