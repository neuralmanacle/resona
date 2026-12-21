# PeopleLink public product specification atlas

Research snapshot: 2026-12-21. These are selected audio-relevant public documents, not a complete current SKU catalog. Verify exact SKU, revision, test conditions and available software with the engineering team. No product measurements are claimed. The quoted numbers are targets for investigation, not certified performance.

## Speakerphones

- **Quadro** ([datasheet, March 2024](https://www.peoplelinkvc.com/wp-content/uploads/2021/10/PeopleLink-Quadro-2024.pdf)): four built-in microphones; nominal frequency range 100 Hz–22 kHz; reported output 92 dBA; noise reduction 18 dB; echo-tail duration 500 ms; pickup up to 3 m or 5 m with extension microphones. Clarify bandwidth, response tolerance, SPL distance, signal and weighting, noise test, processing state, sample rate, and exact model. Do not combine this with specifications of a different Quadro model.
- **UVC 35B** ([October 2024 datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2023/01/PeopleLink-UVC-35B-2024-2.pdf)): six microphone elements, nominal mic band 100 Hz–8 kHz, speaker band 20 Hz–20 kHz, nominal 80 dB speaker output (distance and reference need clarification), 3 W speaker, AEC/ANS/dereverberation/full duplex, USB/Bluetooth/dongle. Distinguish Bluetooth HFP/HSP call path from A2DP media playback; actual negotiated codec and sample rate must be observed.
- **UVC 20B** ([product page](https://in.shop.peoplelinkvc.com/products/uvc-20b-advanced-conference-speakerphone)): additional portable speakerphone comparison candidate. Confirm revision-specific datasheet before deriving numeric limits.

## Videobars

- **AIO Alpha** ([March 2024 datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2024/03/PeopleLink-AIO-Alpha.pdf)): six-element mic array, 180° pickup sector, stated 6 m full-duplex range, mic band 120 Hz–16 kHz, 16-bit/48 kHz PCM over UAC 1.0, speaker band 200 Hz–16 kHz, maximum SPL 96 ±3 dB at 1 m with a 1 kHz stimulus (sheet also states 0 dB without fully defining its reference), built-in AGC/AEC/ANS. Product store wording differs, so use the model-specific PDF and verify.
- **i20 Plus** ([October 2024 datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2022/09/PeopleLink-i20-Plus-Videobar-2024-2.pdf)): stated microphone band 45 Hz–15 kHz. Treat as comparative target; check actual driver, array and processing conditions.
- **4K AF Camera-Soundbar Plus** ([datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2019/09/4K-AF-Camera-Soundbar-Plus-2024.pdf)): beamforming pickup claimed up to 6 m, speaker 96 dB SPL at 0.5 m. Not directly comparable to AIO Alpha at 1 m.
- **Stellar X20** ([product page](https://in.shop.peoplelinkvc.com/products/peoplelink-stellar-x20)): integrated audio processing and speaker. Obtain the exact technical PDF before validation.

## Room DSP and conventional ceiling microphones

- **DSP-CM** ([datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2021/10/PeopleLink-DSP-CM-2024.pdf)) and **DSP-CM Pro** ([datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2021/10/PeopleLink-DSP-CM-Pro.pdf)): ceiling capture, local amplification/recording, remote conferencing, adaptive echo/noise/gain processing. CM Pro advertises 24-bit/48 kHz converters, up to four wired ceiling microphones and single-microphone radius up to 10 m. Validate coverage in a defined room with known speech source, noise floor and acceptance criteria.
- **Pro Audio DSP 12 Channel** ([October 2024 datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2022/02/Peoplelink-Pro-Audio-DSP-12-Channel-2.pdf)): eight mic and four line inputs, six balanced outputs, phantom power 48 V, USB bidirectional audio, control via RJ45/RS-232, AEC, automatic mixing, matrix, HP/LP, seven-band PEQ, limiter/compressor, noise gate/threshold, feedback and gain control. Reported line response +0/-0.5 dB over 20 Hz–20 kHz at +4 dBu; line THD+N <0.007% and mic <0.009% at 1 kHz/+4 dBu; dynamic range >105 dB across 20 Hz–16 kHz; maximum balanced line I/O 20 dBu (mic maximum input -2 dBu); sample rate 32 kHz, 24-bit converters. **Critical clarification:** a 32 kHz sampled path has 16 kHz Nyquist limit. Ask if response applies to another signal path, rate or revision; do not assume 20 kHz digital bandwidth. Verify noise/gain/weighting and precise input/output conventions.
- **Conventional ceiling mic** ([Pro DSP bundle datasheet, page 5](https://www.peoplelinkvc.com/wp-content/uploads/2022/02/Peoplelink-Pro-Audio-DSP-12-Channel-1.pdf)): omnidirectional back-electret condenser, 50 Hz–20 kHz nominal band, sensitivity -44 ±3 dB referenced to 1 V/Pa at 1 kHz, 75 dB A-weighted SNR at 1 Pa, max 115 dB SPL at 1 kHz/THD <1%, 48 V phantom. Do not energize unknown microphones or consumer interfaces with phantom power.
- **Multichannel All-in-One DSP** ([August 2024 datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2021/10/PeopleLink-All-in-one-DSP-2024-1.pdf)): four inputs, two outputs, integrated mixer/amplifier and wireless mic platform. Test local reinforcement, wireless link, clipping, thermal behavior and signal routing in an authorized lab.

## Audio-over-Ethernet and ceiling arrays

- **AOE Ceiling Tile Microphone (128)** ([September 2024 datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2024/10/PeopleLink-AOE-Ceiling-Tile-Microphone.pdf)): 128 MEMS elements, 48 kHz, eight remote + eight local pickup zones, 2×2 channel interface, Dante/PoE, adaptive processing and camera linking. Published sensitivity -38 dBV at 94 dB SPL/1 kHz; noise suppression up to 35 dB and automatic-mix output including Dante latency ≤25 ms per [alternate official datasheet](https://produpload.peoplelinkvc.com/pdf/datasheets/audioProducts/aoe_ceiling_tile_microphone.pdf). The SNR unit is printed as dBV: clarify reference and whether intended as dB.
- **AOE Ceiling Tile Mic Mini R32** ([September 2025 datasheet](https://www.peoplelinkvc.com/wp-content/uploads/2025/09/PeopleLink-AOE-Ceiling-Tile-Mic-Mini-R32.pdf)): 32 MEMS elements, 48 kHz/24-bit, four remote and four reinforcement zones, pickup radius up to 4.5 m depending on room decay, recommended area up to 40 m², nominal mix-output delay <30 ms including Dante and maximum background suppression 35 dB. Camera tracking needs extra DSP/controller. PoE+. Datasheet discusses local reinforcement and mute zones; confirm exact achievable gain and suppression procedure.
- **AOE system accessories**: the 128-element datasheet lists RJ45-to-USB adapter PPL-DTC-USB-01, DSP PPL-DSP-DNT-01, ceiling tile speakers PPL-TSP-DNT-01, and array bundle PPL-AOE-CTM-01. Validate interoperability and routing with relevant manuals; no additional bandwidth, power, or latency values are assumed.

## Sources and measurement standards

PeopleLink official [downloads center](https://in.shop.peoplelinkvc.com/pages/downloads-center), [audio products](https://in.shop.peoplelinkvc.com/collections/audio-products).
- [ITU-T P.340](https://www.itu.int/itu-t/recommendations/rec.aspx?lang=en&rec=16859): hands-free terminal transmission and speech quality.
- [ITU-T P.501](https://www.itu.int/myworkspace/t-rec/item?id=17114&lang=en): test signals for speech/telephony.
- [ITU-T P.502](https://www.itu.int/ITU-T/recommendations/rec.aspx?lang=en&rec=5083): objective speech communication test approaches.
- [IEC 60268-4](https://webstore.iec.ch/en/publication/32039): microphone characterization.
- [IEC 60268-16](https://webstore.iec.ch/en/publication/26771): STI methodology and limitations.
- [ISO 3382-2](https://www.iso.org/standard/36201.html): ordinary-room reverberation measurement.
- Audinate [Dante clock synchronization](https://dev.audinate.com/GA/dante-controller/userguide/webhelp/content/clock_synchronization.htm), [latency](https://dev.audinate.com/GA/dante-controller/userguide/webhelp/content/latency.htm).

These are study references; no formal standards compliance is asserted. Obtain applicable editions and approved lab procedures before certification.
