# PeopleLink Acoustic Engineer preparation roadmap

Complete in this order; adapt duration to interview date. All experiments are pending.

## First 7 days — high-value interview evidence
- [ ] Day 1: read product atlas; choose Quadro/UVC35B and AIO Alpha as reference families. Set up REW/Python and record equipment. E01: known signals, FFT, dB references.
- [ ] Day 2: E02 response, E05 background noise, E06 distortion. Produce actual plots from your own speaker/mic, explicitly labelled proxy measurement.
- [ ] Day 3: E03 distance, E09 pickup angles, E04 room impulse response/decay. Plot repeatability and explain room effects.
- [ ] Day 4: E07 EQ before/after and E14 mix-minus/routing simulation. Demonstrate measured improvement without boosting cancellation nulls.
- [ ] Day 5: E11 adaptive echo cancellation simulation, far-only/near-only/double-talk; E12 gain/noise processing.
- [ ] Day 6: E13 beamforming simulation, E16 latency; read Dante guide and plan E17 device tests.
- [ ] Day 7: E18 case-study synthesis and E19 bug report/test matrix. Rehearse interview questions. Bring a concise report and repository.

## Deeper 4-week R&D immersion
Week 1: specifications and measurement foundations (E01–E10); read actual product revisions and learn calibrated techniques.
Week 2: speech processing and DSP (E11–E15); write Python model baselines, explicit metrics and tests.
Week 3: connectivity and network integration (E16–E17), conference room designs and end-to-end testing (E18).
Week 4: product-specific DUT testing if authorized hardware becomes available; otherwise prepare full bench procedures and clearly label simulated/proxy evidence. E19 regression, design reviews, documentation, and mock interview.

## Readiness gates
- Explain frequency, sampling, FFT, phase, RMS, dB SPL/dBV/dBu/dBFS, sensitivity, SNR, THD+N, dynamic range, acoustic feedback and echo.
- Show three repeatable measurements with raw-data provenance and uncertainty; one before/after tuning example; one synthetic adaptive algorithm experiment.
- Explain the actual differences between speakerphone, videobar, installed ceiling DSP and AOE arrays.
- Show a spec-to-test traceability matrix and one reproducible bug report. Do not claim a PeopleLink product result without testing that device.
