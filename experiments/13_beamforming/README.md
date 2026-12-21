# Microphone arrays, beamforming, DOA and zone isolation

Status: **planned — no results collected**.

## PeopleLink relevance
PL-15 PL-16 — AOE 128/R32 and videobar arrays.

## Procedure
- Home/simulation: synthesize multichannel delayed copies of speech with a declared virtual linear or planar array; derive delays from source geometry and speed of sound; implement delay-and-sum with fractional delays and GCC-PHAT or another documented DOA baseline. Sweep angle and frequency; compare target/interferer SNR and DOA error, vary spacing, channel gain/phase mismatches and simulated multipath. Plot beampatterns; illustrate spatial aliasing for d > lambda/2. Simulate multiple talkers and configurable zones; never claim actual PeopleLink element layout or raw channels.
- DUT: use official configuration software, define seat grid, remote vs reinforcement zones and mute zones; move controlled source(s), measure output level/SNR/isolation, transition time and repeatability. Track camera preset and latency only if compatible controller/camera authorized; record false switches. Never access confidential channels or private meeting recordings.
- Lab: calibrated source array and precise geometry; characterize angle/frequency/height coverage, simultaneous talkers, zone boundary leakage, room noise and reflections, cross-channel match where accessible.
- Output: beam polar plot, DOA error distribution, target/interferer plot and zone matrix; clearly label simulated geometry.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
