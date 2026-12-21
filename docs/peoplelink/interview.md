# Acoustic Engineer interview preparation

## Core questions (prepare an explanation, equation and practical demonstration)
1. Frequency response vs frequency range vs FFT spectrum? What does a response tolerance mean?
2. Why 20 log10 for amplitude and 10 log10 for power? Convert -44 dBV/Pa to approximately 6.31 mV/Pa; +4 dBu to ~1.23 V RMS.
3. What is 94 dB SPL in pascals? Approximately 1 Pa RMS. Why cannot an uncalibrated phone measure absolute SPL reliably?
4. Explain FFT bin spacing fs/N, window leakage, amplitude scaling, aliasing and Nyquist. How can a 32 kHz device specify 20 kHz bandwidth? Clarify path/rate; do not assume.
5. How do sensitivity, self-noise, maximum SPL, SNR, dynamic range and THD+N differ? Why specify bandwidth, weighting and level?
6. How would you test a 360° speakerphone's 3 m pickup claim in a room? Define repeatable source level, angle, measured metrics, room and acceptable thresholds.
7. Compare a 96 dB SPL claim at 0.5 m versus at 1 m under free-field far-field assumptions; note actual enclosure/room effects.
8. Explain reflected sound, RT60, C50, room modes and why EQ cannot remove late reverberation.
9. How would you measure and tune a conference speaker's frequency response? Separate send/receive and keep placement and input fixed.
10. Explain AEC reference, impulse response, adaptive filter and ERLE. At 48 kHz a 500 ms modeled path contains 24,000 samples; this is not compute latency or actual internal filter length.
11. Distinguish acoustic echo from feedback and reverberation. What is double-talk and why does it challenge adaptation?
12. Why might AGC amplify background noise? How do you assess noise suppression without erasing speech?
13. Explain delay-and-sum beamforming, DOA, element spacing, spatial aliasing and room multipath. How test zone isolation with multiple talkers?
14. Explain gain staging, balanced interfaces, phantom power, mix-minus, matrix mixing and compressor threshold/ratio.
15. What does Dante's receiver latency mean versus DSP delay and end-to-end mouth-to-ear latency? Explain PTP, packet loss, USB bridge and PoE.
16. Why does Bluetooth call quality differ from music playback? Check negotiated profile/codec and bandwidth.
17. How would you diagnose intermittent audio, clipping, harsh speech, hollow voice, echo or camera tracking errors?
18. How do you turn an advertised maximum into a controlled pass/fail test? Which conditions need clarification, how do you handle uncertainty?
19. How would you evaluate an AI noise suppression model? Compare baseline and proposed processing with unseen noise, speech preservation, latency, compute budget and false suppression.
20. Explain one completed Resona experiment: hypothesis, setup, input/output, metric, actual result, uncertainty, next iteration.

## Practical whiteboard prompts
- Sketch full-duplex conference chain with far-end reference, AEC and independent local reinforcement.
- Describe a fixture for AIO Alpha microphone response and another for speaker SPL. What is calibrated?
- Design an angle/distance grid for ceiling array zones and an objective way to score target/interferer separation.
- Propose a Pro DSP loopback suite for gain, THD+N, response, latency, crosstalk, noise and matrix routing.
- Evaluate a customer complaint: remote participants hear echo only when the room is loud.
- Compare two firmware builds while holding settings and test signals constant.

## Questions to ask the hiring team
Which products are the focus? Is role primarily product R&D/measurements/validation or site commissioning? Which equipment/software, calibration standards and target specifications are used? Do I need embedded C/DSP implementation, acoustic CAD or Python measurement automation? Is there an opportunity to work with actual R&D prototypes?

Be precise about personal vs simulated vs actual DUT measurements. The portfolio supports preparation; the job description and hiring outcome remain unknown.
