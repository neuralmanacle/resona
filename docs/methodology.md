# Research methodology

## Measurement model
The recorded signal includes the source, speaker, room, microphone, capture electronics and processing. In a linear, time-invariant approximation, the overall transfer function is the product of their responses. Do not attribute measured coloration exclusively to one component.

## Experimental controls
1. Write the question, hypothesis, independent variable, response metric and confounders.
2. Document the DUT, room, microphone orientation, distances, settings, signal level and calibration.
3. Check background noise and clipping; keep gain and playback settings fixed within comparable trials.
4. Collect at least three repeated trials where practical. Preserve original recordings privately and label trials with a session ID.
5. Apply identical analysis settings: sample rate, FFT length, window, normalization, frequency smoothing and time selection.
6. Plot individual trials and aggregate (mean and range or standard deviation). Explain outliers, uncertainty and limitations.
7. Compare with theory or a defined baseline; avoid generalizing beyond the tested setup.

## Units and reporting
- Relative amplitude: 20 log10(A/Aref); power ratios: 10 log10(P/Pref).
- Digital RMS: dBFS using full-scale sample amplitude as reference; record convention.
- Absolute dB SPL uses 20 µPa reference and requires calibrated measurement.
- FFT spacing is fs/N; distinguish bin spacing from true resolving power.
- Document filtering, bandwidth, weighting and test conditions for every reported metric.

## Data integrity
Use anonymized test signals or original authorized speech. Do not publish recordings containing private conversations. Mark theoretical curves and synthetic inputs separately from measurements. No placeholder values may be presented as results.

File stem: YYYYMMDD_experiment_condition_trialNN. Record a metadata sheet with trial ID, filename, settings, geometry, calibration, notes and any processing. Commit analysis scripts and permitted derived data, not private raw recordings.
