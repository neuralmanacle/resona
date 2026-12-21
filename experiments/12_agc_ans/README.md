# AGC, noise suppression, dereverberation and AI audio

Status: **planned — no results collected**.

## PeopleLink relevance
PL-12 PL-13 PL-14 — speakerphones, videobars, ceiling arrays.

## Procedure
- Home: mix authorized clean speech with known stationary fan noise, nonstationary keyboard noise and synthetic reverberation at declared input SNRs. Compare HPF/Wiener or spectral-mask baseline; align output and clean reference, measure SNR change or SI-SDR on valid signals and inspect spectrograms. Use input-level staircase to model AGC with envelope detector and attack/release; plot output vs input, settling and overshoot. Compare a learned model only if openly licensed, record model/dataset provenance and CPU/latency.
- DUT: play exact same speech/noise recordings from separate sources and repeat with processing mode toggles if exposed. Test noise-only and speech+noise, different near levels, quiet gaps and moving talker; compare output speech audibility/artifacts and recovery. Do not claim max 18/35 dB unless manufacturer's noise conditions and reference match.
- Lab: calibrated spatial sources, several noise types and controlled reverberation; blind listening with permission and appropriate speech test method. Echo and reverb suppression are distinct.
- Output: input/output curve, gain settling, noise PSD, speech preservation and latency/compute comparisons.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
