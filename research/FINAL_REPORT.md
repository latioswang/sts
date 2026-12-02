# Ironclad month programme — final report (2026-12-02)

Programme: `research/program.md` (branch `autoresearch/ironclad`), started 2026-11-01. Owner's decision on
2026-12-02: stop GPU spending and close the programme with this report. Every number below is measured and
logged in `research/program.md` or the result files it names; readings marked *[inferred]* are judgment.

## 1. Bottom line

- **Our agent** (fair search over the true simulator, no hidden information) reaches **A0 85.7%, A10 52.5%,
  A20 8.0% (Act-3 win), A20 Heart 0.3%** on fresh 2,000-seed slices. Two of the four month targets were met
  (A0 ≥ 50%, A10 ≥ 35%); A20 ≥ 25% and A20 Heart ≥ 15% were not.
- **State of the art was not reached.** The best fair published agent (spire-engine's ironclad-v1, run on its own
  engine) wins A20 Act 3 in **19.2%** of 6,144 unseen seeds; ours wins 8.0% in our simulator. The SOTA plan's
  claims C1 (> 22% A20 Act 3) and C2 (> 8% A20 Heart) were both tested and **not met**.
- **The simulator** (`latioswang/sts_lightspeed`) had its known crashes and two rule-order gaps fixed; it ran
  8,000 re-baseline games with 0 crashes and is unchanged against 1,765 real-game recordings.
- **GPU spend:** $10.06 of the $20 cap (instances labelled `sota-*`; other users of the shared vast.ai account
  spent $5.23 that is not counted).

## 2. The agent and its levels

What it is: per-decision Monte Carlo tree search in the simulator with random playouts and a hand-set fight
value, a learned root prior, and a strategy layer of knowledge-base rules plus a learned run-value network
(V, trained on about 519,000 runs). Details: `research/breakthrough/00_internal_map.md` §1.

| Track (1× search, 2,000 fresh seeds, simulator cb0390e) | Win | Month target |
|---|---|---|
| A0 | 85.7% | ≥ 50% — met |
| A10 | 52.5% | ≥ 35% — met |
| A20 (Act-3 boss) | 8.0% | ≥ 25% — not met |
| Heart track (A0 with keys; win = Heart) | 28.3% | — |
| A20 Heart (F47, measurement) | 0.3% | ≥ 15% — not met |

Milestones on the held-out test split: A0 66.6% early in the month (M5, 500 seeds); Heart track 35.0% at 2×
search (F49, 500 seeds).

What did not work, each tested with paired seeds and closed: a learned leaf value in place of playouts (F52:
−23.8 points at A0); measured card-value tables (E3: no gain on held-out decisions); single-parameter tuning,
deck-value refinements and several rule bundles (see `00_internal_map.md` §2 for the full tried-map).

## 3. Simulator (owner mandate of 2026-11-10: "fix all the sim bugs")

Merged to `latioswang/sts_lightspeed` master (fast-forward only):
- **cb0390e — crashes.** The post-combat action queue left a stale end pointer, so a power card's after-use
  effect ran twice (the SIGSEGV in `moveToDiscardPile`); `ViolenceAction` overflowed a 64-slot list; assert
  handlers dereferenced a null searcher. All six known crash seeds now finish.
- **469ee23 — card-use relics act in the order gained.**
- **1b3b779 — start-of-turn relics act in the order gained.**
- Checks: real-game regression unchanged (1,466 pass / 250 limited / 49 known, environment-only failures);
  ASan+UBSan 160 games, 0 errors; re-baseline of the four bests within ±1 point, 0 crashes in 8,000 games.
- Deferred with reasons (2026-11-10 20:13): the Bomb's order among end-of-turn powers, Strength/Dexterity
  outside the status map, Rampage under Double Tap + Duplication, Empty Cage auto-removal, the full-belt
  potion reward. None affects the agent's measured games *[inferred]*.

## 4. The state-of-the-art attempt (2026-11-16 → 12-02)

**Plan.** Research digests, four competing plans, adversarial reviews and two red-team reports produced
`research/breakthrough/PLAN.md` (revision 2): a cheap stage 0 to locate the gap, then one route.

**Stage 0 — where the gap is** (`STAGE0_REPORT.md`), same 1,000 A20 seeds, our strategy under four pilots:

| Fight pilot | A20 Act-3 win |
|---|---|
| Our fair search, 1× | 7.8% |
| Our fair search, 16× | 12.7% |
| Our search given the true future, 4× | 24.8% |
| Lightspeed's clairvoyant searcher, 40,000 simulations | 23.7% |

Reading: both strategy and fight play bind. Boss re-fights (E2) showed our pilot caps any drafting policy
below 25% (weak evidence, 0.8 SE). The leader was reproduced on its own engine (E5a: 18.7% on unseen seeds).
The owner chose **Route L: learn on the leader's engine.**

**Route L results** (all on 1,024–2,048 fresh A20 seeds, greedy unless stated):

| Step | What | Result | Verdict |
|---|---|---|---|
| 1 | The leader's look-ahead search on top of ironclad-v1 | 18.9% vs 18.5% greedy (+0.4) | adds nothing |
| 2 | Heart fine-tune (leader's Watcher recipe: Act-3 boss 1, Heart +9, 0.15 per key; 1,300 updates) | Heart 0.3%; Act 3 cleared ≈ 5% (ironclad-v1 20.9%) | killed (gate: Heart ≥ 3%) |
| 3 | Act-3 fine-tune (ironclad-v1's own recipe, lower learning rate, more boss practice) | dev 22.2% vs 16.3%; **sealed claim set 20.8% vs 20.1%** | C1 (> 22%) not met |

ironclad-v1 on every fresh set we drew: 19.1, 18.5, 20.9, 16.3, 20.1% → **19.2% ± 0.5** over 6,144 seeds
[computed]. Its author's 27.5% with look-ahead and 21.9% greedy (on the author's own evaluation seeds) did not
carry over to unseen seeds.

*[inferred]* Why Route L stopped: ironclad-v1 is the best checkpoint of its own run (the model card reports
lower scores at later updates), and its recipe used human data that is not public (human A20 boss fights for
practice, imitation of human winners' choices). Without that data, further PPO at A20 moved it by 0–2 points;
for the Heart, the network learnt to collect keys within 200 updates and then could not pay for them.

## 5. Spend

| Item | Cost |
|---|---|
| Stage 0 E5 + Route L step 1 (reproduction, speed, look-ahead) | $2.25 |
| Route L step 2 (Heart fine-tune) | $5.29 |
| Route L step 3 (Act-3 fine-tune, incl. one hung and one externally stopped host) | $2.52 |
| **Total (sota-* instances)** | **$10.06 of $20** |

Other users of the shared vast.ai account spent $5.23 in the same period (`deflake-bundle`, `rtm-pr66146-e2e`,
`c4-qwen21-10items`, `rtm-eagle3-split`); by the owner's ruling of 2026-11-20 it is not counted.

## 6. If the work resumes

*[inferred]* The measured ceiling for "more of the same" is reached on both lines. What has not been tried and
has a mechanism behind it:
- **Search as teacher** (expert iteration): the leader's trainer already supports `--search-weight`, where a
  look-ahead improves the moves the network learns from. This is the AlphaZero ingredient neither line used
  at scale. It needs its own plan and a budget well above the remaining $10.
- **Human data:** the leader's gains came from human A20 boss fights and choices; an equivalent public source
  would be the cheapest lever if one exists.
- **Our simulator:** our strategy under a clairvoyant pilot reaches ≈ 24%, so a stronger fair pilot remains the
  bottleneck there; the closed leaf-value line should stay closed.

Open housekeeping: the simulator build directories were lost in the 2026-12-01 container change
(`research/setup.sh` rebuilds them); the sealed sets C1-A20, C2-A20H and SPARE (our simulator) are still unread;
L3-C1 (leader's engine) is used.
