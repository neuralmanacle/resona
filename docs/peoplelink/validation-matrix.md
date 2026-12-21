# Specifications-to-tests matrix

H = home/relative or simulation, D = accessible product black-box test, L = calibrated lab or authorized fixture required. A manufacturer claim without explicit stimulus, bandwidth, distance, tolerance or settings is **clarify before pass/fail**, not a requirement inferred by Resona. All entries are planned.

| Test ID | Family / claim | Metric & protocol | Access |
| --- | --- | --- | --- |
| PL-01 | All: sample rate/bit depth | Negotiate format; check sweep/FFT, Nyquist and clipping (E01/E16) | H/D |
| PL-02 | Quadro/UVC35B/Alpha: quoted mic/speaker bands | Independent send/receive transfer functions with defined reference and tolerance (E02) | D/L; H chain only |
| PL-03 | Quadro 3/5 m; Alpha 6 m; CM Pro 10 m; R32 4.5 m conditional | Distance grid; output speech RMS, SNR, speech quality at fixed source level (E03/E09) | H/D/L |
| PL-04 | 360° tabletop / 180° videobar | Rotate known speech source; polar level and SNR, coverage holes (E09) | H/D/L |
| PL-05 | Ceiling electret -44 ±3 dBV/Pa; array -38 dBV at 94 SPL | 1 kHz calibrated field; voltage or digital output with declared scale (E09) | L |
| PL-06 | Ceiling mic 75 dB A-weighted SNR, 115 SPL max @1% THD | Calibrated stimulus + noise floor; input overload/distortion with lab safety (E06/E09) | L |
| PL-07 | AIO Alpha 96 ±3 dB SPL @1 m/1 kHz | Calibrated microphone; verify source reference, weighting and settings (E10) | L |
| PL-08 | Quadro 92 dBA / UVC35B 80 dB | Clarify distance, signal, gain, weighting; calibrated level (E10) | L |
| PL-09 | Speaker enclosure and driver | Response, directivity, distortion vs level; isolate vibration/rattle (E10) | H/D/L |
| PL-10 | Quadro 500 ms echo tail | Known reference and stepped synthetic IR; compare convergence and ERLE, not substitute for actual device (E11) | H/D/L |
| PL-11 | AEC / full duplex | Far-only ERLE or residual echo, near-only transparency, double-talk, path change (E11) | H/D/L |
| PL-12 | Quadro 18 dB noise reduction; arrays max 35 dB | Defined noise type/band, suppression and speech preservation (E12); clarify conditions | H/D/L |
| PL-13 | AGC / voice gain | Input-level staircase; output curve, attack/release, clipping and pumping (E12) | H/D |
| PL-14 | Reverberation suppression | Matched source/room IR and speech comparison, C50/decay/quality (E04/E12) | H/D/L |
| PL-15 | 128/32-element arrays and zones | Angular response, target/interferer, zone leakage, multi-talker tracking (E13) | H sim/D/L |
| PL-16 | R32 camera tracking via controller | Known seat positions; angle/preset accuracy and switching time, camera privacy (E13) | D |
| PL-17 | Pro DSP line response +0/-0.5 dB at +4 dBu | Calibrated balanced loopback; resolve 32 kHz/20 kHz discrepancy (E14) | L |
| PL-18 | Pro DSP THD+N / dynamic range | Distinct calibrated methods, bandwidth/gain/loading, analyze residual (E06/E14) | L |
| PL-19 | Pro DSP maximum I/O, phantom, routing | Rated load bench, headroom and isolation; 8+4 in / 6 out mapping (E14) | L/D |
| PL-20 | PEQ, HP/LP, compressor/limiter | Measured filter response, threshold/ratio/timing/overshoot (E07/E14) | H/D |
| PL-21 | Smart mixing and feedback suppression | Gain-sharing, mix-minus, feedback margin and intelligibility (E14/E15) | H/D/L |
| PL-22 | All-in-One amplifier and wireless mic | Bench-safe load, THD/headroom; authorized RF/dropout tests, battery and protection (E19) | D/L |
| PL-23 | USB/Bluetooth | Profile/format, end-to-end latency/dropouts/reconnection, call vs media routing (E16) | H/D |
| PL-24 | 128 tile ≤25 ms / R32 <30 ms | Timestamped mix-output including Dante, defined endpoint, distributions (E17); do not equate to round trip | D/L |
| PL-25 | AOE 2×2, PoE/Dante | Subscription mapping, clock lock, packet latency, link recovery; authorized isolated network (E17) | D/L |
| PL-26 | Conference-room speech quality | Seat coverage, noise, decay, speech scores, full-duplex conversation and A/V sync (E18) | H/D/L |
| PL-27 | Product reliability | Repeated setup, power-cycle, firmware version regression, per-unit variation and bug reproduction (E19) | D/L |

## Acceptance records

Each test needs model revision, source page, expected value or proposed criterion, equipment, fixtures, calibration, settings, stimulus, repeated observations, uncertainty, outcome (pass/fail/inconclusive/not run) and evidence links. A result is inconclusive if a required calibrated measurement or manufacturer test definition is missing. Use the test record template.
