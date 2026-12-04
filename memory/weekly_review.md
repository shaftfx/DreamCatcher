# Weekly Review

Overwritten by the Friday weekly routine each week. Prior reviews live in git history.

## Week of 2026-11-30 → 2026-12-04 (2026-W49, 5 sessions; Fri 12/4 NFP D3)

_Written 2026-12-04 ~22:15 UTC by the weekly routine. Checked against Alpaca this run: clock, account, positions, open orders, orders since 11/27 (none), 1W 15-min and 1M daily portfolio history, SPY/QQQ IEX daily bars (SMA50), Alpaca news for the holdings. Trigger prompts re-read with `list_triggers`; open PRs/issues re-read._

### Performance
- Starting equity: $100,155.20 (Fri 11/27 close)
- Ending equity: $100,067.27 (Fri 12/4 close, EOD; Alpaca after hours $100,085.40)
- Week return: **−0.09%** (−$87.93)
- SPY week return: **−0.10%** (728.86 → 728.16, IEX). QQQ +0.58% (650.805 → 654.57)
- **Excess vs SPY: +0.01%**
- Drawdown low: $99,671.41 on the 09:30 ET Thu 12/3 15-min bar = −0.48% vs the week start, −0.80% from the $100,475.28 peak. D5 trigger ≤ $90,427.75; D1/D4 never close.
- Week high: $100,226.63 (15-min, Fri 10:15 ET). No new peak.
- Since inception (10/23 close $100,000): account **+0.07%** vs SPY −4.17% (759.83 → 728.16) → **+4.24% excess** over 6 weeks.

**Attribution.** Deployment was flat at 18.6–19.0% all week (no trades).
- **Book (positions only):** $18,988.37 → $18,900.44 = **−0.46%** vs SPY −0.10% → selection ≈ −0.36 pts on the book, ≈ **−0.07 pts** at the account level.
- **Cash:** ≈ 81% × SPY −0.10% ≈ **+0.08 pts**. The two offset to +0.01%.
- Per name, 11/27 close → 12/4 close:
  - Up: NOC +$101 (+4.5%), TGT +$63 (+2.8%), DHR +$35 (+1.5%).
  - Down: **WMT −$129 (−5.1%)**, CTAS −$73 (−2.9%), KO −$56 (−2.2%), CL −$17 (−0.7%), LIN −$12 (−0.6%).
- Shape of the week: Mon–Thu tech led (QQQ +3.3%) and staples/retail sold off (book red three straight up-tape sessions); Fri NFP risk-off (SPY −1.47%, QQQ −2.61%) and all 8 names closed green. Net: the index round-tripped, the book gave back the staples slide.

### Trades
- Entries: **0** (C1 0/3; C2 8/8 all week, no slot opened; Fri was D3 NFP)
- Exits: **0**
- Wins / Losses: **0 / 0** (nothing closed)
- Avg R per closed: **n/a**
- Best (open, from entry): NOC +$186.96 (+8.66%, +0.85R vs its $221.12 original risk)
- Worst (open, from entry): DHR −$36.30 (−1.54%, −0.15R vs $236.00)
- Best / worst on the week: NOC +$101.32 / WMT −$129.39
- Inception tally unchanged: 3 closed, 0/3, −0.43R avg, −$296.56 realized. **Still n = 3 closed after 6 weeks.**

### Open positions (12/4 close)
| Ticker | Qty | Cost | Current | Unrl % | Days (trading / cal) | Trail stop (hwm) | Trail vs entry |
|---|---|---|---|---|---|---|---|
| DHR | 10 | 236.01 | 232.38 | −1.54% | 24 / 35 | 214.61 (238.45) | −9.1% |
| KO | 26 | 94.76 | 95.64 | +0.93% | 23 / 32 | 90.50 (100.56) | −4.5% |
| NOC | 4 | 540.06 | 586.80 | +8.66% | 21 / 30 | 536.42 (596.02) | **−0.7%** |
| CTAS | 11 | 222.48 | 222.38 | −0.04% | 18 / 25 | 207.42 (230.47) | −6.8% |
| LIN | 4 | 514.29 | 528.92 | +2.85% | 18 / 25 | 480.55 (533.94) | −6.6% |
| WMT | 19 | 127.46 | 126.58 | −0.69% | 8 / 11 | 119.87 (133.19) | −6.0% |
| TGT | 13 | 164.89 | 176.84 | +7.25% | 8 / 11 | 162.77 (180.86) | **−1.3%** |
| CL | 25 | 99.30 | 99.08 | −0.22% | 6 / 9 | 90.45 (100.50) | −8.9% |

- **8/8 (C2 full).** Market value $18,900.44 (18.9%), cash 81.1%. Unrealized +$364.06. Open risk, entry to trail, ≈ $1,161 (1.16%).
- All 8 GTC 10% trailing stops re-verified live on Alpaca this run (status `new`, qty = position, stops/hwm as tabled).
- Nothing at S2 (worst DHR −1.54%) or S3 (best NOC +8.66%).

### Step 4 — Closed trades
None closed. No entries. This week was pure position management.

**Open positions, thesis check:**
- **NOC:** on thesis, the book's best (+8.66%, hwm 596.02 = +10.4%). Its trail has ratcheted to 536.42, **0.7% under entry**. That's a stop near entry *with* progress, i.e. the MMM pattern: one ~10% pullback and a +10% winner exits at about breakeven. Intermediate S3 (7% trail at ≥ +10%) would have it at 554.30, locking ≈ +$57 instead of ≈ −$15.
- **TGT:** on thesis on fundamentals; Roth downgraded to Sell 12/3. hwm 180.86 (+9.7%), trail 162.77 now 1.3% under entry. Same dead zone; it's one more good day from qualifying for intermediate S3.
- **CTAS:** the week's real event. **FTC + states sued 12/2 to block the UniFirst deal**; Burry reportedly short (12/1). Midday 12/3 reviewed it and held: the entry thesis was the Q1 FY27 beat + raised guide, not the deal, and the stock recovered to flat by Friday. **HSR timing agreement ends Fri 12/11; Q2 FY27 earnings Thu 12/17** (pre-earnings window opens ~12/10). Held position, so the 5-day ER blackout doesn't force anything, but it's a two-event week ahead.
- **KO:** on thesis on the numbers, but sentiment cooled: Deutsche Bank cut to Hold (12/4), Burry disclosed a short (12/1). −2.2% on the week; stack broke earlier in the week (premarket 12/2).
- **WMT:** −5.1% on the week, the worst name, on the staples rotation (Morgan Stanley removed it from a list 11/30). No fundamental news against it; still above its 50d at entry-time levels, trail 6.0% under entry.
- **DHR:** back to −1.54% (calendar day 35). Recovered off its 11/20 low.
- **LIN, CL:** on thesis, quiet.
- **Exit #5:** see "What didn't".

### What worked
- **All rules held.** C1 0/3 (no capacity), C2 8/8, D3 respected Fri (premarket skipped research, open placed nothing), every position kept a live 10% trail, D-flags never close.
- **Holding through headlines was right.** CTAS (FTC suit), KO (downgrade + Burry), TGT (Roth Sell) all had sentiment hits; none broke the earnings/guide thesis. CTAS went −2.7% intraweek to flat; the routines didn't panic-sell and STRATEGY exit #4 (thesis broken) was correctly not invoked.
- **Exit #5 counterfactual came out in favour of holding.** Closing KO at its 12/2 close (94.72) and DHR at its 11/30 close (228.98) would have left ≈ $58 on the table vs holding to Friday (KO +$24, DHR +$34), and there was nothing ready to buy with the slots. Small sample; it's not evidence for or against the rule.
- **Routines were consistent.** Every midday/EOD applied the same strict "continuously flat" reading to exit #5 and logged it, rather than flip-flopping between readings.

### What didn't
- **Book −0.46% vs SPY −0.10%.** The all-defensive book lost the staples rotation Mon–Thu and only caught back on the NFP risk-off. Selection was roughly a wash-to-negative; the account matched SPY only because SPY round-tripped.
- **Exit #5 is still unowned, a second week.** KO sat inside the band on calendar days 30–32 and DHR re-entered it on day 35, and nothing could decide. No user response yet on the W48 proposal.
- **The +10–15% dead zone, again.** NOC and TGT are now in it (trails within 0.7% / 1.3% of entry after +10.4% / +9.7% runs). That makes three names in it so far (MMM, NOC, TGT).
- **Ops, still unfixed:** the `bull-open` trigger (re-read this run) still has no Step 0 and still runs `git push origin main` from its session branch. This week it opened draft PRs #42 (11/30), #45 (12/2), #47 (12/3); 11 open-routine draft PRs are now open (#12 … #47). **No issue or PR in the repo has a user comment** (issues #8–#49), and none of the W45–W48 proposals has been answered.
- **Deployment ceiling unchanged:** ≈ 19% invested, no slot, SPGI/RSG F+T-ready on the watchlist with nowhere to go.

### Self-grade: **C**
The account matched SPY (+0.01% excess) with no rule violations, which is a C by the rubric. It's not a B: the positive number is noise, and the book itself trailed SPY by ≈ 0.36 pts on a flat index week because staples sold off. It's not a D either: the one real decision of the week (hold CTAS through the FTC suit; hold KO/TGT through downgrades) was the right call by the playbook and was logged carefully, and the exit #5 non-action, though unowned, didn't cost money. But "mediocre decisions" is fair: no decision here *improved* the account, two process gaps (exit #5 owner, open-routine pushes) rolled over for another week, and two winners drifted into the dead zone with no rule to protect them.

Running grades: W44 C, W45 B, W46 D, W47 B, W48 D, **W49 C**. Weekly excess still tracks ≈ −0.8 to −1.0 × SPY's week; with SPY flat, it was flat.

### Strategy adjustments proposed (PROPOSALS — not applied)
1. **Give exit #5 an owner and a definition (carried from W48, now two weeks overdue).** Midday step: "If a position is within ±3% of entry *at the check* and was entered 30+ calendar days ago, close it." Or, if the user prefers the strict reading ("never left ±3% during the 30 days"), write that down. Either works; ambiguity is the problem. Currently due under the loose reading: KO (day 32, +0.93%) and DHR (day 35, −1.54%).
2. **Intermediate S3 (carried; new evidence).** 7% trail at ≥ +10% unrealized (or ≥ +10% hwm). NOC qualifies now (hwm +10.4%); TGT is 0.3 pts away. It would lock ≈ +$57 (NOC) instead of a ≈ −$15 exit. MMM was the first case (≈ $85 left).
3. **Fix the open routine's push target (carried from W47).** Add the Step 0 clone + `git push origin HEAD:main` to `bull-open`, then close draft PRs #12/#17/#21/#25/#28/#30/#37/#39/#42/#45/#47; their content is summarized on main.
4. **Regime-scaled deployment (carried from W48).** Full size when SPY > its 50d, half below. SPY is 3.4% under its 50d (753.93), so nothing changes this week either way.
5. **Carried, still open:** codify or drop the 4EMA-stack check; regulatory-headwind wording in the universe filter; DST-proof all crons with `CRON_TZ=America/New_York` before Sun 2027-03-14 (re-read: all five still plain UTC).

### Lessons added to learnings.md
- [exit] An unowned rule defaults to "no action", so measure what that default costs each week. This week it was +$58 in favour of holding.
- [exit] The +10–15% dead zone now has three cases (MMM, NOC, TGT). Quantify it in the weekly every time a trail comes within 2% of entry after a ≥ +9% run.
- [research] Sentiment hits on holdings (downgrades, short-seller disclosures, a deal lawsuit not tied to the entry thesis) aren't exit #4. Check them against the specific F-leg claim the entry rested on.

### Notes for next week (2026-W50)
- **Calendar:**
  - Mon 12/7, Tue 12/8: entry-eligible (if a slot opens).
  - **Wed 12/9 FOMC (D3)** — LOW investor day same day.
  - **Thu 12/10 CPI (D3).**
  - Fri 12/11: entry-eligible. **CTAS HSR timing agreement ends** (FTC suit already filed; watch for a PI hearing date or a deal amendment).
  - **CTAS Q2 FY27 earnings Thu 12/17.**
- **Capacity:** C1 resets 0/3 Mon; **C2 8/8**. Nothing enters unless a trail fires or the user rules on exit #5.
- **Watch for the trail:** NOC (trail 0.7% under entry), TGT (1.3% under). A ~10% pullback from hwm exits both at about breakeven.
- **Watchlist priorities, if a slot opens:** SPGI #1 (F+T ✅), RSG #2 (F+T ⚠️ just under its 21 EMA; recheck Mon). ICE, MA, LOW watch-only. Only 5 names; add if capacity appears.
- **Regime:** SPY 728.16 is −3.4% under its 50d (753.93), QQQ 654.57 −6.3% under (698.33). Still below; queues should keep stating it.
