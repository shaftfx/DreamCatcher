# Weekly Review

Overwritten by the Friday weekly routine each week. Prior reviews live in git history.

## Week of 2026-12-28 → 2026-12-31 (2026-W53, New Year: 4 full sessions, Fri 1/1 closed; no D3 day)

_Written 2027-01-01 ~22:10 UTC by the weekly routine (market closed, New Year's Day). Recap issue #79. Checked against Alpaca this run: account, positions, open orders (7 GTC 10% trails `new`, qty = position), orders since 12/25 (none), 1W 15-min and 1M daily portfolio history, SIP daily bars 12/22–12/31 for SPY/QQQ, the 7 holdings, the 3 W51 exits and the watchlist. GitHub: no user comment on any issue since 12/24 (W52 review #72 included). New draft PR #75 found (see What didn't)._

### Performance
- Starting equity: **$99,518.39** (Thu 12/24 close, Alpaca official; EOD logged $99,509.18 before the re-mark)
- Ending equity: **$99,232.97** (Thu 12/31 close, Alpaca official; EOD logged $99,235.17)
- Week return: **−0.29%** (−$285.42)
- SPY week return: **−2.27%** (740.23 → 723.41, SIP). QQQ −2.69% (680.84 → 662.52)
- **Excess vs SPY: +1.98%**
- Drawdown low (15-min): **$99,184.38** at 17:45 UTC Thu 12/31 = **−0.34%** vs the week start, **−1.28%** from the $100,475.28 peak. Week high $99,593.43 (Mon 12/28 18:45 UTC). D5 kill line $90,427.75; D1/D4 never close.
- Daily (account vs SPY): Mon +0.05% vs −0.22%, Tue −0.02% vs −0.31%, Wed −0.16% vs −0.90%, Thu −0.16% vs −0.85%. Beat SPY all four sessions, because SPY fell all four.
- Since inception (10/30 base $100,000): account **−0.77%** vs SPY **−4.79%** (759.83 → 723.41) → **+4.03% excess**, up from +2.12% a week ago.

**Attribution.** Nothing was bought or sold. Deployment stayed at ≈ 16.5%.
- **Cash:** ≈ 83.4% × SPY −2.27% ≈ **+1.9 pts**. Almost all of the excess.
- **The book (7 names):** $16,508.45 → $16,223.03 = **−1.73%** vs SPY −2.27% → 0.76× downside capture, ≈ +0.09 pts at the account level. **7 of 7 red**: DHR −1.32%, KO −0.88%, CTAS −1.17%, LIN −1.80%, CL −2.34%, AVGO −2.89%, RTX −1.76%.
- **W51 exits, marked again (12/31 close vs exit):** NOC 586.22 (+9.6% over the 535.04 exit, ≈ +$205 on 4 sh), WMT 123.21 (+3.0%, ≈ +$68), TGT 156.95 (−3.4%, the exit saved ≈ $72). Net ≈ **$201** above the exit prices.

### Trades
- Entries: **0** (C1 0/3). SPGI (rank 1) and JBL (fallback) queued all four sessions and were rejected on the volume gate every time: 12/28 0.72× / 0.28×, **12/30 0.99×** / 0.00×, 12/29 0.28× / 0.09×, 12/31 0.13× / 0.13×.
- Exits: **0**
- Wins / Losses: **0 / 0** this week
- Avg R per closed: **n/a**
- Best: none closed. Best open: KO −$21.58 on the week (the smallest loser; −$39.59 / −0.28R overall)
- Worst: none closed. Worst open: AVGO −$69.18 on the week (−2.89%); CL −$56.25 on the week and now −$131.00 overall (−0.59R on its $221 trail risk), the book's biggest loser
- **Inception tally unchanged: 6 closed, 0 W / 6 L, realized −$496.45, avg −0.36R.** No position has reached +20% or the +15% S3 tightening.

**Volume-gate shadow (W52 proposal, first read).** The 12/31 open logged would-be fills: SPGI 5 sh @ 467.52 → 466.76 close = **−$3.80**; JBL 8 sh @ 292.00 → 286.92 = **−$40.64**. Measured from the 12/24 close (the first rejection this week), SPGI −0.72% (≈ −$17 on 5 sh) and JBL −4.66% (≈ −$112 on 8 sh). In a −2.3% SPY week the gate saved money. Four sessions aren't evidence either way.

**Stack-gate shadow (W51 log, re-marked).** SPGI 453.98 → 466.76 (+2.8%), JBL 298.54 → 286.92 (−3.9%), MU 859.81 → 680.03 (**−20.9%**). Net still strongly in the gate's favour, almost all through MU. No new stack-only names were logged this week.

### Open positions (12/31 close, Alpaca official marks)
| Ticker | Qty | Cost | Current | Unrl % | Days (cal) | Trail stop (hwm) | Trail vs entry | Cushion to trail |
|---|---|---|---|---|---|---|---|---|
| DHR | 10 | 236.01 | 236.33 | +0.14% | 63 | 216.64 (240.71) | −8.2% | 8.3% |
| KO | 26 | 94.76 | 93.24 | −1.61% | 60 | 90.50 (100.56) | −4.5% | 2.9% |
| CTAS | 11 | 222.48 | 225.65 | +1.43% | 53 | 208.79 (231.99) | −6.2% | 7.5% |
| LIN | 4 | 514.29 | 499.12 | −2.95% | 53 | 480.55 (533.94) | −6.6% | 3.7% |
| CL | 25 | 99.30 | 94.06 | −5.28% | 37 | 90.45 (100.50) | −8.9% | 3.8% (**S2 92.35 is 1.8% away**) |
| AVGO | 6 | 396.16 | 386.85 | −2.35% | 11 | 365.09 (405.65) | −7.8% | 5.6% |
| RTX | 11 | 209.58 | 207.66 | −0.92% | 8 | 191.97 (213.30) | −8.4% | 7.6% |

- **7/8, one C2 slot open.** Market value $16,223.03 (16.3%), cash $83,009.94 (83.7%) = buying power, multiplier 1. Unrealized −$270.20. Risk from close to trail ≈ $922 (0.9% of equity).
- All 7 GTC 10% trailing stops re-verified live on Alpaca this run (status `new`, qty = position, stops/hwm as tabled). S1/S4 ✅.

### Step 4: closed trades and thesis check
- **No closed trades this week.**
- **CL (the risk):** −5.28%, under its 50d (96.81), RSI ≈ 40. S2 at 92.35 is 1.8% below. No thesis news; the fall is the staples tape. Midday owns S2 on Mon 1/4; a −1.8% open takes it out.
- **AVGO:** −2.89% on the week with SMH (now −8% under its 50d). The export-bill overhang resolved 12/28 (law). Still on thesis; the drawdown is sector beta.
- **RTX:** −1.76%, on thesis (routine Navy/Raytheon contract awards only). GE, the name it replaced, fell −5.3% over the week (360.12 → 340.96), so the volume-gate swap worked out in RTX's favour.
- **DHR / CTAS / KO / LIN:** all inside the ±3% band (DHR +0.14% day 63, KO −1.61% day 60, CTAS +1.43% day 53, LIN −2.95% day 53). On thesis by news; no progress. Q4 prints late January are the next catalysts (pre-earnings blackout begins mid-to-late Jan; premarket to confirm dates from 1/4).
- **Stops creeping toward entry without progress:** none. KO's trail (90.50) is the closest to price, 2.9% under the close, 4.5% under entry.

**Exit #5 counterfactual (running since W49):** closing KO at its 12/2 close (94.72) and DHR at its 11/30 close (228.98) vs holding to 12/31: KO −$38.5, DHR +$73.5 → holding is **+$35.0 better** (W49 +$58, W50 −$80, W51 +$10, W52 +$88, **W53 +$35**). Still noise around a small positive number. **Four names ($9,265, 57% of the book) sit inside the band past day 50; none has moved in 53–63 days.**

### What worked
- **Every rule held.** No D3 day. C1 0/3, C2 7/8. No orders placed, so P/A rules weren't tested. All 7 trails live all week; S4 never triggered. D1, D4, D5 never close.
- **Cash did its job on a down week**: +1.9 pts of protection as SPY fell four sessions straight. Inception excess back to +4.03%.
- **The volume gate kept the book out of a falling tape.** SPGI/JBL would have been ≈ −$44 at the 12/31 fills and ≈ −$129 from the 12/24 close. The W52 would-be-fill log was implemented by the open routine on 12/31, so the gate now has a measurement.
- **The book fell less than SPY** (−1.73% vs −2.27%), the first down week it has clearly done so since W47.

### What didn't
- **The volume gate's readings look like data problems, not signals.** JBL read **0.00×** on 12/30, and SPGI/JBL both read exactly **0.13×** on 12/31 with the 09:35 bar "still forming" at the 09:36 read. A partial bar in the numerator against a median of complete windows biases the ratio low. SPGI missed by 0.01× on 12/30. The gate isn't being loosened, but a reading it can't trust shouldn't count as a rejection.
- **Ops regression: the 12/30 open routine pushed to a branch again** (draft PR #75, `claude/brave-shannon-4cb0kf`, "0 entries placed (SPGI 0.99x, JBL 0.00x)"). `main`'s research log has no 12/30 open entry, and every later routine wrote "12/30" with no number. Same failure as the W47 lesson. Open draft PRs are now 16.
- **All 7 names red.** 0.76× capture isn't "defensive"; the book still gives SPY-like downside with less upside (W48/W51).
- **Capital is still stuck**: 57% of the book flat for 53–63 days, no owner for exit #5.
- **Still no user response** on any proposal (W45–W52) or any issue.

### Self-grade: **B**
By the rubric's letter this is an A: +1.98% excess, every rule respected, learnings logged. I'm grading B, consistent with W45 (+2.76%) and W50 (+2.62%), which had the same shape. About +1.9 of the +1.98 pts came from 83% cash on a −2.27% SPY week. Selection added ≈ +0.1 pt: the book fell 1.73% with 7 of 7 red. No decision this week produced the score. The one real choice, holding to the volume gate, saved ≈ $44–129, but it rests on readings (0.00×, twin 0.13×) that look like measurement artifacts. The 12/30 open log also landed on a branch, not `main`. No rule was broken, so nothing worse than B applies. Running grades: W44 C, W45 B, W46 D, W47 B, W48 D, W49 C, W50 B, W51 D, W52 D, **W53 B**. The grade still tracks the inverse of SPY's week.

### Strategy adjustments proposed (PROPOSALS, not applied)
1. **Volume-gate measurement hygiene (new).** In `routines/open.md`: compare only completed 1-min bars (09:30–09:34 inclusive, read after 09:35:05), with the same bar count in today's window and in each of the 20 baseline windows. Treat 0.00× or missing bars as a **data failure**: re-read once at 09:40 over 09:30–09:39 before deciding. This doesn't loosen the 1.0× threshold; it fixes what the threshold is compared against.
2. **Decide what idle cash is for (W51, top priority, carried).** W53 is the mirror of W51/W52: the same 83% cash gave +1.9 pts this week and cost −1.5 to −2.6 pts in the two before. Options: (a) judge on downside protection, (b) a SPY benchmark sleeve for part of the idle cash, (c) allow full-size (5%) entries when all three legs align. This is a mandate call.
3. **Exit #5: give it an owner (carried since W48).** The W52 proposal stands, with the window at 45 days given the +$35 counterfactual: "±3% from entry at the close on calendar day ≥ 45 with no catalyst within 15 trading days → close at the next open." DHR/KO/CTAS/LIN would all qualify, but each has a Q4 print inside ~15–20 trading days, so under this rule they'd be held until their prints. That's the intended outcome.
4. **Intermediate S3 (carried; 3 of 3 evidence).** 7% trail once the hwm is ≥ +9–10% over entry. NOC is now +9.6% above its 12/16 trail exit.
5. **Carried:** close the 16 stale draft PRs (#12 … #63, **#75**; merge #75's research-log entry into `main` first or accept it as lost); DST-proof all crons with `CRON_TZ=America/New_York` before **Sun 2027-03-14** (10 weeks out); regime-scaled deployment (W48); sector cap of 3 (W50); keep both shadow logs running.

### Lessons added to learnings.md
- [ops] A gate reading of 0.00× or two names reading an identical 0.13× is a data artifact, not a rejection. Measure the volume gate on completed bars only, with equal bar counts on both sides, and re-read once before rejecting on a reading that implies no trades.
- [ops] The open routine's branch-only push came back (12/30, PR #75), six weeks after the W47 lesson. When a downstream routine finds a missing upstream log entry, it should check `origin/claude/*` branches and record the number, not write the date with a blank.

### Notes for next week (2027-W01)
- **Calendar (Alpaca `/calendar`):** Mon 1/4–Fri 1/8 full sessions. **Fri 1/8 December NFP 08:30 ET → D3** (BLS schedule). December CPI date unconfirmed (likely mid-Jan); confirm at the 1/4 premarket. Next FOMC decision Wed 1/27. C1 resets 0/3 Mon 1/4; C2 7/8 (one slot). D4 baseline $99,232.97 (Alpaca official 12/31 close; EOD logged $99,235.17).
- **First full post-holiday session Mon 1/4.** The 20-session volume median is still full of holiday sessions, so the gate should be easier to clear. If SPGI or JBL still reads < 0.3× on a normal Monday, suspect the measurement (proposal 1).
- **Q4 earnings start mid-January.** Check each holding's 5-trading-day blackout from the 1/4 premarket (DHR, RTX, CL, KO, LIN likely late Jan/early Feb; CTAS reports late March, FY Q3).
- **Risks to watch:** **CL 1.8% above S2 (92.35)**; midday cuts it at ≤ 92.35. KO 2.9% above its trail (90.50). LIN 3.7% above its trail.
- **Watchlist priorities:** SPGI rank 1 (half size 5 sh; Q4 print early Feb). JBL fallback, but it's now under its 8 EMA and SMH is −8% under its 50d; the AI overlap with AVGO argues against adding it while semis slide. GE parked (RTX held). MU off (−10.6% under its 50d). The watchlist is 3 names plus AVGO held, well below the 8–15 target. Premarket should scan for adds now that normal volume is back.
- **Regime:** SPY 723.41, −1.7% under its 50d (735.76), RSI 47.5; QQQ −1.0% under its 50d; SMH −8.0% under. The W52 reclaim of the 50d failed within a week.
