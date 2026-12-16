# Parlay Simulation Lab

Research and paper-trading simulation of sports probabilities across football, tennis, and, next, basketball, American football, baseball, ice hockey, MMA, and esports.

This is not a betting recommendation system, not tipster copying, and it is not connected to any betting account. The goal is to measure whether a model can beat the closing market out of sample. As of 16 December 2026, the answer is: **no proven edge in any sport**. Every model tested loses to the closing market.

## Structure

- `docs/` — summarized research reports: maturation protocol, market baselines, pipelines, Asian handicap audit, cross-sport research.
- `analysis/results/` — summarized measured JSON outputs.
- `replication/results/` — summarized independent replication results from rounds 1–2, including corrections to the initial analysis.

This public repository is a summarized version. Scripts, detailed model parameters, internal notes, and tool roadmaps are not published.

## How it works

The maturation loop: primary-source research, a measurable hypothesis, a deterministic script, walk-forward evaluation without leakage, ablation, calibration / confidence-interval / multiple-testing audits, a retrospective, and a keep-or-discard decision.

Promotion gate: a model is only considered to show an indication of edge if it beats the closing market out of sample (log loss, Brier, RPS), is calibrated, is stable across leagues and seasons, and shows convincingly positive paper-trading CLV on a large sample.

## Data

Raw data is not included in this repository.

- Football: football-data.co.uk, personal use, not redistributed.
- Tennis: Valuebetennis, Tennis results and odds since 2021, https://www.valuebetennis.com/en/donnees.htm (CC BY 4.0, attribution required).

## Main findings so far

- Per-leg parlay margin compounds; long parlays destroy a small bankroll.
- The closing market is the best measured probability estimator in both football and tennis.
- Elo, Dixon–Coles, and process features add no information above the market; the optimal blend weight shrinks to zero.
- Top-league Asian handicap is the cheapest measured football market, and still historically negative.
- Tennis favourites win 68.87% of the time, yet flat ROI is still negative; underdogs are far more expensive.
- Rounds 3–6 closed the historical closing-data path: Asian handicap line shopping and sharp-vs-soft filters on Asian handicap, 1X2, and over/under 2.5 all failed the out-of-sample gate.
- Round 7 is live: timestamped forward odds snapshots and an append-only paper ledger measuring the CLV of pre-registered candidates. Summary in `docs/Ringkasan-Putaran-3-7-20261216.md`.
