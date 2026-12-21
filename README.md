<img src="resona_logo.png" alt="Resona Logo" width="100">

# Resona

**Electroacoustic characterization and DSP optimization of conferencing audio systems.**

An independent, reproducible engineering case study by Arjun K Shenoy (Neural Manacle). Resona investigates how physical sound propagation, transducers, room acoustics and signal processing influence speech communication. It complements [Drizel](https://github.com/neuralmanacle/drizel) and [Buss](https://github.com/neuralmanacle/buss) with hands-on acoustic measurement.

## Status

Research planning and setup. **No physical measurements have been collected yet.** Hypotheses and theoretical predictions are not experimental results.

## Research questions

- How does the loudspeaker–room–microphone chain respond across frequency?
- How does recorded level vary with distance compared with free-field predictions?
- How do reflections, background noise and distortion affect captured speech?
- Can measured-response-guided equalization improve the response at a defined listening position?
- How can filtering and echo mitigation be evaluated objectively?

## Experiment roadmap

| Experiment | Deliverable |
| --- | --- |
| [01 Signal generation](experiments/01_signal_generation/) | Known test signals and FFT checks |
| [02 Frequency response](experiments/02_frequency_response/) | Repeatable relative response plots |
| [03 Distance attenuation](experiments/03_distance_attenuation/) | Measured vs theoretical relative level |
| [04 Room acoustics](experiments/04_room_acoustics/) | Impulse response and decay estimate |
| [05 Noise analysis](experiments/05_noise_analysis/) | Noise spectrum and comparative levels |
| [06 Harmonic distortion](experiments/06_harmonic_distortion/) | Harmonics vs playback level |
| [07 Equalization](experiments/07_equalization/) | Before/after response at fixed geometry |
| [08 Speech enhancement](experiments/08_speech_enhancement/) | Controlled noise and echo evaluation |

## Getting started

Requires Python 3.10+ and optionally Room EQ Wizard (REW), a loudspeaker, microphone and recording software.

```sh
git clone https://github.com/neuralmanacle/resona.git
cd resona
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Start with the [equipment checklist](docs/equipment.md), [research methodology](docs/methodology.md) and [roadmap](docs/roadmap.md). Follow the first experiment protocol and record real observations before drawing conclusions.

## Repository organization

- `docs/`: equipment, methodology, theory and roadmap
- `experiments/`: step-by-step experiment protocols
- `src/`, `notebooks/`, `tests/`: future reproducible analysis and verification
- `data/`: raw and processed data conventions
- `reports/`: eventual engineering report and figures

## Measurement limitations

Initial consumer equipment is not assumed to be calibrated. Results represent the complete measurement chain, not an isolated loudspeaker or microphone response. Automatic gain control, noise processing, clipping and room reflections may bias results. Relative digital levels are not absolute dB SPL; calibration and suitable instrumentation are required for absolute specifications. No compliance or product certification is claimed.

## License

MIT. Independent educational research; not affiliated with a conferencing product manufacturer.
