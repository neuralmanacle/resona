# Conferencing audio system architecture

Reference architecture derived from product capabilities, not an internal PeopleLink schematic.

```text
Near talker + room noise + reflections
    -> microphone(s) -> analog front end / ADC or digital MEMS
    -> per-channel calibration / HPF -> array beamforming or channel selection
    -> AEC using synchronized far-end playback reference
    -> noise/reverb suppression -> AGC / EQ / limiter -> transmit mix
    -> USB audio / Bluetooth / Dante / meeting application
Far-end receive -> decode / route -> EQ / dynamics -> DAC / amplifier
    -> loudspeaker -> room -> microphone (acoustic echo path)
Local reinforcement -> independent zone mix / feedback control -> speakers
```

Actual order and implementation may differ; validate with observable I/O, not claims about proprietary algorithms.

## R&D workstreams
- **Transducers:** electret/MEMS, sensitivity, self-noise, polar response, acoustic overload, enclosure and port resonance, speaker impedance and excursion.
- **Electronics:** balanced and unbalanced lines; dBu/dBV/dBFS/SPL conversion; ADC/DAC sampling, antialiasing, quantization, gain/noise, clipping, power supply hum, phantom power, amplifiers and protection.
- **DSP:** FFT, FIR/IIR, phase/group delay, filters/dynamics, adaptive AEC, suppression, automatic mixing, mixing matrices, beamforming/DOA, dereverberation, feedback control. Treat ML as an optional model comparison (learned spectral mask vs conventional baseline) rather than claiming product algorithm internals.
- **Room acoustics:** direct versus diffuse fields, RT60/C50, modal issues, absorption, directivity, coverage maps and seating-specific speech quality.
- **Interfaces:** USB Audio Class vs USB Video Class; Bluetooth call vs media modes; Dante/PTP, receive buffers, network routes, PoE, local versus far-end signal separation.
- **Product quality:** requirements traceability; repeatable fixtures, lab calibration, tolerance, defect isolation, automated regression, manufacturing variation, reliability, interoperability and documentation.

## Core role questions
What product family/team would I join? Is the role transducer R&D, product tuning, verification, DSP, room commissioning or a mixture? Which test chambers, instruments and software are available? What are nominal target response curves/tolerances and applicable standards? Which firmware settings and raw microphone channels are exposed?
