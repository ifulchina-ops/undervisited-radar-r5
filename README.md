# Undervisited Radar

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/ifulchina-ops/undervisited-radar-r5/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/ifulchina-ops/undervisited-radar-r5/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the make.fun bounty
[u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4):
given a snapshot of games with fewer than 25,000 visits, rank up to 10 that
will break out (reach 100,000 total visits within the next 30 days).

## Method

`main.py` is a pure-stdlib Python 3 program (no third-party imports).

1. **Features (125 per game).** Trajectory features over the 14 daily visit
   counts (weighted log-slopes over several windows, end-of-window level,
   growth ratios, damped exponential projections of 30-day gains) plus
   staying-power features (favorites rate with shrinkage, session length,
   age interactions) and snapshot-relative percentiles. A platform drift
   term is estimated from established (ineligible) games.
2. **Ensemble.** Three members, each z-scored within the snapshot over
   eligible games: a logistic regression on the breakout indicator
   (weight 1.5), a gradient-boosted regressor on log 30-day gained visits
   scored as a margin over the log visits still needed (weight 1.0), and a
   pairwise-expansion ridge on the same target (weight 0.5). All members
   were fitted offline on the 12 public practice snapshots; the fitted
   weights are embedded in `main.py`.
3. **Calibration.** A probit map `p = Phi(0.48*z - 3.2 + 1.48*drift20)`
   turns the blended z-score into a breakout probability, with the
   snapshot drift shifting the whole field up or down.
4. **List length.** A seeded Monte Carlo (1,600 simulations) draws week
   kinds (quiet / normal / viral / empty) from a drift-conditioned
   posterior, samples breakout outcomes with a week-level latent shift,
   and picks the list length (0–10) with the highest expected pass points
   under the 0.2 / 0.4 / 0.6 score bars. Empty weeks are won by returning
   an empty list, and the simulation prices that in.

Two degenerate regimes get explicit handling. When the eligible field is
tiny, within-snapshot z-scores collapse (standard deviation → 0), so the
probability falls back to the members' absolute margins — predicted
log-gain minus log visits still needed, where margin 0 means the forecast
exactly meets the breakout threshold. And in the Monte Carlo, a
breakout-kind week whose breakouts all fall outside the candidate pool
scores 0 for every list length; only a truly empty week rewards the
empty list.

## Validation

- Kit checker on the 13 dev cases: **92/100** — `ex1` passes with
  `["g114"]`, 11 of 12 practice snapshots pass the 0.4 bar (the remaining
  one scores 0.398), and all three empty practice weeks return `[]`.
- Leave-one-snapshot-out cross-validation of the fitted design:
  11/12 practice passes, hidden-weighted score 86.0/100, oracle-k mean
  NDCG 0.768.
- Determinism: two full runs produce byte-identical outputs.
- Edge cases: no games → `{"ranked": []}`; all games ineligible →
  `{"ranked": []}`; a single flat game → `{"ranked": []}`.
- Runtime: worst practice case 0.89 s of solve time (cap is 2 s).

## Running

The harness contract is file-based: for each `<id>.in` in the input
directory the program writes `<id>.out` containing
`{"ranked": ["g123", ...]}`. Locally:

```sh
MAKEFUN_INPUT_DIR=/path/to/inputs MAKEFUN_OUTPUT_DIR=/path/to/outputs python3 main.py
```

Defaults are `/input` and `/output`. The program is deterministic
(fixed Monte Carlo seed) and runs in well under the 2-second per-case cap.

## License

0BSD — see `LICENSE`.
