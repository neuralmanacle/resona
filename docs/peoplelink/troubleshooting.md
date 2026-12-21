# Conferencing audio troubleshooting decision guide

| Symptom | First controlled check | Likely next step |
| --- | --- | --- |
| Distant callers sound muffled | Compare local receiver playback vs remote capture; verify USB/Bluetooth profile | Response sweep, speech-band spectrum, gain and noise processing |
| Remote hears own voice | Far-only playback with same reference, log residual | Confirm reference routing, latency, clipping, path change and AEC |
| Near speaker drops out during overlap | Near-only vs double-talk level/speech | Check adaptive filter gating and nonlinear suppression |
| Hum or buzz | Muted input noise FFT, change known-good compatible cabling | Ground loop/EMI investigation by qualified lab; never lift protective earth |
| Clipping despite low volume | Check meters at mic preamp, summing bus, DAC, amplifier | Gain structure and limiter threshold, not just speaker volume |
| Boomy/harsh speech | Repeated sweep at two positions | Investigate speaker/room effects, conservative EQ |
| Feedback in reinforcement | Check matrix routes, mic-speaker geometry, isolate local bus | Simulation and safe supervised gain margin assessment |
| Unstable output levels | Known input level steps, noise-only intervals | AGC attack/release, noise gate and gain limits |
| Wrong microphone zone | Known source positions and profile | Zone routing, DOA confidence, array placement and camera presets |
| Dante dropouts | Authorized isolated network: subscription, clock, latency and errors | Correct route/clock/buffer; consult network admin |
| USB disconnect or Bluetooth quality | Device enumeration and negotiated formats/profile, test direct connection | Compare cables, firmware, host and settings; report reproducible conditions |
| Speaker rattles | Low-level safe sweeps and physical inspection | Authorized enclosure/driver investigation |

Isolate one variable, capture baseline, make one change, retest, then log regression. Never dismantle live equipment or modify customer systems without permission.
