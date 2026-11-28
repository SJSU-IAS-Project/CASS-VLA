# Deck cut (item 7) and professor items 2 and 3, Max's slides

Edited: `research/2026-11-19_learned_selector/deliverables/deck/` (`slides.py`, `build_sources.py`, `make_pdf.sh`; rebuilt `deck.html`, `deck.pptx`, `deck.pdf`, `SOURCES.md`). The story files were not touched. Nothing is committed.

## New main slides of Max's deck (9 including the title)

| # | Slide | Outline slide |
|---|---|---|
| 1 | Title | 1 |
| 2 | The question: cheaper perception checks, without losing safety (item 2 added) | 2 |
| 3 | Setup: three tools, a few candidates, a call budget (item 3 strip added) | 3 |
| 4 | Method: pick the tool from the candidates | 5 |
| 5 | Baselines: what the selector has to beat | 4 |
| 6 | Second final test: all four pre-registered hypotheses pass | 6 |
| 7 | At 0.6 calls per decision, signed is within the accuracy margin of always-on and safer (headline, 20% of always-on's calls) | 7 |
| 8 | Closed loop: signed collides far less than no tools, but more than always-on (added 2026-11-28 after the PREREG4 run) | new |
| 9 | Limits: what these numbers do and do not show (first bullet and the no-collision bullet rewritten for the closed-loop run) | 12 |

In the joint deck order (below) Setup and Baselines are spoken by Eshan (outline section 2), so Max's own main slides are 2, Method, Second final test, headline, closed loop and Limits, plus the title.

## Moved to backup (9 slides, kept in full, placed first among the backups in this order)

To undo one: in `slides.py`, change its title back (drop `Backup: `), drop `backup=True` and the `Backup · ` eyebrow prefix, and move the block back above the `# ---------- backups` line. The old title is the right-hand column.

| New backup | Was main slide (old title) |
|---|---|
| Backup: how we tested | 6 "How we tested: two pre-registered final tests on fresh seeds" |
| Backup: first final test, selector beats both rivals | 7 "First final test: the candidate-based selector beats both rivals" |
| Backup: accuracy against calls at mid noise | 10 "Accuracy against calls: signed reaches always-on early" |
| Backup: unsafe rate against calls | 11 "Safety: always-on's unsafe rate reached by 0.45 to 0.55 calls" |
| Backup: what drives it | 12 "What drives it: knowing which candidate is on top" |
| Backup: where it goes wrong | 13 "Where it goes wrong: late calls and wrong decisions" |
| Backup: VLM features, a small gain | 14 "VLM features: a small gain, about half beyond scene family" |
| Backup: next steps | 16 "Next steps" |
| Backup: summary | 17 "Summary" |

Pareto (old 10) is the easiest one to bring back as a 6th Max slide if the talk has room: it is the visual of the headline. The old original deck (17 main + 12 backup = 29 slides) had 29 slides before the closed-loop slide; only the flags and order changed. Slide text and numbers in the moved slides are unchanged, except the Summary source note, which cited "slide 7 / slide 8" and now names the slides.

## Text added

Slide 2 (new green box under the question panel; the four bullets were shortened to make room, same content):

> **Our own setup.** "Pick one extra perception tool" is a budgeted-query task we defined, over simulated tools in MetaDrive. It is not a standard industry pipeline.

Slide 3 (the three panels were made shorter and a strip "Where each part runs" added below them):

- **In the decision loop.** The small selector, the three simulated tools and the ranker. This is all that runs at each decision.
- **Offline, cached.** Qwen3.5-9B image features, computed once on an A100. Only the "signed + VLM" variant uses them (pre-registered test Q1, offline).
- **Separate study, not in the loop.** Qwen2.5-VL-3B on a laptop (Eshan's part). No 3B model runs in the loop.

Both sources are named in the slides' `src` field (-> `SOURCES.md`). "On a laptop" and "A100" come from the task brief and `docs/progress_feedback.md`; "Qwen2.5-VL-3B, 4-bit, mlx on a MacBook" is on Eshan's VLM slide.

## Rebuild and render check

Run with the ENV.md variables: `build_html.py`, `build_pptx.py`, `build_sources.py`, then `make_pdf.sh`. `make_pdf.sh` had dead scratchpad paths; it now defaults to `~/.local/share/cassvla-libs/...` and the Playwright chromium shell, and can be overridden with `CASSVLA_LIBS`, `CASSVLA_FONTS`, `CHROME_SHELL`. Output: `deck.pdf`, 29 pages (8 main + 21 backup) at the time of the cut; with the closed-loop slide it is 30 pages (9 main + 21 backup), rebuilt the same way, and slide 8 was rendered and checked for overflow. I rendered the 8 main slides with PyMuPDF and looked at each: no overflow or overlap. Slide 7 (headline) is dense at the bottom (the title wraps to two lines and the notes sit close to the footer), as it was before the cut. Backups were not re-inspected one by one; their layouts are unchanged, only titles are shorter and eyebrows start with "Backup ·".

## Compatibility with the joint build (checked by reading and by a dry run; the real build cannot run here)

`test_joint_deliverables.py` is skipped here (Eshan's `out/voi_eval` missing), so I dry-ran `docs/final/build_joint_deck.py` from a scratchpad copy with Eshan's slide functions stubbed out.

- The test logic (every Max slide's text, minus footers, appears on some joint slide; main footers number 2..n; every slide has a "Speaker:" note) passes on the patched dry run: 0 of 29 Max slides lost, 14 main slides, 22 backups (7 stub slides stand in for Eshan's).
- The title-slide subtitle replace still works (title slide unchanged).
- **The unpatched joint build breaks.** `MAX_KEYS` requires a main slide for each of 16 keys, and `build()` exits with `Max's deck changed; slides not found: ['tested', 'res1', 'pareto', 'safety', 'drives', 'wrong', 'vlm', 'next', 'summary']` (confirmed in the dry run). The moved slides are now titled `Backup: ...`, so they are picked up as backups automatically.

### Change needed in `docs/final/build_joint_deck.py` (Eshan's file, not edited by me)

Replace the block from `MAX_KEYS = [` up to (not including) `SUBTITLE_OLD = ` with:

```python
MAX_KEYS = [("problem", "The question:"), ("setup", "Setup:"), ("method", "Method:"), ("baselines", "Baselines:"),
            ("res2", "Second final test:"), ("headline", "At 0.6 calls"), ("closed", "Closed loop:"), ("limits", "Limits:")]
ORDER = [("title", "Max"), ("problem", "Max"),
         ("setup", "Eshan"), ("baselines", "Eshan"),
         ("method", "Max"), ("res2", "Max"), ("headline", "Max"), ("closed", "Max"),
         ("c2_method", "Eshan"), ("c2_result", "Eshan"), ("c2_curve", "Eshan"), ("c2_why", "Eshan"), ("c2_vlm", "Eshan"),
         ("limits", "Max"),
         ("conclusion", "Eshan")]
SECTION = {"title": "Intro", "problem": "Intro", "setup": "Background", "baselines": "Background",
           "limits": "Limitations", "conclusion": "Conclusion"}
```

Result: 15 main slides (title, problem, setup, baselines, method, second final, headline, closed loop, five Contribution 2, limits, conclusion) and 22 backups. Cosmetic leftovers, not needed for the build: the `conclusion` source text says "Max's slides 9 and 17" (now: the headline slide and the backup summary), and `docs/final/README.md` says 23 main slides and 16 backups (now 15 and 22; docs go through `xewe_doc`). `ORDER` could keep a "Max Dokukin" row in `SOURCES.md` unchanged.

## Steps left

1. Apply the patch above to `docs/final/build_joint_deck.py` (Eshan), or tell me to.
2. On a machine with `out/voi_eval`: `.venv/bin/python docs/final/build_joint_deck.py --no-pdf`, then `pytest tests/test_joint_deliverables.py`. Both are unverified for real until then.
3. Joint PDF: the script needs LibreOffice (not installed here); build it on Eshan's Mac.
4. Update `docs/final/README.md` counts via `xewe_doc` after the rebuild.
5. Retime the talk: 15 main slides for 10 minutes. If it runs long, move "Setup" or "Baselines" to backup too (add the two keys' removal in the same patch).
