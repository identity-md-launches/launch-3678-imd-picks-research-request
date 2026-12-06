# IMD PICKS research — stage 1 of 3 (statistics specialist)

Question: for three events on 2026-12-06/07 UTC (Ottawa Senators at Montreal Canadiens, Orlando Magic at
Cleveland Cavaliers, Washington Wizards at New York Knicks), what do opponent-adjusted season form, rest,
goalies and injuries say about the full-win probability at candidate lines, before any odds are considered?

Deliverable: `specialist-stats.md` (the same file is also written to `artifacts/specialist-stats.md`, the
path the brief names). One `## N. <Away> vs <Home>` section per event, then sources and `## Agent`.

Limits
- Forecasts only: no odds, EV, tiers or bet verdicts. Those belong to the markets specialist and the final
  reviewer, neither of which ran in this stage.
- Probabilities are model inferences from the cited data, with ranges; nothing is guaranteed.
- Facts were fetched 2026-12-06 between 21:31 and 21:35 UTC and can change before start time (the Ottawa
  goalie is expected, not confirmed; Jarrett Allen and OG Anunoby are day-to-day).
- NBA lineups, rotation minutes and usage were not obtained; NBA injury point values are stated assumptions.
- The models are simple (Poisson goals, normal margins) and were not back-tested here.

## Stage 2 — markets specialist

Deliverable: [`specialist-markets.md`](specialist-markets.md). It reuses Stage 1 probabilities, records one-book feed quotes for both sides of moneyline/spread/total markets, converts prices and calculates implied probability and conditional EV, and reports line movement and unresolved source/rule differences.

The quote pages were observed around 2026-12-06 21:37 UTC but expose no underlying quote timestamp; prices and availability were not confirmed directly at DraftKings. Exact settlement rules/jurisdiction remain unresolved, including a potential overtime mismatch for totals. Accordingly all value tiers are point-estimate screens and any actionable decision remains NO BET pending independent price and settlement confirmation. The odds are not blended across books and no final reviewer ran in this stage.
