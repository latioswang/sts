# Sealed claim sets (owner-approved plan, research/breakthrough/PLAN.md rev 2; reserved 2026-11-16 17:50 UTC)

Rules: each set is READ ONCE, only for a state-of-the-art claim, by the candidate named in program.md before the run.
No development, selection, calibration or debugging run may use any seed in these ranges. A second read needs the owner.

| Set | Seeds | Purpose |
|---|---|---|
| C1-A20 | fs1444700n2000 (1444700 .. 1446699) | Ascension 20 Act-3 win claim (> 22%) |
| C2-A20H | fs1446700n2000 (1446700 .. 1448699) | Ascension 20 Heart claim (> 8%) |
| SPARE | fs1448700n2000 (1448700 .. 1450699) | replacement if a set is spoilt (owner decides) |

Read log (append one line per read: date, set, candidate, result):

- **L3-C1** (spire-engine, added 2026-12-02): 2,048 A20 runs, `search_eval.py --seed-offset 700000 --runs 2048` (seeds 1,000,000–1,002,047). Read once, only by `research/tools/l3_wrapper.sh` and only if its dev gate passes, for the C1 claim on the leader's engine.
