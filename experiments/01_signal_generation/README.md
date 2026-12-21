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
