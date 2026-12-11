# Weekly Review

Overwritten by the Friday weekly routine each week. Prior reviews live in git history.

## Week of 2026-12-07 → 2026-12-11 (2026-W50, 5 sessions; Wed 12/9 FOMC D3, Thu 12/10 CPI D3)

_Written 2026-12-11 ~22:15 UTC by the weekly routine. Checked against Alpaca this run: account, positions, open orders, closed orders since 12/4 21:00 UTC (none), 1W 15-min portfolio history, SPY/QQQ IEX daily bars, Alpaca news for the holdings. Trigger prompts re-read with `list_triggers`; open PRs/issues re-read (none has a user comment). Recap issue #59._

### Performance
- Starting equity: $100,067.27 (Fri 12/4 close)
- Ending equity: $99,553.26 (Fri 12/11 close, EOD; Alpaca after-hours $99,506.46 on a thin CL mark, see notes)
- Week return: **−0.51%** (−$514.01)
- SPY week return: **−3.13%** (728.16 → 705.35, IEX). QQQ −2.20% (654.57 → 640.19)
- **Excess vs SPY: +2.62%**
- Drawdown low (regular session, 15-min): $99,524.12 at 15:15 ET Fri 12/11 = **−0.54%** vs the week start, **−0.95%** from the $100,475.28 peak. D5 kill line $90,427.75; D1/D4 never close.
- Week high: $100,229.60 (15-min, Mon 09:30 ET). No new peak.
- Since inception (10/23 close $100,000): account **−0.45%** vs SPY −7.17% (759.83 → 705.35) → **+6.72% excess** over 7 weeks.
- Daily excess: Mon +0.89, Tue −0.51, Wed (FOMC) −0.08, Thu (CPI) +2.57, Fri −0.30.

**Attribution.** Deployment flat at 18.5–18.9% all week (no trades).
- **Book (positions only):** $18,900.44 → $18,386.43 = **−2.72%** vs SPY −3.13% → selection ≈ +0.41 pts on the book, ≈ **+0.08 pts** at the account level.
- **Cash:** ≈ 81% × SPY −3.13% ≈ **+2.54 pts**. Cash did essentially all of the +2.62%.
- **Downside capture:** the "defensive" book fell 0.87× SPY's drop. Over W49+W50 the book is −3.17% vs SPY −3.23% (≈ 1.0×).
- Per name, 12/4 close → 12/11 close:
  - Up: CTAS +$7.81 (+0.32%), the only green name.
  - Down: **TGT −$163.02 (−7.09%)**, DHR −$100.10 (−4.31%), LIN −$95.40 (−4.51%), NOC −$73.24 (−3.12%), WMT −$42.37 (−1.76%), KO −$37.44 (−1.51%), CL −$10.25 (−0.41%).

### Trades
- Entries: **0** (C1 0/3; C2 8/8 all week; Wed/Thu D3; SPGI's conditional queue lapsed Fri because no slot opened)
- Exits: **0**
- Wins / Losses: **0 / 0** (nothing closed)
- Avg R per closed: **n/a**
- Best (open, from entry): NOC +$113.72 (+5.26%, +0.51R vs its $221.12 original risk)
- Worst (open, from entry): DHR −$136.40 (−5.78%, −0.58R vs $236.00)
- Best / worst on the week: CTAS +$7.81 / TGT −$163.02
- Inception tally unchanged: 3 closed, 0/3, −0.43R avg, −$296.56 realized. **Still n = 3 closed after 7 weeks.**

### Open positions (12/11 close)
| Ticker | Qty | Cost | Current | Unrl % | Days (trading / cal) | Trail stop (hwm) | Trail vs entry | Cushion to trail |
|---|---|---|---|---|---|---|---|---|
| DHR | 10 | 236.01 | 222.37 | −5.78% | 29 / 42 | 214.61 (238.45) | −9.1% | 3.5% (**S2 219.49 is 1.3% away**) |
| KO | 26 | 94.76 | 94.20 | −0.59% | 28 / 39 | 90.50 (100.56) | −4.5% | 3.9% |
| NOC | 4 | 540.06 | 568.49 | +5.26% | 26 / 37 | 536.42 (596.02) | **−0.7%** | 5.6% |
| CTAS | 11 | 222.48 | 223.09 | +0.27% | 23 / 32 | 207.42 (230.47) | −6.8% | 7.0% |
| LIN | 4 | 514.29 | 505.07 | −1.79% | 23 / 32 | 480.55 (533.94) | −6.6% | 4.9% |
| WMT | 19 | 127.46 | 124.35 | −2.44% | 13 / 18 | 119.87 (133.19) | −6.0% | 3.6% |
| TGT | 13 | 164.89 | 164.30 | −0.36% | 13 / 18 | 162.77 (180.86) | **−1.3%** | **0.9%** |
| CL | 25 | 99.30 | 98.67 | −0.63% | 11 / 16 | 90.45 (100.50) | −8.9% | 8.3% |

- **8/8 (C2 full).** Market value $18,386.43 (18.5%), cash 81.5%. Unrealized −$149.95. Risk from close to trail ≈ $883 (0.89% of equity).
- All 8 GTC 10% trailing stops re-verified live on Alpaca this run (status `new`, qty = position, stops/hwm as tabled).
- Nothing at S3 (best NOC +5.26%). DHR is the S2 candidate.
- Sector mix: KO, CL, WMT, TGT = 4 of 8 names (≈ 51% of the book) in consumer staples / staples-adjacent retail.

### Step 4: closed trades
None closed. No entries. Second straight week of pure position management.

**Open positions, thesis check:**
- **TGT:** the week's loser, and the dead-zone warning from W49 played out. hwm 180.86 (+9.7%) on 12/4, then 176.84 → 164.30 (−7.1%) in five sessions, giving back ≈ $215 of open gain. Goldman cut it to Sell (PT $138) late 12/10, a week after Roth's Sell. Thesis check per the W49 research lesson: the entry claim was Q3 comps +5.6% on traffic and a raised FY26 sales guide. Neither downgrade contradicts those reported numbers, so exit #4 isn't met; the trail (0.9% away) governs. A weak Monday open likely fills it at ≈ −$27, which frees a C2 slot.
- **DHR:** off thesis on price, not on news. −4.3% on the week, closed 12/10 under its 50d, 1.3% above S2. Calendar day 42 with hwm only +1.0% over entry. If Monday's midday sees ≤ 219.49, S2 cuts it (≈ −$165).
- **NOC:** on thesis (Navy contract award 12/9), −3.1% on the week. Trail still 0.7% under entry after a +10.4% hwm. The dead zone hasn't cost money here yet.
- **LIN:** −4.5% on the week with the CPI-day selloff (−2.3% Thu). A post-offering stabilisation notice (12/11) is housekeeping. On thesis.
- **CTAS:** flat, the only green name. The HSR timing agreement with the FTC ended Fri 12/11 (FTC suit already filed 12/2). **Q2 FY27 earnings Thu 12/17** is next week's held-position binary.
- **KO, WMT, CL:** on thesis, small drifts. KO is calendar day 39, inside the exit #5 band. WMT/Lowe's appliance partnership (12/11), no thesis impact.

### What worked
- **All rules held.** D3 respected Wed (FOMC) and Thu (CPI); C2 8/8 respected (SPGI's conditional queue lapsed correctly when no slot opened at 09:35 Fri, with no later re-check); 8/8 trails live all week; D1/D4/D5 never close.
- **Exposure discipline did the work on a −3% week.** The account lost 0.51% while SPY lost 3.13%. That's the 81% cash, not skill, but it's the posture the rules produce, and it held.
- **No panic on downgrades.** TGT took two Sell calls in eight days and the routines checked them against the F-leg claim rather than selling on the headline. Right by the playbook, even though the trail will probably take it out anyway.
- **Premarket's conditional queue was a good adaptation.** Staging SPGI "only if `/positions` ≤ 7 at 09:35" let the open routine act on a slot that might appear without breaking C2.

### What didn't
- **Selection was about zero, and the "defensive" book wasn't defensive.** Book −2.72% vs SPY −3.13% (0.87× downside capture). Over two weeks it has tracked SPY almost 1:1 on the way down, after lagging on the way up in W48. Seven of eight names fell.
- **The dead zone cost real money this time.** TGT went from +9.7% to −0.4% with no rule able to act. An intermediate S3 triggered at +10% would have missed TGT by 0.3 pts. NOC still sits at hwm +10.4% with its trail 0.7% under entry; a 7% trail from 596.02 would be 554.30 (≈ +$57 locked vs ≈ −$15 now).
- **Exit #5 is still unowned, a third week, and the counterfactual flipped.** Closing KO at its 12/2 close (94.72) and DHR at its 11/30 close (228.98) would now be ≈ **$80 better** than holding (KO $13.5, DHR $66.1). Last week the same calculation was +$58 in favour of holding.
- **Ops, still unfixed:** `bull-open` (re-read this run) still has no Step 0 and still pushes from its session branch; this week added draft PRs #51, #53, #55, so **14 draft PRs are open** (#12 … #55). Crons are still plain UTC (DST flips Sun 2027-03-14). No issue or PR has a user comment, and none of the W45–W49 proposals has been answered.
- **Watchlist is thin:** 4 names (SPGI, RSG, ICE, MA), below the 8–15 target. If TGT and DHR both exit next week, only one F+T-ready name is available for two slots.

### Self-grade: **B**
By the letter of the rubric this is an **A**: +2.62% excess (≥ +1%), no rule violations, learnings logged. It's graded B, as W45 (+2.76%) and W47 were, because ≈ +2.54 pts of the excess came from holding 81% cash through a −3.13% SPY week and only ≈ +0.08 pts from selection. The account lost money in absolute terms, seven of eight names fell, and the book's 0.87× downside capture says the names didn't defend. The decisions that were made were sound and consistent (D3 days respected, downgrades checked against the F-leg, SPGI's conditional queue handled cleanly), which keeps it above a C. But the week's one avoidable cost, TGT's round trip through the +10–15% dead zone, was flagged in W49 and nothing in the current rules could act on it, and the exit #5 ambiguity cost ≈ $80 this week.

Running grades: W44 C, W45 B, W46 D, W47 B, W48 D, W49 C, **W50 B**. The pattern holds: the grade is roughly the inverse of SPY's week. Excess has tracked about −0.8 × SPY's weekly return for all seven weeks.

### Strategy adjustments proposed (PROPOSALS, not applied)
1. **Give exit #5 an owner and a definition (carried from W48, three weeks overdue).** Midday step: "If a position is within ±3% of entry *at the check* and was entered 30+ calendar days ago, close it." Or write down the strict reading. Running counterfactual of the "no owner → hold" default: W49 +$58, W50 −$80 (cumulative ≈ −$22 vs closing). Due now under the loose reading: KO (day 39, −0.59%).
2. **Intermediate S3 (carried; refined).** 7% trail once the **hwm** is ≥ +10% over entry. Evidence: MMM (≈ $85 left), TGT (+9.7% hwm → −0.4%; missed at +10%, ≈ $43 saved at +9%), NOC (would lock ≈ +$57 now). If the user wants TGT-type cases caught, +8% hwm is the next step down, but don't fit a threshold to one name.
3. **Fix the open routine's push target (carried from W47).** Add the Step 0 clone + `git push origin HEAD:main` to `bull-open`, then close the 14 draft PRs (#12/#17/#21/#25/#28/#30/#37/#39/#42/#45/#47/#51/#53/#55); their content is summarized on main.
4. **Regime-scaled deployment (carried from W48).** Full size above SPY's 50d, half below. SPY is ≈ 6% under its 50d, so nothing changes now.
5. **New: cap of 3 names per sector.** 4 of 8 names are consumer staples / staples retail (KO, CL, WMT, TGT). They sold off together in W49, and the book's downside capture was ≈ 1.0× across W49–W50. A cap would push the next slot into a different sector.
6. **Carried, still open:** codify or drop the 4EMA-stack check; regulatory-headwind wording in the universe filter; DST-proof all crons with `CRON_TZ=America/New_York` before Sun 2027-03-14 (re-read: all five still plain UTC).

### Lessons added to learnings.md
- [risk] The "defensive" names gave 0.87× downside capture on a −3.1% SPY week and ≈ 1.0× over two weeks. Cash defends; the names haven't. Measure up/down capture before calling the book defensive.
- [exit] The exit #5 counterfactual flipped from +$58 (hold) to −$80 (close) in one week, driven by DHR. A flat name with no catalyst after 30 days has lopsided outcomes: the likely exits are S2 or the trail.
- [exit] The dead zone cost money: TGT hwm +9.7% → −0.4% in five sessions. A +10% trigger would have missed it; report near-misses when proposing thresholds.

### Notes for next week (2026-W51)
- **Calendar:** **no D3 day** (no FOMC, CPI or NFP). PPI Tue 12/15; retail sales + industrial production Wed 12/16; claims, housing starts and Philly Fed Thu 12/17; UMich final Fri 12/18. All five days are entry-eligible. C1 resets 0/3 Mon 12/14.
- **Holdings catalysts:** **CTAS Q2 FY27 earnings Thu 12/17** (also check for FTC/UniFirst news now that the HSR timing agreement has ended). EOD 12/16 should note the binary.
- **Likely exits:** TGT is 0.9% above its 162.77 trail; DHR is 1.3% above S2 219.49 (midday owns it). Either one frees a C2 slot.
- **CL after hours:** Alpaca marked CL 96.50 after the close (−2.2% vs 98.67) with no Alpaca news. Probably a thin after-hours print; premarket should check it.
- **Watchlist priorities, if a slot opens:** SPGI #1 (F+T ✅; premarket should re-stage it as conditional on `/positions` ≤ 7). RSG #2 only if its 8/12 EMA stack re-forms. ICE and MA watch-only. Premarket should add names: 4 is below the 8–15 target, and a non-staples name would help the sector mix.
- **Regime:** SPY 705.35 is ≈ 6% under its 50d and QQQ ≈ 8% under, both stacks inverted. Queues should keep stating it.
