# IMD PICKS — Stage 1 of 3: statistics specialist

Written 2026-12-06 ~21:40 UTC. All data below was fetched between 21:31 and 21:35 UTC on 2026-12-06 (per-source times in the Sources section).
Scope: pre-odds statistical forecasts only. No prices, EV, tiers or verdicts are given here; those belong to the markets specialist and the final reviewer.

Reading guide
- **FACT** = read directly from a cited source at the stated time. Status tags: *confirmed* / *expected* / *unknown*.
- **INFERENCE** = produced by my model or judgement from those facts. Every probability in this file is an inference, never a guarantee.
- "p" is the full-win probability; the bracket is my plausible range across the scenarios tested, not a formal confidence interval.

Method in brief (same for every event)
- NHL: all-situations expected goals for/against per game (MoneyPuck), shrunk 40% toward league average (30-31 games); goalie effect from season GSAx per shot, shrunk with a 1,000-shot prior (so ~22-35% of the observed rate is kept); home ice +/-2.5% on goals; second night of a back-to-back +/-2% on goals; independent Poisson scores; regulation ties go to overtime (winner by one goal, total +1), so every NHL number here **includes OT/shootout** unless marked "regulation".
- NBA: Basketball-Reference SRS (margin adjusted for schedule strength) shrunk by n/(n+12) games; home court 2.3 pts; injury adjustments are my own point-value assumptions and are labelled as such; win/spread from a normal margin with SD 13, totals with SD 18; team totals from pace x offensive rating x opponent defensive rating over league average. All NBA numbers are **full game including OT**.
- Calibration note: the verified settled record (main picks 77.4% hit vs 65.0% forecast, n=31; Brier 0.218) points to past under-confidence. I used it only to justify not adding extra shrinkage beyond the above; it is not evidence about these games and the sample is small.

Strength order from the statistics side (before any price): **3 (Knicks) > 1 (Senators-Canadiens total) > 2 (Cavaliers-Magic)**. High probability is not value; whether any of these is a bet depends on prices I did not assess.

---

## 1. Ottawa Senators vs Montreal Canadiens

NHL, Bell Centre, starts 2026-12-07T00:00Z. First meeting of the season.

### Facts (URL + fetch time in Sources)

| Item | Status | Value | Source |
|---|---|---|---|
| Records | confirmed | OTT 19-9-3 (road 9-6-1); MTL 15-10-5 (home 6-6-3) | S1 |
| MTL goalie | **confirmed** (per DailyFaceoff, citing Renaud Lavoie, posted 2026-12-06T16:10Z) | Jakub Dobes — 11 GP, .859 SV%, 3.59 GAA, GSAx -7.0 on 277 shots | S5, S1, S4 |
| OTT goalie | **expected** ("Likely" per DailyFaceoff, citing Bruce Garrioch, posted 2026-12-06T15:46Z) | Samuel Ersson — 12 GP, .876 SV%, 3.40 GAA, GSAx -4.9 on 274 shots | S5, S1, S4 |
| Starters who are *not* expected | confirmed season lines | Ullmark (OTT) 18 GP, .931, GSAx +11.5 on 432 shots; Fowler (MTL) 19 GP, .913, GSAx +13.0 on 528 shots | S1, S4 |
| Rest | confirmed | **OTT on the second night of a back-to-back with travel**: beat TBL 4-0 at home, start 2026-12-06T00:00Z, Ullmark played 60:00 (27 saves). MTL last played 2026-12-05T18:00Z (beat FLA 4-2, Fowler 60:00), about 30 h before puck drop | S2, S3 |
| 5v5 xG share | confirmed | OTT 55% (5th of 32), MTL 52% (12th). 5v5 goals: OTT 69-48, MTL 59-52 | S4 |
| All-situations xG per game | confirmed | OTT 3.18 for / 2.85 against; MTL 3.27 for / 3.30 against; league 3.16. Actual goals per game: OTT 3.16 for / 2.84 against; MTL 2.77 for / 3.00 against | S4, S1 |
| Power play | confirmed | OTT 11.2% (12 PPG), 5v4 xGF/60 6.2; MTL 13.1% (11 PPG), 5v4 xGF/60 6.9 | S1, S4 |
| Penalty kill | confirmed | OTT 78.2% (22 PPGA), 4v5 xGA/60 8.0; MTL 78.3% (23 PPGA), 4v5 xGA/60 8.1. MTL has spent 168 min short-handed in 30 GP vs OTT 155 in 31 | S1, S4 |
| Form | confirmed | MTL last 5: L 0-6 COL, L 2-6 VGK, L 0-1 OT UTA, L 1-2 TB, W 4-2 FLA; AP preview: 3-6-1 last 10, 1.7 goals per game. OTT last 5: W 6-2 TB, L 2-3 CAR, W 3-2 NSH, L 1-5 NJ, W 4-0 TB | S1 |
| Injuries MTL | confirmed listing | Guhle (D) out, upper body; Matheson (D) injured reserve, lower body; Bolduc (RW) day-to-day; AP preview also lists Kreider out (leg) | S1 |
| Injuries OTT | confirmed listing | Foegele (LW) out, upper body; Eklund (LW) injured reserve, ankle | S1 |
| Skater leaders | confirmed | Stutzle 16 G, 20 A in 31 GP; Suzuki 11 G, 12 A; Caufield 12 G; Hutson 21 A | S1 |
| Final lineups, Bolduc's status | **unknown** | not published at fetch time | — |

### Inference

Base case (Dobes vs Ersson, OTT back-to-back): expected goals MTL 3.25, OTT 3.24.

| Market (incl. OT/SO unless stated) | p full win | Range | Note |
|---|---|---|---|
| MTL moneyline | 0.50 | 0.44-0.56 | coin flip; OTT is the better 5v5 team, MTL has home ice and rest |
| OTT moneyline | 0.50 | 0.44-0.56 | |
| Regulation 3-way MTL / draw / OTT | 0.42 / 0.16 / 0.42 | +/-0.05 | Poisson understates ties a little; real draw rate is nearer 0.21-0.23 |
| MTL +1.5 | 0.73 | 0.68-0.78 | |
| OTT +1.5 | 0.72 | 0.68-0.77 | |
| MTL -1.5 / OTT -1.5 | 0.27 / 0.27 | 0.22-0.32 | |
| **Over 5.5** | **0.62** | 0.55-0.66 | strongest statistical lean in this game |
| Over 6.0 (whole line) | win 0.52 / push 0.11 / loss 0.37 | win 0.46-0.54 | |
| Over 6.5 | 0.52 | 0.46-0.54 | |
| MTL team total over 2.5 / over 3.5 | 0.63 / 0.41 | +/-0.06 | lower (about 0.59 / 0.37) if MTL's cold finishing persists |
| OTT team total over 2.5 / over 3.5 | 0.63 / 0.41 | +/-0.06 | |
| Stutzle 1+ point | 0.64 | 0.56-0.70 | 1.16 points per GP shrunk to 1.08; model 0.66 trimmed because Poisson overstates slightly, role and PP time not verified tonight |
| Suzuki 1+ point | 0.53 | 0.45-0.60 | 0.77 points per GP; model 0.55 trimmed likewise |

Scenarios tested for the key unknown (goalies and fatigue):

| Scenario | MTL ML | Over 5.5 | Over 6.5 |
|---|---|---|---|
| Dobes vs Ersson, standard back-to-back effect (base) | 0.50 | 0.63 | 0.52 |
| Dobes vs **Ullmark** (OTT overrides the expected rest) | 0.45 | 0.58 | 0.47 |
| Fowler vs Ersson (contradicts the confirmed report) | 0.57 | 0.57 | 0.46 |
| Base, no back-to-back effect | 0.48 | 0.63 | 0.52 |
| Base, doubled back-to-back effect | 0.52 | 0.63 | 0.52 |
| Base, MTL offence built half from actual goals instead of xG (interpolated, not re-run) | ~0.48 | ~0.61 | ~0.50 |

- Key evidence: both expected starters are below-average backups this season (GSAx -7.0 and -4.9), both penalty kills are under 79%, and OTT's edge in 5v5 play is offset by MTL's home ice and OTT's back-to-back.
- Limitation: the goalie adjustments rest on about 275 shots each and the OTT starter is only "likely"; a switch to Ullmark removes roughly 0.3 goals from the total and moves the side five points toward Ottawa.
- Statistical candidates to price: primary **Over 5.5**; distinct alternative **Stutzle 1+ point** (or either team +1.5, which is high probability and usually short-priced). No side lean on the moneyline.

---

## 2. Orlando Magic vs Cleveland Cavaliers

NBA regular season, Rocket Arena, starts 2026-12-06T23:00Z. First meeting of the season.

### Facts

| Item | Status | Value | Source |
|---|---|---|---|
| Records | confirmed | CLE 10-12 (home 7-5), last 10: 4-6; ORL 10-10 (road 9-4), last 10: 7-3, won 3 straight | S1 |
| Opponent-adjusted rating (SRS) | confirmed | CLE -1.15 (MOV -0.14, SOS -1.02); ORL -2.87 (MOV -2.20, SOS -0.67) | S6 |
| Offence / defence per 100 | confirmed | CLE 117.2 / 117.4 (net -0.2); ORL 111.6 / 113.9 (net -2.3); league 114.2 | S6 |
| Pace | confirmed | CLE 99.3, ORL 96.0, league 98.1 | S6 |
| Scoring | confirmed | CLE 116.9 for, 117.0 against; ORL 107.7 for, 109.9 against | S1 |
| Rest | confirmed | No back-to-back. CLE last played 2026-12-04T01:00Z (W 116-104 at CHI); ORL last played 2026-12-03T01:00Z (W 104-96 at DAL) | S7 |
| CLE injuries | confirmed listing | **Evan Mobley out** (toe sprain, listed 2026-11-30); **Jarrett Allen day-to-day** (oblique strain, updated 2026-12-05T22:07Z); Meleek Thomas day-to-day (illness, 2026-12-06T17:49Z); Omier, Tomlin out | S1 |
| ORL injuries | confirmed listing | **Paolo Banchero out** (ankle sprain, updated 2026-12-04T17:10Z); Jonathan Isaac out (knee); Penda, Nelson out | S1 |
| Leaders | confirmed | CLE: Mitchell 25.0 ppg, Harden 6.4 apg, Allen 8.7 rpg. ORL: F. Wagner 24.6 ppg and 7.8 apg, Carter Jr. 8.8 rpg | S1 |
| ESPN matchup predictor (a model, not a price) | confirmed | CLE 57.2%, ORL 42.8% | S1 |
| Allen's availability, starting lineups, rotation minutes, usage rates | **unknown** | not published in the sources reached; how many games Mobley and Banchero have already missed was not checked | — |

### Inference

Shrunk ratings: CLE -0.74, ORL -1.79; with home court the season-form margin is CLE +3.3. Expected pace 97.2 possessions; raw points CLE 113.6, ORL 111.5 (total 225.1) before injuries.

Injury assumptions (mine, not sourced): Mobley out costs CLE about 3 pts of margin, Banchero and Isaac out cost ORL about 3.5, Allen out would cost CLE about 2.5 more; absences trim the total by about 2.

| Scenario | CLE margin | p CLE win | CLE -1.5 | CLE -2.5 | CLE -3.5 | Total | Over 221.5 | Over 223.5 |
|---|---|---|---|---|---|---|---|---|
| A: Allen plays | +3.8 | 0.62 | 0.57 | 0.54 | 0.51 | 223.1 | 0.54 | 0.49 |
| B: Allen out | +1.3 | 0.54 | 0.50 | 0.47 | 0.43 | 223.6 | 0.55 | 0.50 |
| 50/50 blend (used) | +2.6 | **0.58** | 0.53 | 0.50 | 0.47 | 223.3 | 0.54 | 0.50 |
| C: no injury adjustment | +3.3 | 0.60 | 0.56 | 0.53 | 0.50 | 225.1 | 0.58 | 0.54 |

- p CLE win 0.58, range 0.50-0.65; p ORL win 0.42, range 0.35-0.50. My number and ESPN's model (57.2%) agree closely, which is weak corroboration since both read the same season data.
- Over 219.5: 0.58; over 221.5: 0.54; over 223.5: 0.50; over 225.5: 0.45 (range +/-0.07). Team totals: CLE about 113, ORL about 110.
- Key evidence: Cleveland is the slightly better opponent-adjusted team at home (SRS -1.15 vs -2.87) and Orlando is missing its top forward, but Cleveland's 117.4 defensive rating is already poor and it is missing Mobley, possibly Allen too.
- Limitation: the result hinges on Allen's status and on injury point values I assumed rather than measured; Orlando's 9-4 road record and 7-3 last ten cut against the home side.
- Statistical candidates to price: primary **Cleveland to win** (moneyline; the spread adds nothing at -2.5 or longer); distinct alternative **over the total if it is offered at 221.5 or lower**, a thin lean. This is the weakest of the three events and a NO BET outcome would be consistent with these numbers.

---

## 3. Washington Wizards vs New York Knicks

NBA regular season, Madison Square Garden, starts 2026-12-06T23:00Z. First meeting of the season.

### Facts

| Item | Status | Value | Source |
|---|---|---|---|
| Records | confirmed | NY 12-10 (home 7-5), last 10: 6-4, **lost 4 straight**; WSH 7-15 (road 4-8), last 10: 3-7, lost 4 straight | S1 |
| Opponent-adjusted rating (SRS) | confirmed | NY +2.50 (MOV +3.27, SOS -0.77); WSH -7.56 (MOV -6.68, SOS -0.88) | S6 |
| Offence / defence per 100 | confirmed | NY 114.0 / 110.6 (net +3.4); WSH 111.3 / 118.1 (net -6.8); league 114.2 | S6 |
| Pace | confirmed | NY 95.5, WSH 97.8, league 98.1 | S6 |
| Scoring | confirmed | NY 109.4 for, 106.1 against; WSH 109.9 for, 116.5 against | S1 |
| Rebounding | confirmed | WSH offensive rebound rate 23.3% and defensive 71.3% (league 27.2 / 72.8); NY 27.7 / 75.9 | S6 |
| Rest | confirmed | No back-to-back. NY last played 2026-12-03T01:00Z (L 103-114 at MIL, second night of a road back-to-back); WSH last played 2026-12-04T00:30Z (L 121-125 at MIA) | S7 |
| NY injuries | confirmed listing | **OG Anunoby day-to-day** (hamstring soreness, updated 2026-12-05T22:06Z); Jordan Clarkson out (plantar fasciitis); Jaden Akins day-to-day | S1 |
| WSH injuries | confirmed listing | **Deandre Ayton out** (illness, updated 2026-12-06T17:18Z); Vukcevic out (hip); Okpara suspended; Champagnie, Watkins out long-term | S1 |
| Leaders | confirmed | NY: Brunson 25.3 ppg and 6.0 apg, Towns 13.3 rpg. WSH: A. Davis 24.9 ppg and 10.3 rpg, T. Young 8.8 apg | S1 |
| ESPN matchup predictor (a model, not a price) | confirmed | NY 84.4%, WSH 15.6% | S1 |
| Anunoby's availability, starting lineups, rotation minutes, usage rates | **unknown** | not published in the sources reached | — |

### Inference

Shrunk ratings: NY +1.62, WSH -4.89; with home court the season-form margin is NY +8.8. Expected pace 95.2 possessions; raw points NY 112.2, WSH 102.6 (total 214.9).

Injury assumptions (mine): Ayton out with two other bigs unavailable costs WSH about 1.5; Clarkson out costs NY about 0.3; Anunoby out would cost NY about 2.

| Scenario | NY margin | p NY win | NY -7.5 | NY -8.5 | NY -9.5 | NY -10.5 | Total | Over 214.5 | Over 216.5 |
|---|---|---|---|---|---|---|---|---|---|
| A: Anunoby plays | +10.0 | 0.78 | 0.58 | 0.55 | 0.52 | 0.49 | 214.9 | 0.51 | 0.46 |
| B: Anunoby out | +8.0 | 0.73 | 0.52 | 0.49 | 0.45 | 0.42 | 214.9 | 0.51 | 0.46 |
| 50/50 blend (used) | +9.0 | **0.76** | 0.55 | 0.52 | 0.49 | 0.45 | 214.9 | 0.51 | 0.46 |
| C: no injury adjustment | +8.8 | 0.75 | 0.54 | 0.51 | 0.48 | 0.45 | 214.9 | 0.51 | 0.46 |

- p NY win 0.76, range 0.70-0.83; p WSH win 0.24, range 0.17-0.30.
- **Disagreement recorded:** ESPN's model gives NY 84.4%, about 8 points above mine. My number is lower because I shrink 22-game ratings toward average and use a wide margin SD; the top of my range covers part of the gap but not all of it.
- Spread: the fair line by this model is about NY -9; NY -9.5 is 0.49 (range 0.42-0.55), so no statistical lean on either side at -8.5 to -9.5.
- Total: under 216.5 is 0.54, under 218.5 is 0.58, over 212.5 is 0.55 (range +/-0.07). Team totals: NY about 112, WSH about 103.
- Key evidence: a 10-point gap in opponent-adjusted rating (SRS +2.50 vs -7.56), New York's 110.6 defence against a Washington team that is 4-8 on the road and missing its starting centre, with both teams rested.
- Limitation: New York has lost four straight and Anunoby is uncertain; a favourite at this probability is normally priced short, so a high p here says nothing about value.
- Statistical candidates to price: primary **New York to win** (moneyline); distinct alternative **under the total if it is offered at 216.5 or higher** — a modest lean from two below-average-pace teams. I would not offer a spread pick from these numbers.

---

## Cross-event notes for the next stages

- Parlay correlation: events 2 and 3 are independent games, but any same-game combination (for example Knicks win plus under) is correlated and must not be multiplied as if independent. My three headline probabilities multiply to about 0.27 (0.62 x 0.58 x 0.76) if treated as independent; nothing here supports forcing a parlay.
- Recheck before pricing: OTT starting goalie (Ersson expected, not confirmed), Jarrett Allen, OG Anunoby. Each moves a headline number by 3-8 points.
- Odds exposure, stated plainly: the ESPN summary feed and the AP preview I parsed for injuries carry betting lines, and a few of them appeared in my raw output before the models ran. I did not record them, did not use them as inputs, and they are not reproduced here; the model inputs are the cited statistics plus the labelled injury assumptions. The injury point values were chosen after that exposure, so this stage is not strictly blind. Pointer for the markets specialist: the `pickcenter` and `odds` blocks of S1 hold a sportsbook feed that still needs its own timestamped verification.

## Sources

All fetched 2026-12-06 UTC.

- S1 — ESPN event summaries, 21:31:12Z: `https://site.web.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892873`, `https://site.web.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937098`, `https://site.web.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937099` (records, injuries, last five, leaders, goalie season lines, predictor, AP preview published 2026-12-06T09:11Z). The public pages `https://www.espn.com/nhl/game/_/gameId/401892873` and `site.api.espn.com` returned 403 from this machine.
- S2 — NHL club schedules, 21:31:34Z: `https://api-web.nhle.com/v1/club-schedule-season/OTT/now`, `https://api-web.nhle.com/v1/club-schedule-season/MTL/now`.
- S3 — NHL boxscores, 21:32:08Z: `https://api-web.nhle.com/v1/gamecenter/2026020469/boxscore` (TBL at OTT), `https://api-web.nhle.com/v1/gamecenter/2026020465/boxscore` (FLA at MTL), `https://api-web.nhle.com/v1/gamecenter/2026020478/landing` (this game).
- S4 — MoneyPuck season files, about 21:31:15Z: `https://moneypuck.com/moneypuck/playerData/seasonSummary/2026/regular/teams.csv`, `https://moneypuck.com/moneypuck/playerData/seasonSummary/2026/regular/goalies.csv` (xG, 5v5 share, 5v4 and 4v5 rates, GSAx computed as xGoals minus goals).
- S5 — DailyFaceoff starting goalies, 21:32:08Z: `https://www.dailyfaceoff.com/starting-goalies`. It attributes the reports to `https://x.com/renlavoietva/status/2129609199873319394` and `https://x.com/SunGarrioch/status/2129602855200035238`; I did not open those posts.
- S6 — Basketball-Reference 2026-27 season page, advanced team table, about 21:31:20Z: `https://www.basketball-reference.com/leagues/NBA_2027.html`.
- S7 — ESPN team schedules, about 21:31:40Z: `https://site.web.api.espn.com/apis/site/v2/sports/basketball/nba/teams/{cle,orl,ny,wsh}/schedule`.

## Agent

- Role: statistics specialist (stage 1 of 3). Only this agent ran in this stage; the markets specialist and the final reviewer have not run and nothing here is their work.
- Model: Claude Fable 5.2 (`claude-fable-5-2`), single run, no sub-agents.
- Gaps:
  - No odds, EV, tiers, settlement rules or bet verdicts — out of scope for this stage and not observed for the purpose of this report.
  - OTT starting goalie is "likely", not confirmed; MTL's is confirmed only through DailyFaceoff's relay of a reporter's post, which I did not open.
  - NBA starting lineups, Allen's and Anunoby's status, rotation minutes and usage rates were not obtained; NBA.com returned 403 and no lineup source was reached. NBA player props are therefore not forecast.
  - NBA injury point values are assumptions, not measured on/off numbers; I did not check how many games each absent player has already missed, so some of the effect may be double counted.
  - NHL special-teams and goalie samples are small (130-170 minutes, about 275 shots); Natural Stat Trick returned 403, so 5v5 figures come from MoneyPuck alone.
  - The simple Poisson model treats team scores as independent and understates regulation ties; the "half actual goals" sensitivity row is interpolated from the scenario grid rather than re-run.
  - Model parameters (shrinkage weights, home edge, back-to-back effect, SDs) are conventional choices of mine and were not fitted or back-tested here.
