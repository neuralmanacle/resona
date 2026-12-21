<img src="resona_logo.png" alt="Resona Logo" width="100">

# Resona

**PeopleLink acoustic engineering role preparation — independent product-focused R&D case study**

By Arjun K Shenoy (Neural Manacle). Resona is an applied learning, measurement, tuning and validation laboratory built around the publicly documented audio technology of PeopleLink Unified Communications. Its purpose is to prepare for an Acoustic Engineer role, especially frequency analysis, electroacoustic specifications, speech processing and end-to-end conferencing performance.

> Independent portfolio project, not commissioned by or affiliated with PeopleLink. Device access, internal designs, hiring requirements and proprietary algorithms are not assumed. No actual PeopleLink device has been tested yet. All performance figures are manufacturer-published claims, not Resona results.

## Start here

1. [Role preparation and learning roadmap](docs/roadmap.md) — priorities, milestones and interview readiness.
2. [Product and technology atlas](docs/peoplelink/product-atlas.md) — model-specific specifications, source links and uncertainties.
3. [System architecture](docs/peoplelink/architecture.md) — speech-to-network-to-speaker signal paths and R&D responsibilities.
4. [Specifications-to-tests matrix](docs/peoplelink/validation-matrix.md) — what to measure, how and with which equipment.
5. [Equipment](docs/equipment.md) and [methodology](docs/methodology.md) — measurement setups and reproducibility.
6. [Interview preparation](docs/peoplelink/interview.md) and [troubleshooting guide](docs/peoplelink/troubleshooting.md).

## Product-focused research tracks

| Product family | R&D focus |
| --- | --- |
| Quadro / UVC 35B | Desktop speech pickup, 360° coverage, send/receive frequency response, AEC, AGC, ANS, full duplex, USB/Bluetooth |
| AIO Alpha / 4K AF soundbar | Mic arrays, speaker response and SPL, beam coverage, speech quality, camera/audio tracking and USB integration |
| DSP-CM / DSP-CM Pro | Ceiling microphones, distant speech, phantom supply, remote/local reinforcement, echo and smart mixing |
| Pro Audio DSP 12 Channel / Multichannel All-in-One | Balanced analog I/O, gain staging, THD+N, dynamic range, matrix routing, EQ, compression, feedback control |
| AOE ceiling array / R32 | MEMS arrays, beamforming, DOA, zone isolation, noise/reverb/echo processing, Dante/PoE, latency and camera presets |
| AOE system accessories | Dante-to-USB bridge, DSP and ceiling speakers: routing, synchronization, integration and room-level acceptance |

## Practical experiments (all pending)

| ID | Protocol | First practical output |
| --- | --- | --- |
| E01 | [Signal generation](experiments/01_signal_generation/) | FFT, sweep, level and digital-reference validation |
| E02 | [Frequency response](experiments/02_frequency_response/) | Measurement chain response with uncertainty |
| E03 | [Distance attenuation](experiments/03_distance_attenuation/) | Pickup range and level vs distance |
| E04 | [Room acoustics](experiments/04_room_acoustics/) | Impulse response, decay, C50 |
| E05 | [Noise analysis](experiments/05_noise_analysis/) | PSD, band noise, SNR |
| E06 | [Harmonic distortion](experiments/06_harmonic_distortion/) | THD, THD+N distinction, headroom |
| E07 | [Equalization](experiments/07_equalization/) | Measured before/after tuning |
| E08 | [Speech enhancement](experiments/08_speech_enhancement/) | Controlled speech/noise baseline |
| E09 | [Microphone and coverage](experiments/09_microphone_coverage/) | Polar plot and room pickup map |
| E10 | [Loudspeaker and enclosure](experiments/10_loudspeaker/) | SPL vs distance, directivity, distortion |
| E11 | [Acoustic echo cancellation](experiments/11_aec_full_duplex/) | ERLE, convergence, double-talk |
| E12 | [AGC, ANS and AI speech processing](experiments/12_agc_ans/) | Level steps, SNR improvement, artifacts |
| E13 | [Array beamforming and DOA](experiments/13_beamforming/) | Simulated beam patterns and angular error |
| E14 | [Pro DSP and audio routing](experiments/14_pro_dsp/) | Matrix mixer, gain, dynamics and mix-minus |
| E15 | [Room reinforcement and feedback](experiments/15_feedback/) | Feedback-path simulation, EQ and gain margin |
| E16 | [USB, Bluetooth and conferencing](experiments/16_connectivity/) | Latency, profile/format and full-system checks |
| E17 | [Dante, PoE and network audio](experiments/17_dante/) | Network model and lab commissioning plan |
| E18 | [End-to-end speech quality](experiments/18_system_quality/) | Conference room acceptance test |
| E19 | [R&D verification and reliability](experiments/19_validation/) | Test fixture, regression and failure report |

Each protocol distinguishes **home/simulation**, **PeopleLink DUT (device under test)** and **calibrated laboratory** work. Do not confuse a simulated signal with a device measurement. Do not use or reverse-engineer confidential firmware.

## Getting started on macOS

```sh
git clone https://github.com/neuralmanacle/resona.git
cd resona
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Use REW, Python/SciPy, Ableton Live and available speakers/microphones. Upgrade to calibrated equipment only when necessary. See [test record template](templates/test-record.md), [bug report template](templates/bug-report.md), and [final report](reports/case_study.md).

## Evidence and publication

Record device model, firmware, routing, processing state, distance/angle, room, calibration, test-signal provenance, sample rate, analysis bandwidth, repeated trials and uncertainty. Store only authorized data; keep private speech local. Published specs are not automatically pass/fail limits if measurement conditions or tolerances are unspecified. Consult the exact hardware revision and qualified lab procedure.

MIT license applies to Resona's original material, not third-party manuals or proprietary technology. PeopleLink names identify the products under study; no employer endorsement is implied.
