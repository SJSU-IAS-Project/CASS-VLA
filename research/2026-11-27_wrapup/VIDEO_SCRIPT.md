# Video script: Max's part (about 2:45)

Narration for the 9 main slides of Max's deck (`research/2026-11-19_learned_selector/deliverables/deck/`, order taken from `slides.py`). Times are set from the word counts. If the video must be 2:00, shorten slides 2 and 3 first; the total is now about 2:44. Pace is about 130 words a minute (2.2 words a second). The numbers match slides 6 to 8 and `HYPOTHESES_MAX.md` (source `out/v4_eval/final_geom.json`). Max records this; Eshan's part is separate.

| # | Slide | Time | Cumulative |
|---|---|---|---|
| 1 | Title | 0:09 | 0:09 |
| 2 | The question | 0:21 | 0:30 |
| 3 | Setup | 0:20 | 0:50 |
| 4 | Method | 0:18 | 1:08 |
| 5 | Baselines | 0:08 | 1:16 |
| 6 | Second final test | 0:20 | 1:36 |
| 7 | Headline at 0.6 calls | 0:23 | 1:59 |
| 8 | Closed-loop result | 0:30 | 2:29 |
| 9 | Limits | 0:15 | 2:44 |

## 1. Title (0:09)

"Which perception tool should a driving planner call, and when? I'm Max Dokukin, and this is my half of CASS-VLA."

## 2. The question (0:21)

"One extra perception check can settle which candidate trajectory is safe, but calling every tool every time is expensive. Can a small selector pick the one check that matters, at far fewer calls? This is our own budgeted-query task over simulated tools, not an industry pipeline."

## 3. Setup (0:20)

"We use MetaDrive, six scenario families, and three noisy simulated tools: region of interest, depth and collision check. The budget is calls per decision, and always-on uses three. Only the selector and the ranker run in the loop. The 9B image features are cached offline."

## 4. Method (0:18)

"The selector reads features of the candidates and predicts the gain of each tool. The signed version is trained on gains that can be negative, so it calls the best tool only when its predicted gain is above zero."

## 5. Baselines (0:08)

"It has to beat always-on, a margin-based uncertainty trigger, a scene-only selector, and simple triggers such as random."

## 6. Second final test (0:20)

"On fresh seeds, 1060 to 1159, with the rules written first, all four pre-registered hypotheses pass. The signed selector beats its scene-only twin at every noise level, and beats the uncertainty margin by 0.091 to 0.103 in accuracy. Cached image features add a small gain."

## 7. Headline at 0.6 calls (0:23)

"At 0.6 calls per decision, one fifth of always-on's calls, the signed selector stays within the 0.01 accuracy margin and is less often unsafe at all three noise levels: by 0.013 at low noise, 0.025 at mid and 0.034 at high. At low noise we claim not worse, not better."

## 8. Closed-loop result (0:30)

"In closed loop on 200 fresh seeds, the selector collides in 9 to 15 percent of episodes, against 33 percent with no tools. That primary test passed. But always-on collides less, in 2 to 10 percent, so the selector costs 5 to 8 points at a fifth of the calls, mostly in lead brake cut-in. Our 2-point margin was missed."

## 9. Limits (0:15)

"Most numbers are open loop, and unsafe there is the oracle's label, not a collision. The one closed-loop run is in our own simulator. The tools are simulated, and the 0.6 budget was picked after the first test."

