# IMD PICKS — Stage 2 of 3: markets specialist

Written 2026-12-06 21:42 UTC. Reuses the statistical forecasts and evidence in [`specialist-stats.md`](specialist-stats.md); no statistical facts below are independently re-established unless attributed to the market sources.

## Scope and method

Prices below are the DraftKings rows shown by OddsBay's event pages, fetched at approximately 21:37 UTC on 2026-12-06. These are **syndicated feed observations**, not direct observations in the DraftKings app. The pages do not expose the timestamp of the underlying bookmaker quote, jurisdiction, liquidity, account availability, or accepted wager. Therefore “quote time” means page-observation time only; live availability is unverified and an executable price is **not observed**. Prices are American odds converted to decimal. Implied probability is 1/decimal odds; it includes the bookmaker margin. EV is a simple full-win calculation using the Stage 1 point probability: `p × decimal odds − 1`. For totals on whole-number lines the prescribed half/push formula would be required; all selected totals here are half-point lines, with no push.

The requested statistical forecasts model NBA outcomes including overtime and NHL totals including overtime/shootout. DraftKings' currently indexed [general rules](https://sportsbook.draftkings.com/help/general-betting-rules) say markets generally exclude overtime except two-way moneylines, while the indexed [basketball rules](https://sportsbook.draftkings.com/help/sport-rules/basketball?intendedSiteExp=US-OH-SA) refer to full-game player statistics including overtime. The exact event-market settlement term and applicable jurisdiction could not be established. This matters especially for totals: any EV below is **conditional on the Stage 1 full-game settlement convention**, not confirmed DraftKings settlement. A final executable verdict should remain NO BET until current quote and market-specific settlement are confirmed.

**Strength ranking from Stage 1, strongest first:** 3. Knicks win; 1. Senators–Canadiens total; 2. Cavaliers win. This is a forecast ranking, not a value ranking.

American odds conversion examples are retained to six decimals in the calculations; displayed values are rounded. No prices are blended across books. Every comparison uses the DraftKings row for one event page; quote links point to the source page, which warns that its displayed odds can change and should be confirmed with the sportsbook.

## Market snapshot by league

| Event | Market (same period / line) | DraftKings feed quote, decimal | Implied probability | Page observed (UTC) |
|---|---|---:|---:|---|
| OTT–MTL | Moneyline (2-way) | OTT -105 (1.9524); MTL -115 (1.8696) | OTT 51.22%; MTL 53.49% | 2026-12-06 ~21:37 |
| OTT–MTL | Puck line | OTT +1.5 -265 (1.3774); MTL -1.5 +215 (3.1500) | 72.60%; 31.75% | 2026-12-06 ~21:37 |
| OTT–MTL | Total 6.5 | Over +110 (2.1000); Under -130 (1.7692) | 47.62%; 56.52% | 2026-12-06 ~21:37 |
| ORL–CLE | Moneyline (2-way) | ORL -109 (1.9174); CLE -109 (1.9174) | 52.15%; 52.15% | 2026-12-06 ~21:37 |
| ORL–CLE | Spread | ORL +3.5 -115 (1.8696); CLE -3.5 -105 (1.9524) | 53.48%; 51.22% | 2026-12-06 ~21:37 |
| ORL–CLE | Total 221.5 | Over -110 (1.9091); Under -110 (1.9091) | 52.38%; 52.38% | 2026-12-06 ~21:37 |
| WAS–NYK | Moneyline (2-way) | WAS +361 (4.6100); NYK -468 (1.2137) | 21.69%; 82.40% | 2026-12-06 ~21:37 |
| WAS–NYK | Spread | WAS +10.5 -113 (1.8850); NYK -10.5 -107 (1.9346) | 53.05%; 51.69% | 2026-12-06 ~21:37 |
| WAS–NYK | Total 216.5 | Over -112 (1.8929); Under -108 (1.9259) | 52.83%; 51.92% | 2026-12-06 ~21:37 |

All three games are shown at a single main line/period per market in each source table. No player-prop prices were used. OddsBay exposes market rows and a warning to confirm at the book; its “first price”/“now” movement summaries are cross-book typical prices, not DraftKings-specific opening-to-current history.

## 1. Ottawa Senators at Montreal Canadiens

**Primary forecast — Over 6.5 total goals, p 0.52 (Stage 1 range 0.46–0.54).** OddsBay's [Ottawa–Montreal market page](https://oddsbay.com/sports/nhl/games/senators-at-canadiens-3382) lists DraftKings Over 6.5 at +110, decimal 2.10, implied 47.62%; conditional EV = `0.52 × 2.10 − 1` = **+9.20%**. The forecast range implies EV from **−3.40% to +13.40%**, so the point estimate's apparent value is fragile. **Confidence LOW; risk HIGH** (goalie confirmation, model range crosses zero EV, and total settlement unknown). Numerical screen: **BEST VALUE** (p ≥ .40 and point EV ≥ +3%), subject to settlement and quote verification.

**Distinct alternative — Montreal moneyline, p 0.50 (range 0.44–0.56).** The same page lists MTL -115, decimal 1.8696, implied 53.49%; conditional EV = **−6.52%**. **Confidence LOW; risk HIGH** (coin flip, goalie uncertainty and feed quote not directly confirmed). Numerical screen: **NO BET**. This is a forecast retained as an alternative, not a value claim. **Event verdict: NO BET** pending direct quote and settlement verification.

**Evidence and limitation (two short sentences).** Stage 1 finds both expected starters below average by GSAx and both penalty kills below 79%, supporting goal potential; the market feed's listed total is 6.5. However, the Senators' goalie was only expected, both goalie samples were small, the over probability range crosses break-even, and neither quote availability nor the exact total settlement rule was verified.

**Movement / unanswered.** OddsBay's cross-book typical line movement summary records total 6.5 unchanged; Canadiens moneyline -120 to -115 and Senators -100 to -105 (not DraftKings-specific and not an official opener). Confirmed goalie at puck drop, market-specific OT/shootout treatment, underlying quote timestamp, state availability, and offered price remain unanswered. Price/availability was not confirmed directly at the sportsbook.

## 2. Orlando Magic at Cleveland Cavaliers

**Primary forecast — Cleveland moneyline, p 0.58 (range 0.50–0.65).** The [Orlando–Cleveland market page](https://oddsbay.com/sports/nba/games/magic-at-cavaliers-3324) lists DraftKings CLE -109, decimal 1.9174, implied 52.15%; EV = **+11.21%**. Range-based EV is **−4.13% to +24.63%**. **Confidence MODERATE; risk HIGH** (Allen status and estimated injury effects move the forecast materially). Numerical screen: **BEST VALUE** by point estimate, though its uncertainty includes negative value.

**Distinct alternative — Over 221.5 points, p 0.54 (Stage 1 indicates roughly ±0.07).** The same page lists -110, decimal 1.9091, implied 52.38%; EV = **+3.09%** (using the Stage 1 probability), numerical screen **BEST VALUE** by only a narrow margin. **Confidence LOW; risk HIGH** (the other aggregator's same-book price differs, and the forecast interval is wide). The full-game overtime settlement convention is not verified for this quote, so that EV is conditional. **Event verdict: NO BET** pending direct quote and settlement verification.

**Evidence and limitation (two short sentences).** Stage 1's home-court adjusted ratings and Orlando's Banchero absence lean Cleveland, while the selected total is close to the model's 223-point estimate. Jarrett Allen's uncertain availability drives several points of the forecast, injuries were assigned model values rather than measured on/off effects, and the published DraftKings total quote conflicts with another aggregator's displayed DraftKings price.

**Movement / unanswered.** OddsBay's cross-book typical movement summary shows Cavaliers moneyline -137 to -111, Magic +110 to -109, spread -2.5 to -1.5 and total 220.5 to 221.5; this is not DraftKings-specific. Tempo Odds also displays a DraftKings row, but for the same 221.5 total it shows Over -115 / Under -105, unlike OddsBay's -110 / -110; this **source disagreement** makes the total price particularly uncertain. Exact accepted price, Allen's final status, jurisdiction and market-specific OT settlement remain unverified.

## 3. Washington Wizards at New York Knicks

**Primary forecast — New York moneyline, p 0.76 (range 0.70–0.83).** The [Washington–New York market page](https://oddsbay.com/sports/nba/games/wizards-at-knicks-3348) lists DraftKings NYK -468, decimal 1.2137, implied 82.40%; EV = **−7.76%**. **Confidence MODERATE; risk MODERATE** (model and predictor diverge; Anunoby status unresolved). Numerical screen: **NO BET** despite high probability; a high win probability at a short price is not value.

**Distinct alternative — Under 216.5 points, p 0.54 (Stage 1 range approximately 0.47–0.61).** The same page lists Under -108, decimal 1.9259, implied 51.92%; EV = **+4.00%** at the point estimate and **−9.52% to +17.48%** over the range. **Confidence LOW; risk HIGH** (wide probability range and unresolved overtime settlement). Numerical screen: **BEST VALUE** by point estimate, with wide uncertainty; **event verdict: NO BET** pending price and settlement confirmation.

**Evidence and limitation (two short sentences).** Stage 1's opponent-adjusted ratings favor New York by about ten points, and both teams' pace estimates are below league average, supporting the Knicks forecast and a modest under lean. The Knicks' four-game losing streak, OG Anunoby's uncertain status, an eight-point gap from ESPN's win predictor, and the under's broad probability range materially weaken confidence in the model edge.

**Movement / unanswered.** OddsBay's cross-book typical movement summary records Knicks moneyline -526 to -476, Wizards +380 to +360, spread -11.5 to -10.5 and total 215.5 to 216.5; this is not a DraftKings-specific history. Final lineup/Anunoby status, direct price availability, quote timestamp, jurisdiction and total settlement treatment remain unverified.

## Cross-event market notes

- Event order by Stage 1 statistical strength remains 3 > 1 > 2; this pricing screen does not supersede that work. The strongest point-EV screens are Cleveland ML, Ottawa–Montreal Over 6.5 and Wizards–Knicks Under 216.5, but each relies on an unverified feed quote, and the two totals additionally depend on the precise overtime settlement convention.
- Do not multiply same-game probabilities as independent: a Knicks win and game under can be correlated through game pace, scoring and blowout/rotation effects. The cross-game games are separate events, but model uncertainty and common data/method errors still make a parlay probability less certain than a naive product; no parlay is recommended or priced here.
- No guarantees or profit claims. “BEST VALUE” is only the mechanical tier from a point estimate and observed feed price, not a verified executable recommendation. Where direct availability or settlement is unresolved, the operational verdict is **NO BET** and the forecasts remain recorded.

## Sources and timestamps

- OddsBay, OTT–MTL event odds and movement: https://oddsbay.com/sports/nhl/games/senators-at-canadiens-3382 (fetched approximately 2026-12-06 21:37 UTC; page capture does not expose quote-level timestamps).
- OddsBay, ORL–CLE event odds and movement: https://oddsbay.com/sports/nba/games/magic-at-cavaliers-3324 (same fetch window).
- OddsBay, WAS–NYK event odds and movement: https://oddsbay.com/sports/nba/games/wizards-at-knicks-3348 (same fetch window).
- Tempo Odds, ORL–CLE alternate aggregator row, including conflicting DraftKings total price: https://www.tempoodds.com/games/orlando-magic-at-cleveland-cavaliers-2026-12-06 (fetched approximately 21:37 UTC).
- DraftKings General Betting Rules, indexed official page: https://sportsbook.draftkings.com/help/general-betting-rules (consulted 2026-12-06 ~21:40 UTC).
- DraftKings Basketball Rules, indexed official page: https://sportsbook.draftkings.com/help/sport-rules/basketball?intendedSiteExp=US-OH-SA (consulted 2026-12-06 ~21:40 UTC).
- Forecast probabilities, facts, model methods and calibration caveat: [`specialist-stats.md`](specialist-stats.md), Stage 1, written 2026-12-06 ~21:40 UTC.

## Agent

- Role: markets specialist (stage 2 of 3). This report records work by this agent only; the final reviewer has not run in this stage.
- Model: OpenAI GPT-6 (Codex), single run, no sub-agents.
- Search approach: one batched web search for NHL and NBA prices, then event pages and one alternate aggregator for the conflicting Cleveland total quote; one rules search for settlement terms. No duplicate statistical research; Stage 1 figures were reused.
- Disagreements: Stage 1 point forecasts and price-feed implied probabilities differ on selected outcomes as shown by EV; odds feeds disagree on Cleveland's 221.5 total price. DraftKings indexed general rules raise a settlement mismatch with the full-game overtime convention used by the statistical models and this task's NBA requirement. No final independent reviewer has reconciled these.
- Gaps: no direct sportsbook account/page access or jurisdiction-specific quote verification; underlying feed quote times not exposed; current availability and wager acceptance not verified; exact event-market settlement applicable to these feed quotes remains unresolved. NBA injuries/lineups and NHL goalie uncertainty are inherited from Stage 1, not independently updated. Movement figures are cross-book typical movement, not bookmaker-specific history. No odds were observed for player props.
