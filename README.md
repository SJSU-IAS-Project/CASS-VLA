# CASS-VLA

CASS-VLA picks the one perception tool that a driving planner should call before it commits to a trajectory. It is for researchers of active perception under a call budget.

## Problem

A planner often has several candidate trajectories that look equally good until one detail is checked, such as an occluded car.

- Calling every tool on every decision costs 3 calls each.
- Calling none leaves the ambiguity in place.
- Triggers based on the scene, or on how confident the planner is, spend calls where no tool helps.

## Solution

CASS-VLA reads the candidates and picks one tool (ROI inspection, depth or collision check) or none. On the second final test, 0.6 calls per decision is one fifth of always-on's 3. It keeps accuracy within 0.01 of always-on and lowers the unsafe rate at all three noise levels.

1. Condition on the candidate trajectories, not only on the scene.
2. Train on oracle labels from MetaDrive ground truth, so every decision has a known best candidate.
3. Score each tool by expected gain, and skip the call when no gain is positive.

## See it

The selector is scored at mid noise on the first final test, which uses 100 seeds nothing was tuned on.

```sh
python scripts/eval_triggers.py --data out/v2_dataset --extra-train out/v2_extra_ds out/v3_extra_ds \
  --expgain out/v2_expgain.jsonl out/v2_extra_expgain.jsonl out/v3_extra_expgain.jsonl out/v3_final_expgain.jsonl \
  --flip out/v3_flip/*.jsonl --test-data out/v3_final_ds --splits final --levels mid \
  --out out/v3_eval/final/triggers_final_mid.json
```

```text
final mid  n=4903  uncertainty_margin 0.3543  scene_only 0.4123  plandiscrim 0.4338
```

## Why not always-on or a margin trigger

At mid noise the selector's mean accuracy over budgets is 0.434. The margin trigger scores 0.354 and the scene-only selector 0.412. The selector leads both, with 95% intervals above 0, and matches always-on accuracy (0.486) at 0.50 calls.

## Install

You need [uv](https://docs.astral.sh/uv/). From the repository root:

```sh
./scripts/setup.sh
source .venv/bin/activate
export OMP_NUM_THREADS=1
```

The first run downloads 200 MB of MetaDrive assets. If system graphics libraries are missing, use the exports in [research/2026-11-27_wrapup/ENV.md](research/2026-11-27_wrapup/ENV.md).

## Usage

Max's deliverables, and the command that rebuilds each one:

| Deliverable | Where | Rebuild |
|---|---|---|
| Deck | `research/2026-11-19_learned_selector/deliverables/deck/` | `build_html.py`, `build_pptx.py`, `build_sources.py`, then `make_pdf.sh` |
| Report | `research/2026-11-19_learned_selector/deliverables/report/` | `build.py` |
| Paper | `paper/main.pdf` | `cd paper && make` (needs `tectonic`) |
| Paper figures | `paper/figures/` | `python research/2026-11-27_wrapup/make_figures_pdf.py` |
| Paper tables | `paper/tables/` | `cd paper && make tables` |
| Joint deck and report | `docs/final/` | `docs/final/build_joint_deck.py`, `build_joint_report.py` |

The joint builds read Eshan's `out/voi_eval`, so they run only where that folder exists.

To reproduce Max's numbers, use the rules in [PREREG.md](research/2026-11-19_learned_selector/PREREG.md) and [run2/PREREG2.md](research/2026-11-19_learned_selector/run2/PREREG2.md) and the results land in `out/v3_eval` and `out/v4_eval`.

The closed-loop harness is `scripts/closed_loop.py`. It drives the chosen candidate in MetaDrive every second, with the policies `none`, `always_on` and `signed`:

```sh
python scripts/closed_loop.py run --out out/v6_closed/dev --seed-set dev --procs 8 --chunk 5
python scripts/closed_loop.py summarize out/v6_closed/dev
```

Its design, smoke test and the frozen selector are in [research/2026-11-27_wrapup/HARNESS.md](research/2026-11-27_wrapup/HARNESS.md).

## Status

The open-loop study is finished: two pre-registered final tests (seeds 760-859 and 1060-1159) and a VLM-feature test. Accuracy is top-1 agreement with the oracle, and "unsafe" is the oracle's label, not a collision. In the closed-loop run (200 fresh seeds), `signed` collided less than no tools (0.093 to 0.150 against 0.330) but more than `always_on` (0.021 to 0.102), see [CLOSED_LOOP.md](research/2026-11-27_wrapup/CLOSED_LOOP.md). At high noise the first-final selector matches always-on accuracy at 0.35 calls but is unsafe more often (0.537 against 0.494).

---

## Development

```sh
python -m pytest tests/test_scenarios.py
```

The full suite takes over 5 minutes, so run it one file at a time. `tests/test_frames.py` needs a display and fails without one.

## Layout

- `cassvla/`: scenario families, planning, oracle and tools.
- `scripts/`: sweeps, datasets, evaluation, plots and the closed-loop harness.
- `tests/`: checks for scenarios, oracle, tools and the joint deliverables.
- `paper/`: source and figures of the IEEE paper.
- `docs/`: proposals, results and the joint deliverables.
- `research/`: dated work folders with Max's pre-registrations, reports and wrap-up notes.
- `out/`: data and run outputs, ignored by git.

## License

MIT, see [LICENSE](LICENSE).
