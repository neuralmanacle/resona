# Signal generation and spectral verification

Status: **planned — no results collected**.

**Question:** Can the analysis pipeline recover known digital test signals?

1. Generate a 1 kHz sine, two-tone signal and logarithmic sweep at 48 kHz in Python or Ableton. Save PCM WAV with headroom (e.g. -18 dBFS sine peak).
2. Analyze the generated files before acoustic playback. Compare FFT peaks to known frequencies; use a Hann window and account for its coherent gain for amplitude estimates.
3. Vary FFT length and inspect bin spacing, leakage and windowing.
4. Log sample rate, length, peak and RMS level, window and FFT settings.

**Deliverable:** waveform and spectrum plots, frequency error table, and explanation of leakage. These are digital reference signals, not physical measurements.

## Trial log

Record session ID, hardware, room, signal settings, calibration, trial filenames, anomalies and analysis parameters. See [methodology](../../docs/methodology.md).

## Results

Pending actual execution.

## PeopleLink role-preparation extension (PL-01)

Compare published 32 kHz Pro DSP and 48 kHz Alpha/AOE formats. Verify reference waveforms, FFT frequency and Nyquist in software; on actual DUT inspect exposed formats and check the usable path bandwidth. Never assume every advertised band applies to all formats.

Evidence tiers: home proxy/simulation; authorized actual DUT; calibrated lab where necessary. See [product atlas](../../docs/peoplelink/product-atlas.md), [validation matrix](../../docs/peoplelink/validation-matrix.md), and [test record](../../templates/test-record.md).
