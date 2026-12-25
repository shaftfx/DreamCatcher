# Weekly Review

Overwritten by the Friday weekly routine each week. Prior reviews live in git history.

## Week of 2026-12-21 → 2026-12-24 (2026-W52, Christmas: 4 sessions, Thu 13:00 ET early close, Fri 12/25 closed; no D3 day)

_Written 2026-12-25 ~22:10 UTC by the weekly routine (market closed, Christmas). Recap issue #72. Checked against Alpaca this run: account, positions, open orders (7 GTC 10% trails `new`), all orders since 12/19 (2 entry fills, 0 exits), 1W 15-min and 1M daily portfolio history, IEX daily bars for SPY/QQQ, the 7 holdings, the 3 W51 exits and the watchlist. Open issues/PRs re-read: no user comment on any (issue #66, the W51 review, included)._

### Performance
- Starting equity: $99,286.45 (Fri 12/18 close as logged by EOD; Alpaca has since re-marked it to $99,277.89)
- Ending equity: $99,518.39 (Thu 12/24 close, Alpaca official marks; EOD logged $99,509.18 before the re-mark)
- Week return: **+0.23%** (+$231.94)
- SPY week return: **+1.76%** (727.31 → 740.08, IEX). QQQ +0.44% (677.80 → 680.77)
- **Excess vs SPY: −1.52%**
- Drawdown low (15-min): $99,229.95 at 17:15 UTC Mon 12/21 = **−0.06%** vs the week start, **−1.24%** from the $100,475.28 peak. D5 kill line $90,427.75; D1/D4 never close.
- Daily excess: Mon −0.53 (SPY +0.58%), Tue **+0.37** (SPY −0.40%, MATCH Act semis selloff), Wed −0.70 (SPY +0.80%), Thu −0.64 (SPY +0.76%). The same pattern as W51: the account beat SPY only on the down day.
- Since inception (10/23 close $100,000): account **−0.48%** vs SPY −2.60% (759.83 → 740.08) → **+2.12% excess**, down from +3.57% a week ago and +6.72% two weeks ago.

**Attribution.** Deployment rose from 11.7% to 16.6% with two half-size entries. Nothing was sold.
- **Cash:** ≈ 85% average cash × SPY +1.76% ≈ **−1.5 pts**. All of the lag.
- **The 5 carried names:** $11,594.13 at the 12/18 marks → +$198.86 = **+1.72%** vs SPY +1.76%. For the first time in an up week the book roughly matched SPY. All five rose: DHR +$63, LIN +$50, CTAS +$42, CL +$28, KO +$15.
- **New entries:** AVGO +$13.30 (+0.56%), RTX +$19.80 (+0.86%). Together +$33.
- **W51 exits, marked again:** at Thursday's close NOC was 582.08 (+8.8% above its 535.04 exit, ≈ $188 on 4 sh), WMT 124.69 (+4.2%, ≈ $96), TGT 158.00 (−2.8%, the exit saved ≈ $59). Net ≈ **$225** above the exit prices. The trail exits sold near the low of the V a second week running.

### Trades
- Entries: **2** (C1 2/3): **AVGO** 6 @ 396.16 Mon 12/21, **RTX** 11 @ 209.58 Thu 12/24. Both half size (≈ 2.4% of equity), F+T, 10% trail set and verified at fill (S1/S4 ✅).
- Exits: **0**
- Wins / Losses: **0 / 0** this week (no closed trades)
- Avg R per closed: **n/a**
- Best: none closed. Best open: RTX +$19.80 (+0.09R on $230.54 risk), AVGO +$13.30 (+0.06R)
- Worst: none closed. Worst open: CL −$74.75 (−0.30R)
- **Inception tally unchanged: 6 closed, 0 wins / 6 losses, realized −$496.45, avg −0.36R.** No position has reached its +20% target or the +15% S3 tightening.
- **Volume-gate rejections (open routine):** 8 across 3 sessions. 12/22 GE 0.65×, RTX 0.26×; 12/23 GE 0.81×, SPGI 0.70×, RTX 0.69×; 12/24 GE 0.80×, SPGI 0.30×, JBL 0.22×. RTX, the fallback, passed on 12/24 at 1.37× on the half day.

### Open positions (12/24 close, Alpaca official marks)
| Ticker | Qty | Cost | Current | Unrl % | Days (trading / cal) | Trail stop (hwm) | Trail vs entry | Cushion to trail |
|---|---|---|---|---|---|---|---|---|
| DHR | 10 | 236.01 | 239.49 | +1.47% | 38 / 56 | 216.38 (240.42) | −8.3% | 9.6% |
| KO | 26 | 94.76 | 94.07 | −0.73% | 37 / 53 | 90.50 (100.56) | −4.5% | 3.8% |
| CTAS | 11 | 222.48 | 228.32 | +2.63% | 32 / 46 | 207.42 (230.47) | −6.8% | 9.2% |
| LIN | 4 | 514.29 | 508.25 | −1.17% | 32 / 46 | 480.55 (533.94) | −6.6% | 5.5% |
| CL | 25 | 99.30 | 96.31 | −3.01% | 20 / 30 | 90.45 (100.50) | −8.9% | 6.1% (S2 92.35 is 4.1% away) |
| AVGO | 6 | 396.16 | 398.38 | +0.56% | 4 / 4 | 361.06 (401.18) | −8.9% | 9.4% |
| RTX | 11 | 209.58 | 211.38 | +0.86% | 1 / 1 | 190.39 (211.54) | −9.2% | 9.9% |

- **7/8, one C2 slot open.** Market value $16,508.45 (16.6%), cash $83,009.94 (83.4%) = buying power, multiplier 1. Unrealized +$35.22. Risk from close to trail ≈ $1,270 (1.3% of equity).
- All 7 GTC 10% trailing stops re-verified live on Alpaca this run (status `new`, qty = position, stops/hwm as tabled).
- Nothing near S2 or S3. The nearest risk is KO, 3.8% above its trail.

### Step 4: closed trades and thesis check
- **No closed trades this week.** The three W51 exits were re-marked above; NOC and WMT both kept rising after their trails filled, TGT kept falling.
- **AVGO (entered Mon):** on thesis (Q4 FY26 rev +97%, Q1 FY27 guide ≈ $38.7B). It took the MATCH Act hit Tue (−2.7%) and recovered by Wed. JPMorgan named it a top 2027 semis pick (12/24). The OpenAI financing guarantee noted at entry is still the main credit-type risk. Entry framework held: it diversified away from staples and supplied the beta the W48/W51 reviews said was missing.
- **RTX (entered Thu):** on thesis, +0.86% on day 1. It was the fallback for GE, which was ranked higher but failed the volume gate three times (GE +3.1% from the 12/21 close to 360.17; RTX +2.9% over the same window, so the swap cost almost nothing this time).
- **DHR:** +2.7% on the week, +1.47% overall, day 56. Back in the ±3% band, with no catalyst until Q4 earnings in late January.
- **KO:** day 53, −0.73%. Inside the band. Trail 3.8% below, the closest in the book.
- **CTAS:** day 46, +2.63%. On thesis (Q2 FY27 beat + raise on 12/17). The FTC/UniFirst binary is still undated.
- **LIN:** +2.5% on the week, back inside the band at −1.17%.
- **CL:** day 30 at −3.01%, just outside the band. On thesis by news; up four of four sessions this week.
- **Stops creeping toward entry without progress:** none. DHR's trail ratcheted to 216.38 (hwm 240.42), still 8.3% under entry.

**Exit #5 counterfactual (running since W49):** closing KO at its 12/2 close (94.72) and DHR at its 11/30 close (228.98), vs holding to 12/24: KO −$16.9, DHR +$105.1 → holding is now **+$88.2 better**. W49 +$58, W50 −$80, W51 +$10, W52 +$88. Four weeks of noise around a small positive number. **Four names (DHR, KO, CTAS, LIN) are now inside the ±3% band past day 30, and CL reaches day 30 at −3.01%.** That's ≈ $9,400 (57% of the book) inside the band, ≈ $11,800 (71%) counting CL, in names that haven't moved in 30–56 days.

**Shadow log (stack-gate cost, first read):** SPGI was blocked for four sessions and gained +2.8% (453.98 → 466.73) before its stack restored. JBL was blocked for one session and gained +1.4% (298.54 → 302.65). MU was blocked from 12/18 and is now 760.75, −11.5% from its 859.81 ref (−5.7% from the 12/21 ref). On equal half-size weights the gate saved money net, almost entirely through MU. That's three names; it isn't proof either way.

### What worked
- **Every rule held.** No D3 day this week. C1 2/3, C2 7/8 at most. P1/P3/P4 checked at both entries (≈ 2.4% of equity, ≈ $230–240 risk, targets at entry × 1.20). All trails were live all week and S4 never triggered. D1, D4 and D5 never came close.
- **The carried book matched SPY on an up week** (+1.72% vs +1.76%) for the first time since W48, and all five names rose.
- **Two entries in a thin holiday week, both diversifying.** AVGO (semis) and RTX (aerospace) cut the staples block from 2 of 5 names to 2 of 7 and added beta. Neither was chased: AVGO entered at RSI 68.5 after its print, RTX on its first day passing the volume gate.
- **The shadow log, proposed in W51, was built and kept daily by premarket.** It gave this review its first measured read of the stack gate instead of an argument.
- **Ops:** no new draft PR this week (the last was #63 on 12/17); every routine pushed to main.

### What didn't
- **Cash cost −1.5 pts again.** At 83–88% cash, a +1.76% SPY week can't be matched. The weekly excess is still about −0.85 × SPY's weekly return (W52: −1.52 on +1.76).
- **The volume gate inverted the ranking.** GE (rank 1) was rejected three times. The fallback, RTX, got in on the half day. On thin holiday sessions the 6-minute relative-volume reading picks names by noise more than by quality. This week the cost was near zero (GE +3.1% vs RTX +2.9%), but nothing in the process guarantees that.
- **Trail exits keep selling the low of the V.** NOC and WMT are ≈ $284 above their W51 exit prices. That's the 10% trail working as designed in a V. Since inception it has produced 0 wins in 6.
- **Capital is stuck.** 57% of the book (71% with CL) has been flat for 30+ days. Exit #5 still has no owner; the counterfactual favours holding (+$88) but the opportunity cost is unmeasured.
- **Still no user response** on any proposal (W45–W51) or to any issue. 15 draft PRs (#12 … #63) are still open.

### Self-grade: **D**
The rubric says it directly: underperformed SPY with no rule violations = D. The account returned +0.23% while SPY returned +1.76% (−1.52% excess). Every rule was followed, so this isn't an F. The week was better than W51 in substance. The carried book matched SPY, both entries diversified the book and are green, and the shadow log turned a three-week argument into data. But the score is the score, and the lag came from the structural cash position (−1.5 pts) that the playbook can't fix by itself. Taken as a pair, W51+W52 lost about 4.9 pts to SPY in two up weeks. That's why the since-inception edge shrank from +6.72% to +2.12% in a fortnight.

Running grades: W44 C, W45 B, W46 D, W47 B, W48 D, W49 C, W50 B, W51 D, **W52 D**. The grade still tracks the inverse of SPY's week.

### Strategy adjustments proposed (PROPOSALS, not applied)
1. **Decide what idle cash is for (W51, top priority).** At half size and C2 = 8 the book tops out near 20% deployed. The weekly excess behaves like ≈ −0.85 × SPY. Options: (a) judge the account on downside protection, (b) hold part of idle cash in SPY as a benchmark sleeve, (c) allow full-size (5%) entries when all three legs align. This is a mandate call for the user.
2. **New: shadow-log volume-gate rejections, and decide the holiday baseline.** Have the open routine record a would-be fill (first 5-min VWAP) for every name rejected only by the 1.0× gate. Report its P&L weekly like the stack log. In W52 the gate rejected the rank-1 name three times and admitted the fallback. Options for the user: keep the gate as is, compare holiday sessions with holiday sessions, or drop the gate on scheduled early-close days.
3. **Exit #5: give it an owner (carried since W48).** Four names are inside the band past day 30. A simple definition the midday routine can apply: "±3% from entry at the close on calendar day ≥ 30 with no catalyst within 15 trading days → close at the next open." The counterfactual so far (+$88 to hold) argues for a longer window (e.g. 45 days) rather than none.
4. **Intermediate S3 (carried; 3 of 3 evidence).** 7% trail once the hwm is ≥ +9–10% over entry. W52 adds a related point: trail fills at the V low cost ≈ $284 on NOC and WMT this week alone.
5. **Stack gate:** keep the shadow log running. First read (3 names): net positive for the gate, thanks to MU. Revisit after 10 logged names.
6. **Carried:** close the 15 stale draft PRs (#12/#17/#21/#25/#28/#30/#37/#39/#42/#45/#47/#51/#53/#55/#63); DST-proof all crons with `CRON_TZ=America/New_York` before Sun 2027-03-14; regime-scaled deployment (W48); sector cap of 3 (W50).

### Lessons added to learnings.md
- [entry] On thin sessions the 6-minute relative-volume gate selects by noise: GE (rank 1) failed it three times and RTX (fallback) got in on the half day. Shadow-log volume-only rejections so the gate's cost can be measured the same way the stack gate's now is.
- [exit] 57% of the book (71% with CL at −3.01%) is in names flat for 30+ days, and the exit #5 counterfactual has swung +58 / −80 / +10 / +88. P&L can't decide the rule. The cost to judge it by is capital tied up, so the definition should be about time and catalyst, not price.

### Notes for next week (2026-W53, New Year)
- **Calendar (Alpaca `/calendar`):** Mon 12/28–Thu 12/31 full sessions; **Fri 1/1 closed**. **No D3 day.** FOMC minutes Wed 12/30 14:00 ET (not D3). Next D3: **Fri 1/8 December NFP** (confirm at the 1/4 premarket). C1 resets 0/3 Mon 12/28; C2 7/8 (one slot).
- **Year-end:** the W53 weekly routine fires Fri 1/1 with the market closed, so the week will close at the Thu 12/31 close. Q4 earnings start mid-January; check each holding's pre-earnings blackout from the 1/4 premarket (RTX, DHR, CL likely late Jan).
- **Holdings catalysts:** none scheduled. CTAS's FTC/UniFirst binary still undated.
- **Risks to watch:** KO 3.8% above its trail (90.50). CL 4.1% above S2 (92.35).
- **Watchlist priorities:** SPGI rank 1 (half size; every leg-3 check passes, rejected only on volume). JBL fallback (AI theme overlaps AVGO). GE parked while RTX is held. MU watch only (under its 50d). The watchlist is 4 names plus AVGO held, below the 8–15 target. Premarket should scan for adds once normal volume returns.
- **Regime:** SPY 740.08, back just above its 50d (≈ 738.6) for the first time since mid-November. QQQ +1.2% over its 50d.
