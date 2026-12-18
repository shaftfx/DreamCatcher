# Weekly Review

Overwritten by the Friday weekly routine each week. Prior reviews live in git history.

## Week of 2026-12-14 → 2026-12-18 (2026-W51, 5 sessions; no D3 day; Fri quad witching)

_Written 2026-12-18 ~22:20 UTC by the weekly routine. Recap issue #66. Checked against Alpaca this run: account, open orders (5 GTC trails `new`), all orders since 12/14 (3 trail fills, 0 entries), 1W 15-min and 1M daily portfolio history, IEX daily bars for SPY/QQQ, the 5 holdings, the 3 exited names, SPGI and MU, and `/calendar` for next week. Open issues/PRs re-read: no user comment on any._

### Performance
- Starting equity: $99,553.26 (Fri 12/11 close)
- Ending equity: $99,286.45 (Fri 12/18 close, EOD; Alpaca after-hours $99,274.57)
- Week return: **−0.27%** (−$266.81)
- SPY week return: **+3.11%** (705.35 → 727.31, IEX). QQQ +5.87% (640.19 → 677.80)
- **Excess vs SPY: −3.38%**, the worst weekly lag since inception
- Drawdown low (15-min): $99,007.86 at the 09:30 ET bar Wed 12/16 (the WMT trail fill) = **−0.55%** vs the week start, **−1.46%** from the $100,475.28 peak. D5 kill line $90,427.75; D1/D4 never close.
- The account never closed a day above the week start (WTD Mon −0.14, Tue −0.36, Wed −0.43, Thu −0.28, Fri −0.27).
- Daily excess: Mon +0.99, Tue +1.05, Wed −1.17, Thu **−3.15** (SPY +3.30%), Fri −1.11.
- Since inception (10/23 close $100,000): account **−0.71%** vs SPY −4.28% (759.83 → 727.31) → **+3.57% excess**, down from +6.72% a week ago. One up week gave back almost half the cumulative edge.

**Attribution.** Deployment fell from 18.5% to 11.7% as three trails filled. Nothing was bought.
- **Cash:** ≈ 85% average cash × SPY +3.11% ≈ **−2.6 pts**. The same lever that produced +2.54 pts in W50 took it back this week.
- **Book:** $18,386.43 at the 12/11 marks → −$266.81 = **−1.45%** vs SPY +3.11%, about **−0.7 pts** at the account level. The book fell in a +3% week.
- **Exits:** TGT, WMT and NOC sold for ≈ −$247 vs their 12/11 marks. All three fired Mon–Wed, near the week's low, before the Thu–Fri +4.5% SPY rebound. At Friday's close they were ≈ **$200** above the exit prices (TGT 166.80 vs 162.50 = +$56; WMT 121.76 vs 119.63 = +$40; NOC 560.85 vs 535.04 = +$103).
- **Held 5 names:** ≈ −$20 together. DHR +$108 (+5.0%), CTAS +$15, KO −$19, LIN −$38, CL −$87.
- **Capture:** the book lagged SPY on the way up (W48 ≈ +3.8% vs +5.53%; W51 −1.45% vs +3.11%) and matched it on the way down (W49+W50 ≈ 1.0×). Selection has been negative in both directions.

### Trades
- Entries: **0** (C1 0/3, the third straight zero-entry week. C2 had 1 slot open Mon–Tue and 3 from Wed. No name passed F+T at premarket on any day.)
- Exits: **3**, all 10% trailing stops
- Wins / Losses: **0 / 3**
- Avg R per closed: **−0.28R** (realized ÷ original risk $)
- Best: **NOC** (−$20.09, −0.09R), the least bad
- Worst: **WMT** (−$148.78, −0.61R)

| Ticker | Exit (UTC) | Fill | Entry | Realized | R | Held | hwm vs entry |
|---|---|---|---|---|---|---|---|
| TGT | 12/14 14:39 | 162.50 | 164.89 | −$31.02 | −0.15R | 15 td | +9.7% |
| WMT | 12/16 14:35 | 119.63 | 127.46 | −$148.78 | −0.61R | 23 td | +4.5% |
| NOC | 12/16 20:22 | 535.04 | 540.06 | −$20.09 | −0.09R | 29 td | +10.4% |

- **Inception tally: 6 closed, 0 wins / 6 losses, realized −$496.45, avg −0.36R.** All six exits were trailing-stop fills. No position has reached its +20% target or the +15% S3 tightening.

### Open positions (12/18 close)
| Ticker | Qty | Cost | Current | Unrl % | Days (trading / cal) | Trail stop (hwm) | Trail vs entry | Cushion to trail |
|---|---|---|---|---|---|---|---|---|
| DHR | 10 | 236.01 | 233.17 | −1.20% | 34 / 49 | 214.61 (238.45) | −9.1% | 8.0% |
| KO | 26 | 94.76 | 93.48 | −1.35% | 33 / 46 | 90.50 (100.56) | −4.5% | 3.2% |
| CTAS | 11 | 222.48 | 224.49 | +0.90% | 28 / 39 | 207.42 (230.47) | −6.8% | 7.6% |
| LIN | 4 | 514.29 | 495.64 | −3.63% | 28 / 39 | 480.55 (533.94) | −6.6% | 3.0% |
| CL | 25 | 99.30 | 95.20 | −4.13% | 16 / 23 | 90.45 (100.50) | −8.9% | 5.0% (S2 92.35 is 3.0% away) |

- **5/8, three C2 slots open.** Market value $11,594.13 (11.7%), cash $87,692.32 (88.3%) = buying power, multiplier 1. Unrealized −$216.74. Risk from close to trail ≈ $630 (0.63% of equity).
- All 5 GTC 10% trailing stops re-verified live on Alpaca this run (status `new`, qty = position, stops/hwm as tabled).
- Nothing near S3 (best CTAS +0.90%). The nearest risks are CL (3.0% above S2) and LIN (3.0% above its trail).

### Step 4: closed trades
- **TGT** (−$31, −0.15R). Entry framework: F (Q3 comps +5.6%, sales guide raised) and T were valid at entry. Catalyst: none planned (half size F+T). It rallied to +9.7% (hwm 180.86, 12/4), then gave it all back after two Sell downgrades (Roth, Goldman). The trail exit at the Mon open was mechanically correct. It is dead-zone case #3. The stock closed Fri at 166.80, above the entry.
- **WMT** (−$149, −0.61R). F was valid at entry (Q3 FY27 beat, guide raised again). Entered on 11/23 with the price at its 8 EMA. Peak hwm was only +4.5% (133.19). It drifted down and the trail filled 40 seconds after the Wed open at −6.1%, just above where S2 (118.54) would have cut it. The exit was correct by the rules. The F thesis didn't break; the stock just never worked. It is the week's one real loss, and it came from a half-size staples name in a falling tape.
- **NOC** (−$20, −0.09R). On thesis the whole time (Navy contract award 12/9). hwm +10.4% (596.02, 12/4), then a −4.2% slide on a +1.1% SPY day took out the trail 38 minutes before the Wed close. It is the third dead-zone round trip (after MMM and TGT): ≈ $224 of open gain became −$20. A 7% trail from the hwm would have exited near 554.30, ≈ +$57. NOC closed Fri at 560.85.

**Open positions, thesis check:**
- **CTAS:** on thesis and strengthened. Q2 FY27 beat and FY27 raised again on 12/17 (rev $12.24–12.30B, adj EPS $5.55–5.61). The FTC/UniFirst decision is still an open binary. Calendar day 39 at +0.90%, inside the exit #5 band.
- **DHR:** recovered +5.0% on the week (222.37 → 233.17), back above S2 with 8% cushion to the trail. Still day 49 inside the ±3% band, with no forward catalyst before Q4 earnings in late January.
- **KO:** day 46, −1.35%, inside the band. Trail only 3.2% below. No catalyst until Q4 earnings in February.
- **LIN:** −3.63%, just outside the band. Its trail is the closest to the price (3.0%). On thesis by news; weak on price.
- **CL:** −4.13%, 3.0% above S2. Day 23. Bounced +1.0% Fri. On thesis by news. North America organic (−1.6%) was the weak spot at entry, and the price hasn't recovered since.
- **Stops creeping toward entry without progress:** none this week. The two that had crept close (TGT, NOC) were the ones that filled.

**Exit #5 counterfactual (running, per the W49 lesson):** closing KO at its 12/2 close (94.72) and DHR at its 11/30 close (228.98), vs holding to 12/18: KO −$32.2, DHR +$41.9 → holding is now **+$9.7 better**. W49 +$58, W50 −$80, W51 +$10. It is noise around zero. The rule's real cost is the capital it leaves sitting in names that don't move, not P&L. CTAS has now joined KO and DHR inside the band past day 30.

### What worked
- **Every rule held.** No D3 day this week. C1 0/3, C2 never above 8. All trails were live all week, and S4 never triggered. D1, D4 and D5 never came close. The three exits were automatic trail fills; nothing was overridden.
- **No forced entries.** Three slots were open from Wed and nothing was bought to fill them. By the written playbook, nothing was queued that failed a gate.
- **Research quality held up.** Premarket sourced CTAS's FY27 raise, JBL's FY27 raise and MU's Q2 guide from the 8-Ks themselves, removed RSG on its pre-committed trigger, and kept blackout names off the list.
- **MU wasn't chased.** It closed +7.2% into its print on Thu and fell −6.4% Fri (862.03 → 806.55). A Fri open entry on the F+T rule's spirit would have lost money.

### What didn't
- **Cash cut both ways.** 88% cash produced +2.54 pts of excess in W50's −3.1% week and cost about −2.6 pts in W51's +3.1% week. Over 8 weeks the weekly excess has tracked about −0.8 × SPY's weekly return. The account's edge so far is mostly being underinvested in a falling market, not stock selection.
- **Selection was negative.** The book returned −1.45% while SPY rose +3.11%. Three of the five held names fell in a +3% week.
- **Trail exits fired at the low.** All three exits came Mon–Wed, before the rebound, and the names were ≈ $200 above the exit prices by Fri. That's what a 10% trail does in a V, and one week is not a reason to change it. But the realized record is now 0/6, and every exit has been a trail fill.
- **The dead zone took its third round trip.** NOC: +$224 at the high, −$20 realized. The 3-name total is now ≈ $700 of peak open gain → −$63 realized. The intermediate-S3 proposal has been on the table since W48 without a decision.
- **The 4EMA-stack gate blocked every candidate.** It lives in `routines/open.md` and the premarket checklist, but not in STRATEGY.md leg 3. SPGI (reclaimed its 50d 12/17, RSI 48, F ✅) and MU (+8% over its 50d, RSI 60, F ✅) both passed the written leg 3 on 12/17–12/18 and were held back only by a mixed stack. In a V-rebound the 8/12/21 EMAs cross late, so the gate lets names in only after much of the move. The cost isn't proven: SPGI is +1.6% since its reclaim; MU −6.4% the next day.
- **Ops, still unfixed:** 15 draft PRs are still open (#12 … #63; #63 is new this week). Crons are still plain UTC (DST flips Sun 2027-03-14). No issue or PR has a user comment. None of the W45–W50 proposals has been answered.
- **Watchlist is thin:** 5 names (SPGI, ICE, MA, JBL, MU), below the 8–15 target, and none is F+T-ready.

### Self-grade: **D**
The rubric is direct: underperformed SPY with no rule violations = D. The account returned −0.27% while SPY returned +3.11% (−3.38% excess, the worst week since inception). Every rule was followed, so this is not an F. But the rules can't explain the lag away: about −2.6 pts came from sitting 88% in cash through a rebound, and about −0.7 pts came from a book that lost money in a +3% week, including three trail exits at the week's low that would have been worth ≈ $200 more by Friday. The decisions made were sound by the playbook (no chasing MU, no forcing entries, research sourced to filings), which keeps it from feeling like a broken week. But the W50 "B" was mostly the same cash position going the other way, and an honest reading of the two weeks together is roughly a C/D: about flat to SPY over the pair, with negative selection.

Running grades: W44 C, W45 B, W46 D, W47 B, W48 D, W49 C, W50 B, **W51 D**. The grade still tracks the inverse of SPY's week.

### Strategy adjustments proposed (PROPOSALS, not applied)
1. **New: decide what idle cash is for.** At half size (≈ 2.4% each) and C2 = 8, a full book is only about 20% deployed, so the account is structurally about 80% cash. The weekly excess behaves like a short-SPY bet (≈ −0.8 × SPY). Options for the user: (a) accept it and judge the account on downside protection, (b) put part of idle cash into SPY itself as a benchmark sleeve so cash stops being a market-timing bet, or (c) allow full-size (5%) entries when all three legs align. This is a mandate question for the user, not a tuning knob.
2. **Codify or drop the 4EMA-stack gate (carried since W47, now the binding constraint).** It has blocked every candidate for three weeks with three slots open. Options: move it into STRATEGY.md leg 3 as written; loosen it to "8 EMA > 21 EMA and price > 50d"; or keep it and add a shadow log. Until the user rules, premarket should log a would-be entry price for any name blocked *only* by the stack, so the gate's cost can be measured instead of argued.
3. **Intermediate S3 (carried; evidence now 3 of 3).** A 7% trail once the **hwm** is ≥ +9–10% over entry. MMM, TGT and NOC together reached ≈ $700 of open gain and realized −$63. A 7% trail from the hwm would have exited each at roughly +2% to +3%.
4. **Give exit #5 an owner and a definition (carried since W48).** CTAS, KO and DHR are all inside the ±3% band past day 30. The running counterfactual is about zero (+$10 to hold). The open question is capital use, not P&L.
5. **Fix the open routine's push target (carried from W47)** and close the 15 draft PRs (#12/#17/#21/#25/#28/#30/#37/#39/#42/#45/#47/#51/#53/#55/#63). Their content is already summarized on main.
6. **Carried, still open:** regime-scaled deployment (W48); a cap of 3 names per sector (W50; staples are now 2 of 5, so less urgent); the regulatory-headwind wording in the universe filter; DST-proof all crons with `CRON_TZ=America/New_York` before Sun 2027-03-14.

### Lessons added to learnings.md
- [risk] Cash is symmetric. The +2.54 pts it earned in W50 came back as −2.6 pts in W51. Weekly excess has tracked about −0.8 × SPY for 8 weeks. Don't credit cash-driven excess to skill, and grade the pair of weeks together.
- [entry] An unwritten gate became the binding constraint: the 4EMA stack blocked every F-qualified candidate for three weeks. In a V-rebound it admits names late. Log would-be entries for names blocked only by the stack, so its cost can be measured.

### Notes for next week (2026-W52, Christmas)
- **Calendar (Alpaca `/calendar` confirmed):** Mon 12/21–Wed 12/23 full days; **Thu 12/24 early close 13:00 ET**; **Fri 12/25 closed**. Q3 GDP + PCE Wed 12/23 (not D3). **No D3 day.** C1 resets 0/3 Mon 12/21. Thu's EOD routine fires 3 hours after the close, and the midday routine (12:30 ET) runs 30 minutes before it. Holiday volume will be thin: don't loosen the 1.0× relative-volume gate.
- **Holdings catalysts:** none scheduled. CTAS still has the FTC/UniFirst binary, with no date.
- **Risks to watch:** CL is 3.0% above S2 (92.35). LIN is 3.0% above its trail (480.55). KO is 3.2% above its trail (90.50).
- **Watchlist priorities, if a name passes F+T:** SPGI #1 (F ✅, back above its 50d; needs the stack). MU #2 on a base above its 50d. Don't buy the post-print fade. JBL #3 only on a pullback holding about 280 with RSI < 70. ICE and MA watch-only (F ⚠️). Premarket should add names: 5 is below the 8–15 target.
- **Regime:** SPY 727.31, still under its 50d (≈ 743) after a +4.5% two-day rebound. QQQ is closer to reclaiming. If SPY reclaims its 50d, the stack-gate cost becomes more visible. Track it.
