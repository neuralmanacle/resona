# Acoustic echo cancellation and double-talk

Status: **planned — no results collected**.

## PeopleLink relevance
PL-10 PL-11 — Quadro, UVC35B, Alpha, CM Pro, Pro DSP, AOE.

## Procedure
- Home/simulation: use independent far-end speech/reference x, simulated echo h*x (vary IR length up to 500 ms), near speech s and noise v. Construct mic y = h*x+s+v. Implement NLMS or block adaptive baseline; keep reference aligned; vary path change, mismatch and nonlinear clipping. Split far-only, near-only, silence and double-talk. Measure far-only ERLE = 10log10(sum(d²)/sum(e²)) when true synthetic echo d and residual e are known, convergence vs time and aligned near-speech attenuation. Record filter taps, step size, latency/computation; use seeded synthetic signals. Do not infer proprietary architecture.
- DUT: send known far-end stimulus using an authorized two-endpoint USB/meeting setup, play separate near speech via speaker source; record transmit audio remotely. Test far-only, near-only, double-talk, volume and path change. If AEC bypass or isolated echo reference unavailable, report residual echo and defined baseline comparison, not internal ERLE.
- Lab: artificial mouth/reference mic, synchronized send/receive recording and exact terminal test method (P.340/P.501/P.502 as applicable); clarify echo-tail test conditions before comparing 500 ms claim.
- Output: residual waveform, convergence curve, double-talk score, path-change recovery, limitations.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
