# Local sound reinforcement and feedback control

Status: **planned — no results collected**.

## PeopleLink relevance
PL-21 PL-22 — DSP-CM Pro, multichannel DSP and AOE arrays.

## Procedure
- Home/simulation: model feedback path as delay + measured/synthetic IR, loop transfer L(f)=G(f)H(f). Sweep gain numerically, inspect loop magnitude/phase and potential instability; compare notch filters, isolation and gain margin. Test speech vs narrowband tone to avoid unnecessary notches. No intentional live feedback or high-volume testing.
- DUT: verify local and remote outputs are independently routed, speaker placement and microphone zone assignment; test safe comfortable reinforcement against baseline with authorized configuration. Evaluate shadow areas, direct/reverberant balance and speech quality.
- Lab: qualified engineer measures maximum stable gain and margin with appropriate safety controls, full room and speaker coverage, feedback algorithm activation/recovery and intelligibility.
- Output: simulated gain/phase plot, reinforcement architecture, safe before/after relative speech coverage. Do not claim R32's published reinforcement gain without matching method.

## Evidence and review
Use the [test record](../../templates/test-record.md), [product atlas](../../docs/peoplelink/product-atlas.md) and [validation matrix](../../docs/peoplelink/validation-matrix.md). Publish only permitted data and explicitly identify evidence class. Record repeatability, uncertainty and failure modes.
