# Contributions

The project has two contributions. Each section below says who built what.

## Max Dokukin

Contribution 1 is the learned tool selector, with its test setup and its closed-loop check.

- **Simulation and labels.** The six MetaDrive scenario families, the candidate maneuvers, the three simulated tools, the oracle that labels every decision, and the sweeps and datasets built from them (`cassvla/`, `scripts/run_sweep.py`, `scripts/build_dataset.py`).
- **The selector.** The frozen-MLP version (`plandiscrim`), the signed-gain version with an abstain rule (`signed`), and the scene-only, margin and simple-trigger baselines (`scripts/eval_triggers.py`, `research/2026-11-19_learned_selector/`).
- **Pre-registered tests.** Three final tests on fresh seeds (760-859, 1060-1159 and, for the closed-loop run, 1260-1459), with the rules written before the results existed ([PREREG.md](research/2026-11-19_learned_selector/PREREG.md), [PREREG2.md](research/2026-11-19_learned_selector/run2/PREREG2.md), [PREREG4.md](research/2026-11-27_wrapup/PREREG4.md)). The hypothesis table is in `research/2026-11-27_wrapup/HYPOTHESES_MAX.md`.
- **VLM image features.** The cached Qwen3.5-9B features and the Q1 test, plus the shuffle and family controls on the signed selector (`research/2026-11-27_wrapup/VLM_CONTROLS.md`).
- **Wrap-up analyses.** Same-budget unsafe rates with paired bootstrap intervals (`MATCHED_UNSAFE.md`), and the limitations paragraph on the second data build (`LIMITATIONS_BUILD2.md`).
- **Closed-loop harness.** `scripts/closed_loop.py`, with a frozen selector, a calibrated call threshold and a smoke test (`HARNESS.md`). The primary test H1 passed: the signed selector collides less than no tools by 0.24, 0.20 and 0.18 at low, mid and high noise. Against always-on it collides more by 0.07, 0.08 and 0.05 while using about 0.2 of the tool calls, and most of that cost is in `lead_brake_cutin`. The pre-registered non-inferiority test S1 therefore fails ([CLOSED_LOOP.md](research/2026-11-27_wrapup/CLOSED_LOOP.md)).
- **Deliverables.** Max's report and deck (`research/2026-11-19_learned_selector/deliverables/`), the figures, and Max's sections of the IEEE paper in `paper/`.

## Eshan Chawla

Eshan's part is not written yet. He adds it here: the value-of-information selector, the VLM yes/no and probe studies, the joint deck and report builds in `docs/final/`, and his paper sections.
