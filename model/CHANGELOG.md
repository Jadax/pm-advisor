# PM Copilot — learning log

Newest first. Written by the daily review (and by hand) whenever the data changes the engine.

## 2026-12-07 — v0.26.4: the three "No training" players were the youth team

- **Live check:** the main squad's 18 orders are all set and match the rule; `treinos.asp?equipa=Y` lists
  **Brandon Swimm, Les Mahon, Brian Goucher — all on "None"**. The game's assistant report counts every squad,
  and the script only ever read/applied `equipa=A`.
- **Fixed:** `parseTrainingPage` stores each squad's page in `db.trainingByTeam[A|B|Y]` (the model still reads
  only A via `db.training`; growth is recorded from A), `trainingRows()` is the single accessor, and
  `trainingAdvice`/`trainingDue`/`healthCheck` cover all squads. `autoTraining` applies squad by squad
  (`equipa=A/B/Y`, staff line once from A); `refreshAll` reads the B and Y pages too.
- **Tested offline:** advice lists a youth row with no order (`Youth Kid: None -> Passing`) alongside the
  main-squad rows, and a squad with no players is skipped without a page load.

## 2026-12-07 — v0.26.3: training verified live (bulk select fix)

- **Verified on the signed-in training page:** all 18 individual orders match the rule exactly — GK Ashaari
  Out of Area (CRO 8), Baez Reflexes (HAN/CRO at 20), Kesici/Mohd Positioning (PAS 8/7 > POS 6), Zapata/Farag/
  Slater/Dziadzio Passing (PAS highest below 20), Emerson/Šustek Tackling, Zottelin/Preto Heading, Rymarz
  Technique, Brekhun/Šeremet Finishing. The game's "No training: 3" is gone.
- **Found on the page:** a second `select[name="atributos"]` — the toolbar's "apply to line" bulk select — sits
  before the player rows, so `document.querySelector` could pick it and then find no form (`autoTraining`).
  The submit form is now taken from a **player row's** select; the individual form's submit is
  `input[name=trein]` (the `submitTraining` fallback covers that).
- **Still worth knowing:** each player's option list is restricted by the game (`allowed`), e.g. Baez cannot
  train Out of Area — `trainingAdvice` already filters on it, so it never picks a skill the page won't offer.

## 2026-12-07 — v0.26.2: new recruits got no training order

- **Reported:** the game's assistant report shows "Training — No training: 3" after signing three players; the
  script never set their individual orders.
- **Cause (three flaws on the same path):** `trainingAdvice` only walked `db.squad.players`, so a signing the last
  squad read missed had no advice at all; `applyTraining` looked for `tr.sq-row` and matched on `row.dataset.jog`
  only (the parser uses any row with the select + player link and the link's id), so rows it could not match were
  silently skipped; and `trainingDue` was only due on a mismatch or every 12 h — "no order at all" was not a
  trigger if the player was not in the squad.
- **Fixed:** advice covers the union of squad and training rows (a training-only player is recommended from his
  position/weights), `applyTraining` uses the parser's row filter and matches by id or name, `trainingDue` is due
  whenever any row has no order (`noTraining`), and the submit is found as input/button/form (`submitTraining`).
  `autoTraining` also refreshes the squad first when the training page has an unknown player, so the advice uses
  his real skills instead of the position default.
- **Tested offline:** with a squad missing two training-row players, advice now lists both (`None -> Finishing`,
  `— -> Tackling`) and flags them.

## 2026-12-06 — v0.26.1: free-agent offers must beat the asking wage

- **Reported:** the game refused an offer for a free agent with "You must respect the asking price for this
  player" — wage 1.000 = his minimum asked wage 1.000, fee 12 × wage = $12.000.
- **Rule:** a free agent's fee is 12 × the wage you offer, and the offer must be **above** his asking wage; an
  equal amount is rejected (the form's +5%/+10% presets exist for this).
- **Fixed:** the board budgets `freeWage(c) = ceil(ask × 1.05)` for free agents (fee, a season of wages and the
  wage-roof check all use the offered wage), and the Expect column reads "offer 1.050/wk · 12×" instead of
  "signing fee". The buy list's note says so too. `FREE_BID` is the single place to change the margin.

## 2026-12-05 — v0.26.0: cleanup pass (no behaviour change)

- **Duplication removed:** `DENOM_ALT()` is now the only grade alternation (DENOM_RE, firstGrade, potGrades,
  the player-page reader); `fullGames()` is used by `calibrateModel`, `learnShapes` and `learnATValue`;
  `assignSlots(slots, rows, w)` replaces the three hand-rolled Hungarian blocks (XI, squad depth, bench mark).
- **Dead code:** `POS_KEY` (left over from the lineup parser) and `isLive` removed. Everything else is referenced.
- **Readability:** file header with the section order; `SEARCH_BASE`, `TALENT_AT`, `AT_CONFIRM` and the test API
  are multi-line and grouped; `viewMatch`'s advanced-tactics and attitude blocks are named functions;
  `viewSquad`'s row and the five Scout row builders are named functions with local formatters.
- **Hardening:** `crawlDivision`/`crawlElite` no longer stamp "done" when the game answered with the login page
  (they retry instead of skipping for 20 h / 7 d); the unhappy-player advice quotes Affected Quality when read.
- **Checked:** `node --check`; the offline harness (live squad) returns the same XI, MOTS table and timings as
  v0.25.5; the test-API surface is byte-for-byte the same set of names.

## 2026-12-05 — v0.25.5: cup matches were invisible to the next-match parser

- **Root cause of "my buys are not in the next match":** the next match is a **PManager Pre-Season Cup tie**
  (05/12 @ ases e duques). Cup and friendly pages have no pundit line ("distributed as follows … win %"), and
  `parseNextMatchPage` required it — it returned null, so `db.next` stayed on the next **league** match
  (09/12 vs Umtata). The panel planned and saved orders for that league match; today's cup XI was never touched.
  The lineup dropdown still lists "vs ases e duques @ 05/12/2026 (A)" first, which is what the user was looking at.
- **Fixed:** the parser falls back to the page header for cup/friendly ties — home/away from
  `.rh-team--home/--away .rh-team__name`, date from `.pj`, competition from the header line ("PManager
  Pre-Season (105) Cup"), kickoff from `.pj-kick`, weather from "Weather Forecast … Referee". Odds and points stay
  null, which the rest of the model already handles. The early block also re-reads the next match when it is over 2 h
  old, so a fixture change reaches the plan without waiting for the 2-hourly refresh.
- **Verified live:** the parser logic returns `home ases e duques / away Joburg Vikings / 05/12/2026 /
  PManager Pre-Season (105) Cup / Rain / 19:00` on the signed-in page. `p.aq` confirmed as the number (55/65) via
  `.sq-av .sq-gn`, so the v0.25.4 Affected-Quality rating is reading the right element.
- **Player ratings (game's own AQ):** Brekhun Q68 → **AQ55** (happiness 22%), Rymarz Q63 → AQ65; Zapata Q68 →
  AQ65, Farag Q64 → AQ65. On paper the buys are better; by condition they are not, and the panel now says so.

## 2026-12-05 — v0.25.4: the game's own Affected Quality; form re-read before planning

- **Found (user's panel, v0.25.3):** the plan still benched Zapata and Brekhun; health said "Form/happiness not
  read in 6 h" for 17 of 18 players, and the failed actions showed "Not logged in" from orders/training/contracts.
  The plan was built on old condition: Brekhun was Very Bad then, Normal now.
- **Why it kept the buys out:** the model guessed condition from form/experience/happiness/fitness — but the
  game prints the answer. The lineup tiles show **Brekhun Q68 / AQ55** and **Rymarz Q63 / AQ65**; Zapata Q68 /
  AQ65 vs Farag Q64 / AQ65. Affected Quality is what the engine plays them at, and it already includes form,
  experience, happiness and fitness. The fitted `formFactor` capped the happiness term at −6% (a hedge when only
  one unhappy player was in the fit), which over-rated Brekhun by ~10%.
- **Changed:** `slotScore` uses `aqFactor` = Affected Quality / Quality when the squad row carries both
  (sanity-checked to 0.55–1.3 so a misread grade can't halve the squad); the fitted factors stay as the fallback
  for players without the number. The Squad tab shows `aq N` and `happy N%`, and the Match tab prints the
  players just outside the XI with the reason ("affected quality 55 (quality 68) · happiness 22%").
- **Data freshness:** the early block now re-reads every pool player's page older than **6 h** (`DETAILS_EVERY`)
  before planning — not only during the 2-hourly full refresh, which was not running.
- **Session:** `fetchDoc` records when the game answers with the login page; the health check shows a red item
  ("reload pmanager.org"), and `refreshAll` no longer marks itself done when the squad page or a login page
  failed (it retried nothing for two hours before).
- **Not a code bug:** both buys are genuinely below their quality right now (Brekhun 22% happy, Zapata 66%).
  The panel now says so; happiness recovers 5%/day with minutes, or with a wage 25% above his ask.

## 2026-12-05 — v0.25.3: the pass froze the page; orders still old

- **Reported:** opening the fixtures page started the autopilot again ("Later matches…") and froze the page;
  the next match's Starting Eleven still had Farag (CM) and Rymarz (CF) instead of Zapata and Brekhun.
- **Why it froze:** `applyUpcoming` re-planned every later fixture on every pass, and each plan ran `motsPlan` →
  `seasonTable` (3000 Monte-Carlo seasons over the division, plus a subset of every MOTS pair). It then loaded
  each fixture in a hidden frame that could wait the full 20 s timeout, once per pass, whenever a save had
  failed (the failed save was retried forever).
- **Fixed:** later-match plans are computed with `mots: false` (they never use MOTS) and are skipped entirely
  when the next match's plan signature and the fixture list are unchanged (`db.upcomingOrders.guard`); a failed
  later match retries after 2 h, a failed next-match save after 5 min; frame timeout 12 s. `motsPlan` returns at
  once when both MOTS are used, and only the top `left + 2` fixtures by individual gain are enumerated.
- **Frequency:** a page load only starts a pass if the last one began over an hour ago (was 5 min). An open tab
  still gets one every 30 min; the heavy work stays daily (crawl 20 h, elite 7 d, refit 20 h/20 games, scan 12 h,
  refresh 2 h).
- **Orders:** the health check now marks "plan changed since the orders were saved" as failing (red) inside 3 h
  of kick-off instead of a warning.

## 2026-12-05 — v0.25.2: signings not in the XI

- **Found (live site, signed in):** the game's saved orders for 05/12 @ ases e duques had Farag (CM) and
  Rymarz (CF); today's plan has **Zapata** (CM, 14.39) and **Brekhun** (CF, 12.94 vs Rymarz 11.29). Both buys
  are in the squad, the training page and the lineups dropdown — the plan just never reached the saved orders.
- **Cause:** the whole pass ran orders last, after refresh + scouting + learning + market scan (minutes). A tab
  closed or navigated halfway through left the game on an old XI, and orders are only re-applied when the plan
  signature changes. Also `trainingDue` re-read the squad as `/plantel.asp` (whatever view the browser last
  used) instead of the Skills view — a silent stale squad path.
- **Fixed:** the squad, new players' pages and the next match's orders now run **first** (quick: no scouting),
  then the refresh/learning work, then orders again if the refresh moved the plan. A squad read older than
  10 min is refreshed before planning (was 30). A failed save no longer stamps the signature (it was never
  retried). Squad read in `trainingDue` uses `filtro=1`.
- **Board vs XI:** "XI gain today" and the market badges rated players on raw skills + talent (no form,
  fitness, experience, side) and on a slot-impact-weighted assignment, so the board could promise a start the
  XI never gave — a bought forward in Bad form on the wrong side was "an upgrade" on paper. Season 0 now uses
  `slotScore` and the same unweighted assignment as `bestXI`; later seasons keep the weighted value.
- **UI:** a non-starter now shows his best planned slot and what playing him would change today, with the
  factors (form, fitness, out-of-side) in the tooltip — answers "he's better, why is he on the bench?".
- **Data:** live squad read 05/12 (18 players); no fresh report harvest yet.

## 2026-12-04 — v0.25.1: learning ran on every page load

- **Bug:** `boot()` starts the autopilot on every page, and `autoPilot()` wrote `lastPilotAt` only in its `finally`.
  Navigating while a pass was running (it takes minutes) lost the timestamp, so the next page believed it had
  never run and restarted the whole sweep: full refresh, division crawl, elite crawl, and a model refit.
- **Bug:** the refit test compared `fittedOn` (games with full zone ratings) with `Object.keys(db.reports).length`
  (every stored report). With ≥20 reports lacking zones — normal for cup/friendly pages — it was true on every
  pass, so the 1008-point `calibrateModel` grid (~0.6–2 s of blocking JS on 580 games) ran on every page.
- **Fix:** `learn()` is gated at `LEARN_EVERY` (15 min) and compares `fullGames().length` with `fittedOn`;
  `lastPilotAt` is saved before the pass starts and a boot inside `PILOT_EVERY` (5 min) does not restart it;
  `refreshAll` and `crawlDivision` resume instead of re-fetching (per-page 10-min marks, 20-h team fixtures).
- **Data:** none — no fresh harvest since 01/11, so the fitted constants are unchanged.

## 2026-11-21 — no change (v0.25.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical (BASE 5.95, K_BEAT 1.03, K_GK 1.32, K_MID 7.39; −253.4 vs −455.2 constant-rate); only the timestamp moved, not committed.
- **Not changed:** nothing new to test; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 20 days without a harvest — open the browser pane signed in to pmanager.org before the next run so matches since 01/11 (incl. 18/11 @ Mount Ayliff, 21/11 vs Qwa-Qwa) can be graded offline.

## 2026-11-20 — no change (v0.25.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical; only the timestamp moved, not committed.
- **Not changed:** nothing new to test; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 19 days without a harvest — open the browser pane signed in to pmanager.org before the next run so recent matches (18/11 @ Mount Ayliff, 21/11 vs Qwa-Qwa) can be graded offline.

## 2026-11-19 — no change (v0.25.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical; only the timestamp moved, not committed.
- **Not changed:** no new evidence to judge v0.21–v0.25 (rating-gain bar, squad plan, depth list, learned tactic value, 5-2-3 system); weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 18 days without a harvest — open the browser pane signed in to pmanager.org before the next run so matches since 01/11 (incl. 18/11 @ Mount Ayliff, 21/11 vs Qwa-Qwa) can be graded offline.

## 2026-11-18 — no change (v0.20.2 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical (weighted BASE 5.95, K_BEAT 1.03, K_GK 1.32, K_MID 7.39; −253.4 vs −455.2 constant-rate); only the timestamp moved, not committed.
- **Not changed:** no new evidence to judge v0.20.x's per-line transfer screening; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 17 days without a harvest — open the browser pane signed in to pmanager.org before the next run so matches since 01/11 (incl. 18/11 @ Mount Ayliff, 21/11 vs Qwa-Qwa) can be graded offline.

## 2026-11-17 — no change (v0.19.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical; only the timestamp moved, not committed.
- **Not changed:** no new evidence; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 16 days without a harvest — open the browser pane signed in to pmanager.org before the next run so matches since 01/11 (incl. 18/11 @ Mount Ayliff) can be graded offline.

## 2026-11-16 — no change (v0.19.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical (weighted BASE 5.95, K_BEAT 1.03, K_GK 1.32, K_MID 7.39; −253.4 vs −455.2 constant-rate); only the timestamp moved, not committed.
- **Not changed:** no new evidence to judge v0.19.0's health check, learned pundit blend or commentary-graded tactics; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 15 days without a harvest — open the browser pane signed in to pmanager.org before the next run so matches since 01/11 (incl. 18/11 @ Mount Ayliff, 21/11 vs Qwa-Qwa) can be graded offline.

## 2026-11-15 — no change (v0.18.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical (only the timestamp moved, not committed).
- **Not changed:** no new evidence; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 14 days without a harvest — the in-browser learner keeps running, but this review can't grade matches since 01/11 (incl. 14/11 vs Bright PMB) until the pane is opened signed in to pmanager.org.

## 2026-11-14 — no change (v0.18.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639). Refit identical (only the timestamp moved).
- **Not changed:** nothing new to test; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** 13 days without a harvest — today's match vs Bright PMB (14/11) and the games since 01/11 can only be graded after a harvest from a signed-in browser pane.

## 2026-11-13 — no change (v0.18.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639).
- **Refit:** identical (weighted BASE 5.95, K_BEAT 1.03, K_GK 1.32, K_MID 7.39; −253.4 vs −455.2 constant-rate).
- **Not changed:** no new evidence to test v0.18.0's per-opponent orders; weather still 11–21 games per condition (<30), advanced tactics still confounded by team strength.
- **Watch:** 12 days without a harvest — open the browser pane signed in to pmanager.org before the next run so the matches since 01/11 (incl. 14/11 vs Bright PMB) can be graded.

## 2026-11-18 — v0.25.0 (team system: 5-2-3)
- **Formation table (new):** every shape with our squad over the 18 league fixtures, best style/passing each, expected points per game: 4-3-3 2.51, 3-4-3 2.47, **5-2-3 2.42**, 4-4-2 2.40, 5-3-2 2.27, 3-5-2 2.22, 5-4-1 1.68. 5-2-3 trails only because our 5th defender (Pinto 70) replaces a midfielder (Šustek 72) and Emerson goes wide.
- **Why 5-2-3 anyway (user's call, backed by data):** ≈100 of 144 top-league matches; and its effect beyond player quality — goals vs what the zones predict, 147 matches — is the best defence of any common shape (concedes 11% below the model). Players can be bought for it.
- **Changed:** team system (`prefs.system`, default 5-2-3; Scout tab can set any shape or auto). Recruitment, squad plan and depth are measured on the system's XI; matches play the system unless another shape is better by more than 0.15 points per game (today vs Mount Ayliff: 5-2-3 93.9% win vs 4-3-3 96.9% — played 5-2-3).
 (what the best teams do; tactics valued from data)
- **Top leagues:** the top 3 of ZA, PL, GR, PT, ES, IT, BR, HU (24 teams, last 6 league matches each = 144). **5-2-3 in ~100 of 144** (SAPredatorians 16-0 76:0, Diable flameS, TSB United, Dunaújváros: every game). Their zones: defence 10–11.7 stars, attack 7–9.6, midfield 7–10 — defence first, midfield given up (matches our fits: attack/defence decide goals, midfield least). Mostly Normal style, Short/Mixed passing. Tactics in two families: "low block" Low pressing + One-on-Ones + Man-to-Man + High balls; "high line" Offside trap + High pressing + Counter + Zonal. **Tackling Easy in ~85 of 144** (ours: Normal), High balls on in ~100.
- **Manual (AT section):** Tackling Normal = off; Easy = fewer bookings/red cards for us (and fewer injuries for them), no rating cost; Hard = more bookings, more opponent injuries, "extremely small" zone bonus. AT strength ranking: Counter-Attack highest; man-marking, pressing, offside, one-on-ones, high balls, first-time, long shots equal; then keeping style, then tackling. No stated cost for a tactic that doesn't work.
- **Data (division + elite, 406 report sides):** goals ~ zones + confirmed tactics (Poisson): ours +0.049 ±0.029, the opponent's −0.183 ±0.042 on our goals; midfield +0.088/star (was +0.048 on division data alone). The engine had +2% per tactic on all zones and assumed opponents used none. Confirmation rates: marking 76%, one-on-ones 66%, high balls 64%, counter 52%, long shots 51%, offside 51%, pressing 49%, keeping 45%; ours 47%.
- **Changed:** tactic value is learned (`learnATValue`, halved and capped: own +0.024, opponent −0.092 per confirmed tactic), applied to goals in `simulate`; our expected confirmations = tactics on × our rate (shrunk to the division's); opponents' = their recent average from reports. Tackling Easy by default (Normal if 2+ Aggressive starters); Coward/Aggressive talents valued accordingly. Weekly `crawlElite` adds the top-3's latest 4 league reports from those 8 leagues to the learning data (refits after). Shape effects with elite data: 5-2-3 (n147) concedes 11% below the model; 4-3-3 (n44) +18% scored, +10% conceded.
 (squad depth)
- **Found:** the board only valued starters. With Dziadzio suspended (1 match) the next CM is Slater (Quality 52); the backup keeper is Osman (38). Cheap players who cover a missing starter were never listed. Also confirmed: low asks are auction floors — the Quality 75–76 midfielders asking $150k–$332k (Atiencer, Ruddock, Kaufeldt) are expected to go for ≈ half their Value (~$600k).
- **Squad depth (new):** best XI re-solved with each starter missing in turn, with and without the candidate; average gain and the best single case, ranked per $1M of net cost, one per line, within the chosen budget. Today (cap): free agents Watts F 30y Q71 (+2.0, up to +4.8), Zapata M 28y Q67 (+0.95), Ovchinnikov GK 31y Q69 (up to +8.0 if Baez is out) — signing fee ≈$12k each.
 (squad plan: Formidable by 28; budget on prospects)
- **Quality from skills** (the game's own formula) matches our 17 players within ~1; grade bands are 10-point steps starting at x1 (Good 60, Very Good 61–70, Excellent 71–80) → Formidable = 81+.
- **Squad plan (new):** every XI slot's Quality now and its best season up to 28 (projection: potential, next-season potential, −25%/yr from 21, primaries first). Today none of the 11 reaches 81 — best Andrijanić 76→80; most have primaries at 19–20 already, and the rest of Quality comes from secondaries. Routes per slot: natural for the slot, reaching 81+ by 28, cheapest first; where nobody does within budget, the biggest affordable step up (+3 or more). Within the $364k cap: CM Dios 18y 52→74 (≈$188k), CF Hérard 17y 56→76 (≈$253k), RF Angelo 20y 60→76 (≈$265k). Only one player on the market reaches 81 within 80% of funds (Ivantskyj 20y 75→82, ≈$800k).
- **Budget switch** (my cap / 2× cap / 80% of funds) for the plan and Prospects; Prospects now default to the cap (the six shown before were $825k–$1M).
 (real upgrades only; prospects)
- **Bar:** buy lists (Best buys, Bid, Worth saving for) need ≥ +1.5 rating over the player replaced today (≈ +6 Quality), Best value ≥ +1.0. v0.20.2's one-per-line lists had filled empty lines with marginal picks (Schumann RB +1.0 for ≈$594k).
- **Youth scan:** the search's `prog` filter is potential (1 Terrible … 10 World Class); the scan asked for > 6 (Very Good+) under a buy-cap price. Now > 5 (Good+) up to 80% of funds: 399 under-22s in the pool, 375 Good or better.
- **Prospects list (new):** ≤21 with Good+ potential, valued by re-solving the XI in 2–5 seasons on everyone's projections (potential, the game's next-season potential once read, −25%/yr from 21, primaries first, talent); bar = +1.5 plain rating at peak; best of each line first. Today: Raav F 19 (15.2 → 17.7 @24), Kubala M 19 (14.1 → 17.8), Strenner F 18 (12.1 → 17.7), Alsúa M 20, Atılgan M 19 (Excellent), Ideris F 20. Defence (best +1.2) and keeper (+0.2) prospects don't beat our young starters' own growth.
 (every line evaluated and shown)
- **Found:** the board showed only forwards. The XI evaluation screened the top 200 candidates overall on a quick, forward-heavy score, so most defenders and midfielders never reached it. Evaluating all 818 listings: best non-forwards are real upgrades in plain rating — CM Rompas 17.4 vs 13.7 (+3.7), Kaufeldt +3.6, RB Giannini +1.4 — but weigh less per rating point in the match model (CM 0.34, RB 1.05, wingers 1.76–2.04: attacks concentrate on the wings, midfield's goal effect per star is small, both from our report fits). Keepers: nothing beats Baez by more than +0.3.
- **Changed:** screening per line (50 each); each list shows at most one pick per line (up to four), so the best defender/midfielder always appears; the plain rating gain is shown beside the weighted XI gain; real Values are fetched for the top 5 of every line (the price model was accurate where checked: Dolák est. $1.079M vs Value $1.082M).
- **Today (cap $364k):** bids — Fernández RF +3.0, Polviander CM (rating +1.8), Belinchón RB; worth saving for — Armonas RF +4.1, Fodil LB, Saeed CM (rating +3.5).
 (potential was misread everywhere; signings measured on the whole XI)
- **Found:** Federico Franco (22, FIN 17 / TEC 20, potential **Low**, next season **Bad**) was pushed as a top target (+11 "5 seasons"). The engine had his potential as "Very Good": transfer search rows now carry three grades — Quality (`pm-qv`), Affected Quality (`pm-av`), Potential — and the parser took the 2nd. Every listing's growth was projected from Affected Quality instead of potential.
- **Same layout change, three more silent misreads:** our training page (grades now badge titles only → quality/potential null for all 17 players, projections fell back to "Passable"; Brekhun is Very Bad → Terrible), the contracts page ("Excellent 74Excellent 75" — renewal rules got no potential), other teams' rosters (header "QualityAffected Quality" → quality null). All read from the badges now; the health check flags it if potentials stop being read again.
- **Growth table:** sessions recorded without a grade (skipped, not misfiled) are backfilled once under the current grade; the table is forced to rise with the grade (small samples had Low 0.113 < Bad 0.117 → pooled 0.115). Player pages now give "Potential (next season)" — the game's own forecast — used for growth from next season instead of assuming −25%.
- **Upgrade measure:** a candidate is now valued by re-solving the best XI with him in the squad, season by season on everyone's projected skills (our players grow too), weighted by slot impact. The old one-slot comparison credited Franco with +2.8 over Rymarz playing out of lane at CF. Board shows "XI gain" today and per season, and who drops out.
- **Result:** Franco XI +0.96 today, +1.3/season (was "+11.0"), now 3rd in "Bid up to your cap" behind Fernández (+3.0) and Alcaide (+2.8). Nothing within the $364k cap improves the XI by 0.5+ today, so Best buys is empty.
- pro_manager.exe (Professional Manager 1.4, 2006): its training estimate uses user-entered weights, not game formulas; its `get_data.asp` feed returns empty now.
 (self-check, post-match review, learning from outcomes)
- **Health check** after every autopilot run, shown first in the Match tab, newly failing items logged. Each check is a failure that once went unnoticed: autopilot not running before a match; squad not re-read (or the page's player count ≠ the engine's); form not read in 6 h; training orders off plan; assistant's fitness line; a player on the training page missing from the squad; next match's orders missing / not saved / not matching on re-read / older than the plan; events behind the plan; later matches without their own orders; last match not played as planned; funds, transfer board, model stale; any failed action in the last 24 h.
- **Post-match review:** each graded match now records who was missing from / added to the planned XI and whether style and passing matched; a match not played as planned is logged as a failure. (It would have caught the Brekhun problem after the first match.)
- **Pundit blend learned:** the forecast shown blends the model with the pundits; the weight (was fixed at 25%) is now the Brier-best on our graded matches, shrunk toward 25% until ~10 matches.
- **Advanced tactics graded by the game:** the commentary confirms a working tactic in fixed phrases (read off 79 division reports): keeper style, long shots, marking, one-on-ones, first-time shots, counter-attacks, high balls, pressing, offside. Record per tactic, ours and the division's: us — keeping 7/18, long shots 4/5, one-on-ones 1/1, marking 0/1; division — keeping 35/77, long shots 33/71, marking 15/26, one-on-ones 7/15, first-time shots 3/23. A tactic we've used 4+ times that is confirmed <15% of the time needs twice the skill margin from then on.
- **MOTS from the commentary** ("…played at 200%"): our uses are counted from our reports (found 04/11 @ Greater Tzaneen), and opponents' uses feed the MOTS plan. No other team used one in 79 reports.
- **14/11 vs Bright PMB:** 3–0, played exactly as planned (Brekhun, Šeremet, Kesici started); long shots, one-on-ones and keeper style confirmed, marking not.
 (every match planned per opponent; signings reach the plan at once)
- **Orders for later matches:** each match listed in Starting Eleven gets its own XI and Advanced Options against its own opponent (from their reports; no MOTS), so a match the autopilot can't reach in time plays an opponent-specific plan, not Default Orders. Saved today: 18/11 @ Mount Ayliff — no marking, attack on wings; 21/11 vs Qwa-Qwa — man-to-man, no one-on-ones, attack right; 14/11 vs Bright PMB — man-to-man, one-on-ones, rushing out, long shots, attack left. Each is re-planned with scouting, weather and MOTS when it becomes the next match.
- **Signings/sales:** every autopilot run re-reads the squad if it is over 30 min old and reads any new player's page (form, talent, integration) before planning.
- 0.17.4: player pages re-read every 2 h (form changes daily — the user's copy had Šeremet "Very Bad", Kesici "Bad" when both were "Normal").

## 2026-11-12 — v0.17.3 (the real cause: squad never refreshed)
- **Found (in the user's own browser):** the user's copy had no Brekhun at all — its stored squad was 16 players from before he signed, with old forms (Šeremet "Very Bad", Kesici "Bad"). The squad page opens on the view last picked in that browser; the user's was **Player Report**, which has no skill columns, so the parser rejected every refresh (by design) and the old squad stayed in use without any warning. The browser pane used for testing opened on Skills, so it never showed. (The 0.17.2 "row-tap" theory reproduced the same lineup but was not the cause: the user's copy had no marks.)
- **Changed:** the squad is always fetched as the Skills view (`plantel.asp?equipa=2&filtro=1`); a refresh that can't read it is logged as a failure, and the Match tab warns when squad data is over 12 h old.

## 2026-11-12 — v0.17.2 (accidental exclusions; orders re-read after saving)
- **Found:** the 14/11 orders were re-saved by the user's own copy as 4-3-3 Attacking/Short with Rymarz, Preto, Zottelin up front, Pinto RB, Mohd CD, Zonal marking, no One-on-Ones. Recomputing the plan with Brekhun, Šeremet and Kesici marked unavailable reproduces exactly that XI and those options. In the Squad tab, tapping a row marked a player unavailable — for good, with only a faded row to show for it.
- **Changed:** old marks are cleared once (listed in the Match tab); "out" is now an explicit button that lasts until the end of the next match day; the Match tab lists who is left out by hand with a "back" button. After saving, the autopilot re-reads the match's orders and checks the XI and style/passing against the plan ("saved and checked", or a ✗ entry naming what differs). The log line now lists the XI.
- **Checked:** one Save stores the lineup and Advanced Options together; re-read after saving 14/11: Baez, Andrijanić, Santos, Kesici, Mohd, Emerson, Farag, Šustek, Preto, Šeremet, Brekhun · Attacking / Short Passing.

## 2026-11-12 — v0.17.1 (lineups reach the game; upgrades must be better today)
- **Found:** Brekhun (bought on the board's advice) started none of the last 6 matches (28/10–11/11). The engine planned him at RF (13.2 vs Zottelin 10.6 there — Zottelin is left-sided and in Very Bad form), but the lineups played were the game's **Default Orders**: an old manual 3-4-3 with Zottelin RF and Brekhun on the bench. The game uses them for any match without its own saved orders, i.e. whenever the autopilot didn't run before kick-off (no pmanager tab open). Run here, the autopilot saved the match orders fine. Brekhun is now "Currently Unhappy" — no minutes is one of the manual's causes.
- **Changed:** after saving a match's orders the autopilot also writes the same plan (without MOTS) to Default Orders, so a missed match falls back to the latest plan.
- **Transfers:** picks had to beat the starter only over 5 seasons (projected growth), so a weaker player could show as an upgrade. Now every pick must be at least +0.5 rating better than the starter today; the board shows both ratings. Today: e.g. Bal 17.4 vs Farag 14.5 (CM), Opaliński 17.5 vs Šeremet 14.1 (CF), Boughara 17.7 vs Mohd 16.0 (RB); nothing at GK/LB/CD beats Baez/Andrijanić/Santos/Kesici within budget.
no change (v0.17.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639).
- **Refit:** identical to 11/11 (weighted BASE 5.95, K_BEAT 1.03, K_GK 1.32, K_MID 7.39; −253.4 vs −455.2 constant-rate). Only timestamps in params.json/report.md moved.
- **Not changed:** no new evidence; weather still <30 games per condition, advanced tactics still confounded by team strength. The script keeps learning in the user's browser regardless.
- **Watch:** 11 days without a harvest — open the browser pane signed in to pmanager.org before the next run so v0.13–v0.17 can be graded on real matches.

## 2026-11-11 — no change (v0.17.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639).
- **Refit:** identical (weighted BASE 5.95, K_BEAT 1.03, K_GK 1.32, K_MID 7.39; −253.4 vs −455.2 constant-rate).
- **Fixed (offline only):** model/report.md described the released set as "smoothest within 1 log-lik" — it has been the likelihood-weighted grid average since v0.17.0. Script untouched, so no version bump.
- **Watch:** 10 days without a harvest — open the browser pane signed in to pmanager.org before the next run so v0.13–v0.17 can be graded on real matches.

## 2026-11-10 — no change (v0.17.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639).
- **Refit:** identical to v0.17.0's release (weighted BASE 5.95, K_BEAT 1.03, K_GK 1.32, K_MID 7.39; −253.4 vs −455.2 constant-rate).
- **Not changed:** nothing new offline to test v0.17.0 against; weather still <30 games per condition, advanced tactics still confounded by team strength.
- **Watch:** open the browser pane signed in to pmanager.org before the next run so the games since 01/11 can be harvested and v0.13–v0.17 graded.

## 2026-11-09 — v0.17.0 (defence valued properly; MOTS by the final table)
- **Data:** 99 harvested division reports (198 performances). A Poisson fit of goals on zone stars: +1 star of our attack +0.213 ±0.033, +1 star of their defence −0.186 ±0.088, midfield +0.048, keeper −0.094 — attack and defence about even. The engine had attack +0.60 vs defence −0.31: its "robust" pick took the flattest K_BEAT within 1 log-lik of the best, and a flat K_BEAT makes defence matter little. That is why the transfer board kept recommending forwards.
- **Changed:** calibrateModel / fit.js now use the likelihood-weighted average of the grid (K_BEAT 0.5 and 0.6 added). In-browser refit on 77 reports: K_BEAT 1.5 → 0.90, K_GK 1.30, BASE 5.07, K_MID 6.96; best fits put defence at −0.57…−0.82 per star vs attack +0.67…+0.84. Starting values updated.
- **Transfer weights:** slot impact is measured at +1, +3 and +6 rating (season-averaged) and each upgrade is weighed at its own size — attacks pile into a side's strongest lane, so a big upgrade in a weak lane is worth more than its +1 slope (CF 0.32 per point at +1, 0.98 at +6). Board now spans F/M/D; forwards still lead because each forward is alone in his lane's zone and attacks concentrate in strong lanes (472 commentary moves).
- **MOTS:** the rest of the league season is simulated (3000 runs, all 20 remaining fixtures, each team from its reports) for every way of spending what is left, scored on final position (promotion 10, 2nd 1, 3rd 0.5, relegation −10) + 0.05/point − morale cost of a MOTS defeat − fatigue 0.15 pts per use. Rival head-to-heads count double by construction; games that can't move the table keep it. Human opponents (team page links a manager; bots show a generated one with "Manager Focus" — 7 bots, 2 humans in B-4) answer with MOTS 30% of the time if they have any left. Playoffs (2nd vs 7th/8th above, only with >3 divisions; MOTS carries into them) reserve one when 2nd is likely — none in South Africa since season 96.
- **Today:** 2nd place 100%, promotion 0% (Newcastle 42 pts, 14/14) → keep both MOTS. With Newcastle only 2 ahead the plan spends them @ Pretoria and vs Qwa-Qwa.

## 2026-11-08 — v0.16.0 (talents in tactics, right scale)
- **Scale fix:** the player page defines GS (global skill) as 0–100; our ratings run 0–20, so a talent's ±2 GS is ±0.4 rating, not ±2 (v0.15.0 overstated it 5×). Skill bonuses of AT specialists (+2 tackling…) stay on the 0–20 skill scale.
- **Our squad:** talents are now read from each player's page (`tr.vj-talent`): dos Santos Zonal Marking Specialist, Kesici and Slater Motivated Starter, Mohd Direct Pass Specialist.
- **Tactics:** every formation × style × passing (and the ATs that style turns on) is scored with the XI's talents applied, so passing/style specialists and AT specialists tilt the choice. Scripted substitutions favour Substitute Heroes (+2 GS coming on) and avoid Motivated Starters (−2 GS).
- **Transfer list:** unchanged path (valuePath → talentBonus with the plan we play), now on the right scale.

## 2026-11-08 — v0.15.0 (auto-fitness, season-wide transfer weights, published talents)
- **Training (manual §8, §16):** a player under 80% fitness when training runs (straight after the match) gets a penalised session; fitness training adds +15% after league games, +5% after cup/friendly. An assistant manager trains a skill only above quality 0 (ours is 0/5), but any assistant can switch players under a fitness line to Fitness automatically — the game does it with no tab open. The autopilot keeps that line at 80% and leaves individual orders on skills. The line was found reset to 0 once; it is now re-checked every run. Players with no individual order (new signings) only get +1% fitness.
- **Transfers (data):** a 1007-listing scan covered every line and upgrades existed at every slot, but Best buys / value / stretch / bids were all forwards. Cause: each gain was weighted by the slot's effect against the next opponent only (LF ×2.58, CD ×0.16). Slot weights are now averaged over every league fixture of the season, each opponent as their reports show them. Ratings already use all 12 skills (secondaries 37%, physicals 13% of a primary, refit from our reports).
- **Talents (manual §7):** effects are published — ±2 global skill: passing specialists +2 in their passing / −2 in others (0 in Mixed), Attack/Defense-minded ±2 by style, Motivated Starter +2 and Substitute Hero −2 as starters, AT specialists −2 global skill with +2 on that AT's skills only while it is on. Replaces guessed ±0.3.
- **Checked against TrainingPredictor v5 (2010):** per-session gain by potential (Terrible 0.004–0.048 … World Class 0.436–0.48, steps of 0.048) and ×0.75 a year from 21 agree with our measured GROWTH once staff/fitness factors are applied, and with the manual's −25%/year. Its AT skill pairs match evalATs except Low Pressing, where the manual's specialist (+2 tackling, −2 speed) backs our slower-side rule. RankingPointsCalc is national-team ranking only.

## 2026-11-08 — no change (v0.14.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639).
- **Refit:** identical (robust BASE 6, K_BEAT 1.5, K_GK 1, K_MID 8; −253.6 vs −455.2 constant-rate).
- **Not changed:** v0.13/v0.14 shipped today from in-browser data (availability, condition, rating ratios, shape and lane learning); nothing new offline to test them against. Weather still <30 games per condition; advanced tactics still confounded by team strength.
- **Watch:** open the browser pane signed in to pmanager.org before the next run so the 07/11 Umtata game, the Cup QF and new rounds can be harvested and the v0.13/v0.14 changes graded.

## 2026-11-05 — no change (v0.12.0 stays)
- **Data:** no fresh harvest (browser pane closed); local data unchanged since 01/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639).
- **Refit:** identical (robust BASE 6, K_BEAT 1.5, K_GK 1, K_MID 8; −253.6 vs −455.2 constant-rate).
- **Not changed:** no new evidence; weather still <30 games per condition, advanced tactics confounded by team strength, calibration can't be judged on 1 graded match. The in-browser learner keeps refitting on the user's side.
- **Watch:** open the browser pane signed in to pmanager.org before the next run so the Cup QF, the Greater Tzaneen MOTS game and the new rounds can be harvested and graded.

## 2026-11-08 — v0.14.0 (match commentary)
- **Data:** every report's commentary is now parsed — each attacking move credited to the side of its first-named player and the lane of that side's last-named outfielder (the finisher), goals per lane, finishers per player, and the advanced-tactic confirmations ("able to use their long shots ability", "keeper's style is confusing the forwards", "marking style working", "lacking strength", "winning one-on-ones"...). 86 division reports re-read: 472 moves, 217 of 363 goals (substitutes aren't on the report's pitch, so their moves are missed).
- **Found:** attacks pile into a side's strongest lane far more than assumed. Lane share ∝ (attack + 0.25·midfield)^4 fits 71 performances with log-lik −342.8 vs −389.7 for the old (attack + 0.5·midfield)^2 and −490 uniform; an extra right-side bias adds nothing once the exponent is 4 (right attack zones average 5.78 vs left 5.30, centre 3.14). Goal likelihood unchanged (−234.8 vs −234.4) — lanes decide where chances come from, not how many.
- **Changed:** goalRate's lane split uses learned LANE_EXP / LANE_MID (`learnLanes`, refit with the model; `model/fit.js` mirrors it). Opponent card shows where they attack (e.g. Pretoria: right 47% · centre 26% · left 26%, last 6 games).
- **Watch:** use the AT confirmations to grade our advanced-tactic calls; credit substitutes' moves.

## 2026-11-08 — v0.13.0 (availability, condition, own rating, formation learning)
- **Bug:** injured and suspended players were never excluded — Emerson (injured 3 days) was in the XI for 11/11. The squad page's status icons are now read; anyone still out on match day is left out. Unhappiness is read from the same icons.
- **Last match (07/11, 3–0 vs Umtata):** played 5-2-3 without Brekhun, Farag, Dziadzio, Šeremet (all 100% fit) — not the engine's XI. The autopilot only runs while a pmanager tab is open, so orders for that match were most likely never saved. Baez off at 59' was a plain substitution, not an injury and not one of the engine's events.
- **Condition (data):** the game's Affected Quality for all 17 players fits AQ = Q·exp(0.040·form step + 0.029·experience grade − 0.33·(1−happiness) − 0.47·(1−fitness)), rmse 1.5%. That replaces the hand-set form/fitness factors (form was read on the wrong scale: "Normal" was ignored). Happiness capped at −6% (one unhappy player in the fit; manual: minor, with a floor).
- **Team integration (manual §13–14):** worth 0.5–1 star on every zone, average of the XI; new signings start at zero (Brekhun: Terrible). Now added to our zones relative to a well-integrated XI.
- **Own rating (data):** our 17 reports regressed zone stars on the average primary / secondary / physical skill of our players in each zone (122 readings, R² 0.63): +0.35 star per primary point; secondaries −0.15 and physicals −0.02 of a primary (80% ranges −0.33…0.03 and −0.27…0.23) — the engine leans on primaries more than the game's Quality (0.37 / 0.13). Ratings now learn these ratios, shrunk toward Quality (300-reading prior): today 0.26 / 0.09. Used for our squad and the transfer list alike.
- **Formations (data):** goals for/against vs the model by shape across 77 division reports, shrunk toward 1 (8-goal prior): 3-4-3 att ×1.18 (n21), 5-2-3 def ×1.13 conceded (n18), 4-4-2 att ×1.06 (n38), 5-4-1 def ×0.88 (n7). Applied to both sides in every simulation.
- **Autopilot:** re-runs every 30 min while a pmanager tab is open, so orders don't go stale.
- **Watch:** the rating ratios as our reports grow; shape effects with small n; parse commentary (chances by player/lane, AT confirmations) next.

## 2026-11-04 — v0.12.0 (Match of the Season)
- **Rules (manual §13–14, §20):** MOTS adds "almost a whole star" to every zone, Play it Cool takes as much off; 2 MOTS per season, reset after the playoffs; league + cup, not friendlies; a MOTS defeat hurts morale badly; players tire ~1% more (league MOTS 3/4/5% by age vs 2/3/4%). Our own reports don't show attitude; `prox_adv.asp` shows the opponent's MOTS used.
- **Changed:** attitude is now ±0.9 stars on every zone (was ±8% goal rate). Season planner: every remaining league/cup fixture rated (opponent zones from their reports), gain = points with MOTS − without − 0.5 pt × P(loss with MOTS); MOTS goes to the top fixtures for the MOTS left, set on the orders page (`Team_attitude`) by the orders autopilot, and counted per season (user can correct 0/1/2).
- **Fixed:** win/draw/loss lost the probability beyond 10 goals (heavy favourites showed 97/1/0, and MOTS looked worse vs weak sides) — wins now take the tail. Next match home/away came from the pundits' line, which doesn't always list the home side first: today's away game at Greater Tzaneen was planned as a home game; fixtures now decide (odds swapped to match).
- **Today:** @ Greater Tzaneen (round 13) 84% → 96% with MOTS (+0.27 pts) and vs Qwa-Qwa Bears (round 18, +0.24) are the two picks; the rest are near-certain wins already.
- **Watch:** the morale cost of a MOTS defeat (prior 0.5 pt); whether opponents' MOTS use predicts their big games.

## 2026-11-04 — v0.11.4 (ratings matched to the game's Quality)
- **Data:** the game's Quality number for 17 players (our squad's `data-q` + Dobeš) fits Quality = 6.2 + 1.41·Σprimaries + 0.52·Σsecondaries + 0.19·Σphysicals with r = 0.999 (max error ~1 point). A secondary counts 37% of a primary, a physical 13%; our weights had 48% and 37% (physicals ~3× too heavy). Old ratings correlated 0.958 with Quality.
- **Changed:** position weights → primaries 0.333, secondaries 0.123, physicals 0.044 (GK: 0.365 / 0.135), still summing to 1. Wrong-side penalty 14% → 10% (manual §7: "small penalty"; magnitude unmeasured).
- **Checked (user question):** Dobeš (28, F RLC, 19/19, Hea 9, Pos 5) vs Zottelin (22, F L only, 20/20, Hea 1, Pos 3): same footing 14.95 vs 14.3 (game Quality 70 vs 67); at RF Zottelin is out of side → 12.9. We have no right-sided forward, so one of the left-footers always plays RF.
- **Watch:** wrong-side penalty size; professionalism's effect on 27–31 decline (Dobeš: Very Bad).

## 2026-11-04 — v0.11.3 (promotion push)
- **Goal (user):** upgrade a weak squad to win promotion; incremental upgrades welcome; every buy must stay at least this season + next (reselling quickly loses money in auctions).
- **Changed:** age limit 32 → 31 everywhere (at 32 a player has a 45% chance of retiring before next season in our prior); Best value now accepts smaller upgrades (5-season gain > 1, was 1.5). Short-term fixes = 30–31.

## 2026-11-04 — v0.11.2 (empty recruitment board)
- **Problem:** at 20% of funds every list was empty. (1) Each line read only the top 90 by main skill — elite players whose asks look cheap but whose fees (≈ half their Value) are far above a small cap. (2) The price model learned from 15 game Values, all of shortlisted (expensive) players, so it priced nearly every listing at ~$1M — even 32-year-olds asking $10k — and cheap listings never got their real Value fetched.
- **Changed:** per line, a second "band" search (main skill ≤ our weakest starter's +4), an age limit (≤32) on searches, 3 free-agent pages; the 15 biggest upgrades whose ask fits the cap get their real Value read every scan; the price model needs 25 Values and has a decline term from 27. New **Bid up to your cap** list: ask fits, expected fee doesn't — chance to win at the cap from the fee spread (log-normal around 0.5× Value, log-sd 1.15 from completed transfers: median 0.46, p90 ~2×).
- **Found:** 39 real Values — every player who improves our XI is valued ≥ ~$950k (10th pct), so ≈ $475k+ expected fee. At 20% (≈$321k) only free agents are sure buys; e.g. Gadocha (24, RF, +10.2 over 5 seasons) ~45% at $321k.
- **Watch:** record winning fees vs Value per bracket to replace the spread prior.

## 2026-11-04 — v0.11.1 (no retiring veterans)
- **Problem:** Best value was full of 36–37-year-old free agents. Their only gain is this season (they retire, and past 31 they lose skill after every training — manual §7–8), but this season counted in full against a ~$12k signing fee.
- **Changed:** this season counts only for our unplayed league rounds; chance of still playing 30–31 90%, 32 75%, 33 55%, 34 30%, 35+ 0; nobody over 32 on any list or market badge (must likely be here next season). Short-term fixes = 30–32.

## 2026-11-04 — v0.11.0 (academy speciality & youth team)
- **Rules (manual §8–10, academy page):** a speciality costs $1,000,000 once (page) + upkeep ≈ 2× the academy's weekly cost (manual: +€60k vs €30k for World Class → ≈ $30k/week here). Promoted youth get 10–20 in that skill; other non-physical skills cap at 8 (10 without); one change per season. Youth team = academy 17–18s, no matches, full training every league round; main-squad non-players get a penalty (nothing after cups/friendlies); B team max 16, reduced training, none from 22. No PM-specific community advice found (forums/Reddit/web).
- **Changed:** speciality value = Σ over random youth positions of the skill's weight (Positioning 4.6 main-skill pts/youth > Tackling = Passing 3.8 > Heading 3.1; GK skills lowest) × 10 promotions × 50% kept × $40k/pt ≈ $0.93M/season vs $0.59M cost (upkeep + fee over 5 seasons). Autopilot sets it once a season, before promotions, only with funds ≥ fee + a season of upkeep + buffer (now: need $1.87M, have $1.60M → saving). Youth-eligible players outside the XI go back to the youth team (keeps 14 players and a spare keeper — Osman stays for now as the only backup GK).
- **Watch:** the real speciality upkeep after it is set, and whether promoted positions follow the speciality (would change the pick).

## 2026-11-04 — v0.10.0 (age & resale)
- **Foreign players:** no starting-XI limit — the manual has none (the "Foreign Managers" rule is about which countries a manager may take a second team in), the Academy page shows "Minimum Number of National Players: No Limits", and the current XI is mostly non-national with no warning. Federations may add country rules by referendum later, so the script now reads that field and warns if it changes.
- **Changed:** recruitment ranks Best value on **net** cost = expected fee − discounted resale after 3 seasons (share by age at sale: ≤24 100%, 25–26 85%, 27–28 60%, 29–30 35%, 31–32 15%, 33+ 0) + a season of wages. Best buys capped at age 29 by default (switch ≤25 / ≤29 / any); older players appear only as labelled short-term fixes under Best value.
- **Watch:** replace the resale prior with real sale prices by age from transfer history.

## 2026-11-04 — v0.9.0 (training history)
- **Tracking:** every training session's exact gain per player (deduped by player + session date, with skill level, age, potential and the staff factor that applied) plus a daily skill snapshot — kept in the browser (`db.history`), up to 300 sessions / 180 days per player.
- **Changed:** projections use each player's own measured rate (blended with his grade's rate, prior = 5 sessions) and our real training conditions: share of a full session = staff level on the staff skill, 75% otherwise (84% today). Market players are projected with their grade's calibrated rate × the same factor, so buys and our squad are judged on the same training. SESSIONS = 20 full sessions/season (18 league + half-strength cups), multiplied by that factor.
- **Peak age:** kept at 26 — manual §8: progression −25%/yr from 21, losses possible from 27 (certain after 31). Revisit if tracked data shows growth stalling earlier.
- **Watch:** first per-player rates after a few league sessions; compare measured vs grade (Training → Progress).

## 2026-11-04 — v0.8.0 (recruitment)
- **Data:** live market scan — 748 listings (each line: ready upgrades filtered by our starters' main skills + under-22 prospects, plus the free-agent list), 22 game Values; 120 completed transfers from `ttransfer.asp`.
- **Found:** a listing's ask is only an auction floor (e.g. ask $75k, Value $774k). Completed transfers went for a median 0.46× the player's Value (0.66 under $250k, 0.50 at $250–750k; wide spread, p90 2×). Caveat: that page is our club's history and "Player Value" is today's value, so older deals skew low.
- **Changed:** expected cost = max(ask, 0.5 × Value) + a season of wages (free agents: 12-week signing fee); price model learns from game Values once 12+ are known. Retirement from 30 weights future seasons (0.85 → 0.6 → 0 from 35). Slot importance measured from the match model (+1 rating → expected points): LB ×2.2, LF ×2.0, GK ×1.9, RF ×1.6, CF ×1.3, midfield/CDs ×0.2–0.5 vs this opponent. Scout tab: Best buys (3) + Best value (3), one per position; Worth saving for (2); By position ordered by importance. Autopilot rescans every 12 h.
- **Watch:** learn the auction ratio from real outcomes (record Value at scan time, read the winning fee later).

## 2026-11-03 — no change (v0.7.0 stays)
- **Data:** no fresh harvest (browser pane closed); identical to 02/11 — 99 reports, 2 decisions, 1 graded match (model Brier 0.001 vs pundits 0.639).
- **Refit:** unchanged (robust BASE 6, K_BEAT 1.5, K_GK 1, K_MID 8; −253.6 vs −455.2 constant-rate).
- **Not changed:** nothing new to test; weather still <30 games per condition, advanced tactics still confounded by team strength. Most players show 0.00 skill points/week only because player histories span 2 days.
- **Watch:** the Cup QF at SAPredatorians (02/11) needs a harvest to be graded — open the browser pane signed in to pmanager.org before the next run.

## 2026-11-02 — no change (v0.7.0 stays)
- **Data:** no fresh harvest (browser pane closed); same 99 reports, 2 decisions, 1 graded match (5–0 vs Nacional, model Brier 0.001 vs pundits 0.639).
- **Checked:** residual home advantage on top of the zone ratings. Raw home/away goals 2.70/1.74, but the model already expects 258/186 vs 267/172 observed; a home multiplier H on the released set gives log-lik −253.58 (H=1) vs −253.44 (H=1.1) — no real gain, so zones already carry home/crowd. Refit unchanged (robust BASE 6, K_BEAT 1.5, K_GK 1, K_MID 8).
- **Not changed:** weather still 11–21 games per condition (<30); advanced-tactic usage is confounded by team strength; forecast calibration can't be judged on 1 graded match.
- **Watch:** grade the Cup QF at SAPredatorians (02/11) once harvested; revisit weather at 30+ games per condition.

## 2026-11-01 — v0.6.1
- **Data:** 99 division reports (+32 since 30/10), 9 opposing teams, 16 player histories (2 days).
- **Result:** Joburg Vikings 5–0 C.A. Nacional (31/10). Forecast 97% / 2% / 0% (xG ≈ 4–0); pundits 36% / 43% / 21%. Plan played: 10/11 of the planned XI, Defensive/Short. Nacional switched to 4-4-2 (usually 5-3-2).
- **Refit on 99 games:** BASE 6, K_BEAT 1.5, K_GK 1, K_MID 8 (log-lik −253.6 vs −455.2 constant-rate). Goalkeeper quality keeps mattering most; midfield control matters little once passing style is accounted for.
- **Growth table:** first observed sessions for Very Bad…Excellent; still mostly priors.
- **Changed:** forecast grading now compares the actual starting XI (the game's own shape labels differ from ours, e.g. "5-2-3").
- **Watch:** weather (6 conditions, ~15 games each) — not modelled yet; revisit at 30+ games per condition. Same for advanced tactics (most sides leave them off).
