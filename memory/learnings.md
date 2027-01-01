# Learnings

Lessons accrued by Bull over time. Each entry is a generalizable pattern — not a single trade. Future routines read this and adjust behavior.

Format:
- Newest at top
- Date stamp + lesson + the trade(s) that taught it
- Tag with category: `[entry]` `[exit]` `[research]` `[risk]` `[ops]`

---

<!-- Example entries (replace with real ones over time):

## 2026-05-15 [entry]
Catalyst-only entries (no fundamental confirmation) underperformed +0.4% vs SPY's +1.2% over last 3 attempts. Going forward: require fundamental + (catalyst OR technical), not catalyst alone.

## 2026-05-08 [exit]
The −7% hard cut saved 2 of 3 losing positions from becoming larger drawdowns. The third (which I held past −7% by mistake) eventually went to −18%. Discipline matters; the rule works.

## 2026-04-28 [ops]
Perplexity returned a stale guidance number for $TSLA — used the actual SEC filing date as the floor for any data citation. Always cross-check against filings if guidance is in the thesis.

-->

## 2027-01-01 [ops] — weekly W53
A gate reading you can't trust shouldn't count as a rejection. In W53 the open routine's 1.0× volume gate read JBL at **0.00×** (12/30) and SPGI and JBL at an identical **0.13×** (12/31, read at 09:36 with the 09:35 bar "still forming"), and SPGI missed by 0.01× (0.99×) on 12/30. A partial bar in today's window against a median of complete baseline windows biases the ratio low, and 0.00× on a liquid name means missing data, not zero interest. Going forward: compare completed 1-min bars only, with equal bar counts on both sides, and on a 0.00× or missing-bar reading re-read once (e.g. 09:40 over 09:30–09:39) before deciding. This isn't loosening the threshold; it's making the input honest. (The gate happened to save ≈ $44 at the 12/31 would-be fills in a −2.3% SPY week, which is why this is easy to miss.)

## 2027-01-01 [ops] — weekly W53
The branch-only push came back. The 12/30 open routine committed to `claude/brave-shannon-4cb0kf` (draft PR #75: "SPGI 0.99x, JBL 0.00x"), not `main`, six weeks after the W47 lesson. Premarket, midday and EOD then each carried "12/30" with a blank where the number should be. When a routine finds an upstream routine's log entry missing from `main`, it should check `origin/claude/*` (or open PRs) for it and copy the number in, not write the date with a blank. Then say in the recap that a push missed `main`.

## 2026-12-25 [entry] — weekly W52
On thin sessions the 6-minute relative-volume gate selects by noise, not by rank. In the Christmas week it rejected 8 queued names across 3 sessions (GE 0.65/0.81/0.80×, SPGI 0.70/0.30×, RTX 0.26/0.69×, JBL 0.22×) and then admitted the fallback, RTX, at 1.37× on the 13:00 half day, while the rank-1 name (GE) never got in. The cost was near zero this time (GE +3.1% vs RTX +2.9% from the 12/21 close), but that was luck, not design. Treat volume-only rejections like stack-only ones: log a would-be fill (first 5-min VWAP) and report the P&L weekly, so the gate's cost is measured rather than assumed. The holiday baseline is still the user's call.

## 2026-12-25 [exit] — weekly W52
P&L can't settle exit #5; capital use has to. The running counterfactual (close KO/DHR at their day-30 marks vs hold) has gone +$58 / −$80 / +$10 / +$88 over W49–W52, which is noise around a small positive number. Meanwhile 57% of the book (DHR, KO, CTAS, LIN; 71% counting CL at −3.01%, day 30) sits in names flat for 30–56 days while the account is 83% cash and lagging SPY by −0.85× its weekly move. Define the rule by time and catalyst (e.g. inside ±3% at a close on calendar day ≥ 45 with no catalyst within 15 trading days → close at the next open), not by whether last week's counterfactual happened to favour holding.

## 2026-12-23 [entry]
In holiday weeks the 1.0× time-of-day volume gate is structurally harder to clear. The 20-session median it compares against is made of normal sessions. Five liquid, otherwise-qualified names (GE ×2, RTX ×2, SPGI) failed it on 12/22–12/23 at 0.26–0.81×. That's the gate working, not a reason to loosen it mid-session. But premarket should expect near-zero entries from Christmas Eve through New Year, and say so in the queue rather than re-queue the same names every day. Any holiday-adjusted baseline is the user's call to make between sessions.

## 2026-12-22 [research]
For overnight gap risk, Alpaca's `feed=overnight` latest-trades endpoint works on this subscription (`sip` and `boats` return 403 for recent data). On 12/22 it showed AVGO/MU −3.3% at 08:59 UTC, hours before any date-specific WebSearch result (those returned nothing dated today). The Alpaca news feed then pointed to the cause (an ASML headline mentioning the MATCH Act vote), and one targeted search confirmed it. Premarket order: (1) overnight prints for holdings + SPY/QQQ/SMH, (2) Alpaca news for the cause, (3) targeted WebSearch. Generic "premarket news [DATE]" queries are a waste of a call. Also: SIP daily bars 403 if `end=` is today; omit `end`.

## 2026-12-18 [risk] — weekly W51
Cash is symmetric. At 81–88% cash, W50 (SPY −3.13%) produced +2.62% excess, almost all from cash. W51 (SPY +3.11%) produced −3.38%, about −2.6 pts of it from cash. Over 8 weeks the weekly excess has tracked roughly −0.8 × SPY's weekly return. Meanwhile the book has lagged on up weeks (W48 ≈ +3.8% vs +5.53%; W51 −1.45% vs +3.11%) and matched on down weeks (≈ 1.0× W49–W50). So selection has been negative both ways, and the since-inception excess (+3.57%, down from +6.72% in one week) is an underinvestment effect, not skill. Grade weeks in pairs when cash dominates, and don't call cash-driven excess an edge. Whether idle cash should stay a short-SPY bet is a mandate question for the user (W51 proposal 1).

## 2026-12-18 [entry] — weekly W51
An unwritten gate became the binding constraint. The 4EMA-stack check (in `routines/open.md` and the premarket checklist, not STRATEGY.md leg 3) blocked every F-qualified candidate for three straight weeks with up to three C2 slots open. On 12/17–12/18, SPGI (back above its 50d, RSI 48) and MU (+8% over its 50d, RSI 60) passed the written leg 3 and failed only the stack. In a V-shaped rebound the 8/12/21 EMAs cross late, so the gate admits names only after much of the move. Its cost isn't proven (SPGI +1.6% since the reclaim; MU −6.4% the next day), and that's the point: measure it. Until the user codifies or drops it, premarket should log a would-be entry price for any name blocked *only* by the stack, and the weekly should report that shadow P&L.

## 2026-12-16 [exit]
The +10–15% dead zone has now finished its job on all three names it caught: MMM (hwm +10.6%) exited −$12, TGT (hwm +9.7%) −$31, NOC (hwm +10.4%) −$20 today. Together they reached ≈ $700 of open gain at their highs (MMM ≈ $265, TGT ≈ $208, NOC ≈ $224) and realized −$63. That's 3 of 3, not a one-off. A 7% trail from a ≥ +9% hwm would have exited each at roughly +2% to +3% (TGT 168.20, NOC 554.30, MMM 183.12) instead of a small loss. This is the clearest evidence so far for the intermediate-S3 proposal; still the user's call, but the weekly should put the $ figure in front of them.

## 2026-12-11 [risk] — weekly W50
The "defensive" book isn't defensive; the cash is. On a −3.13% SPY week (FOMC + CPI) the 8-name book fell 2.72%, a 0.87× downside capture, with 7 of 8 names red. Over W49+W50 the book is −3.17% vs SPY −3.23% (≈ 1.0×), after lagging SPY on the way up in W48 (book ≈ +3.8% vs +5.53%). So the names have given less upside than SPY and about the same downside. Half of the book is one theme (KO, CL, WMT, TGT: staples and staples retail), which moves as a block. Before calling any position or the book "defensive", report its up/down capture vs SPY over the last 3 weeks in the weekly. If down capture stays near 1.0, selection isn't adding protection, and the account's excess is all exposure level. Sector concentration is a separate lever (W50 proposal 5, user's call).

## 2026-12-11 [exit] — weekly W50
The cost of leaving exit #5 unowned flipped sign in one week. In W49, holding KO and DHR instead of closing them at their day-30 marks was +$58. By 12/11 it was −$80 (KO −$13.5 from 94.72 → 94.20; DHR −$66.1 from 228.98 → 222.37). DHR now sits 1.3% above S2. The asymmetry is the lesson: a name that has gone 30 days without progress and has no forward catalyst rarely gets rescued by an upside move. Its likely exits are S2 (−7%) or the trail, so "hold by default" mostly buys more downside. Keep applying one reading consistently until the user rules, and keep the running counterfactual in every weekly (now cumulative ≈ −$22 vs closing).

## 2026-12-11 [exit] — weekly W50
The +10–15% dead zone cost money this time. TGT made a +9.7% hwm (180.86) on 12/4 and was at −0.4% (164.30) five sessions later after two Sell downgrades, giving back ≈ $215 of open gain. Its trail sits 0.9% above the close and 1.3% under entry. An intermediate S3 at "+10% unrealized" would have missed it by 0.3 pts. When proposing a threshold, list the near-misses with it (TGT at +9.7%) so the user can see the trade-off. Define the trigger on the hwm, not the current mark, since by the time a routine checks, the mark may already have fallen back.

## 2026-12-04 [exit] — weekly W49
A rule with no owner defaults to "do nothing", so price that default every week instead of just re-flagging it. Exit #5 (flat ±3% for 30+ days) went unowned for a second week: KO sat inside the band on calendar days 30–32 and DHR re-entered it on day 35. Every midday applied the strict "continuously flat" reading and held, consistently. Counterfactual: closing KO at its 12/2 close (94.72) and DHR at its 11/30 close (228.98) would have been ≈ $58 worse than holding to 12/4 (KO 95.64, DHR 232.38), with nothing ready to buy in the freed slots. Don't read that as evidence for or against the rule (n = 2, one week). Keep applying one reading consistently until the user defines it, and log the running counterfactual in each weekly so the user can see what the ambiguity costs or saves.

## 2026-12-04 [exit] — weekly W49
The +10–15% dead zone has now caught three names. MMM (hwm +10.6%) round-tripped to −0.5%. This week NOC (hwm 596.02 = +10.4%) has its 10% trail at 536.42, 0.7% under entry, and TGT (hwm 180.86 = +9.7%) has its trail at 162.77, 1.3% under entry. A normal 10% pullback would exit both at about breakeven. A 7% trail at ≥ +10% would put NOC's stop at 554.30 (≈ +$57 locked vs ≈ −$15 now). Every weekly should list any position whose trail is within 2% of entry after a ≥ +9% run, with the locked-gain difference in dollars. Don't tighten outside RULES; the lever (intermediate S3) is the user's.

## 2026-12-04 [research] — weekly W49
Sentiment hits aren't thesis breaks. In one week three holdings took headlines: CTAS (FTC + states sued 12/2 to block the UniFirst deal; Burry short), KO (Deutsche Bank cut to Hold; Burry short) and TGT (Roth cut to Sell). Each entry rested on a specific F-leg claim (beat + raised guide). None of the headlines touched that claim, and the routines held. CTAS went to −2.7% intraweek and closed the week flat. Before invoking STRATEGY exit #4, write down the original F-leg claim and say exactly which part the news contradicts. If nothing does, it's a hold, and the 10% trail is the backstop for being wrong.

## 2026-11-27 [exit] — weekly W48
A rule in STRATEGY.md that no routine checks never fires. Exit #5 ("flat ±3% for 30+ days → close to recycle capital") is in the playbook, but none of the five trigger prompts checks it. DHR (entry 10/30, hwm only +1.0%, 19 trading days, closed 228.89 = −3.02%) hits 30 calendar days on Mon 11/30, sitting $0.04 outside the band. With C2 at 8/8, that slot is the only path to MCK/TJX. Same lesson as the 10/30 volume gate: every rule needs exactly one routine that measures it. When a weekly or EOD run finds a rule with no owner, name the owner it should have (here: midday, counting calendar days) and flag every position approaching it. Don't act on it outside the owning routine.

## 2026-11-27 [risk] — weekly W48
The weekly grade at this deployment level is a beta readout in both directions, now shown across four weeks. Up weeks: W46 (SPY +2.57%) and W48 (SPY +5.53%) both graded D, at excess ≈ −0.86 and −0.88 × SPY. Down weeks: W45 and W47 both graded B. The book was 8/8 green this week (≈ +3.8%) and still lagged SPY by ≈ 1.7 pts, because it's all low-beta defensives at ~17–19% deployment. Don't loosen per-name gates or rotate into beta mid-week to fix it. The structural lever is regime-scaled sizing (full size above SPY's 50d, half below), which is the user's call. Meanwhile, premarket ranking should at least note when a candidate would make the book even more defensive.

## 2026-11-27 [entry] — weekly W48
A chase-limit rejection isn't a lost trade; re-base the name and re-queue it. WMT was rejected at 129.27 on 11/20 (over the 1.5% chase), re-queued with a fresh ref, and filled at 127.46 on Mon 11/23. That was ≈ $34 better on 19 sh, and it's now the book's best name (+4.65%). Keep the chase limit hard, and carry rejected-for-price names forward with a re-based entry ref. Drop them only for a gate that reflects the thesis or trend (50d, F leg), not for price.

## 2026-11-23 [ops]
On paper, an OTO market buy can sit `partially_filled` for minutes, and its stop leg stays `held` until the parent fully fills. Filled shares have **no live stop** during that time. On 11/23, WMT (19 sh) and TGT (15 sh) were still partial at the 60s check (4/19 and 7/15). I cancelled both parents. WMT completed before the cancel landed; TGT stopped at 13/15. Cancelling the parent also cancels the static leg, so the 10% trail must go on right away for the actual filled qty (`GET /positions` qty), not the planned qty. The unprotected window was about 2 minutes. Next time, poll at 5s intervals. If the parent isn't `filled` at 60s, cancel it, then read the position qty and attach the trail at once. The static leg doesn't protect partial fills, so it isn't worth waiting on. A trailing stop can't be placed while the static leg is open, because the leg reserves the qty.

## 2026-11-20 [ops] — weekly W47
"Silent" doesn't mean the routine didn't commit. Check the remote branches before writing that down. Midday and EOD on 11/19–11/20 logged the open routine as having "placed nothing, pushed no commit, no record of why". It had committed full rejection tables, but to its session branch (`claude/brave-shannon-*`), not `main`. **6 of 10 open-routine commits since 11/5 exist only on those branches**, in unmerged draft PRs #12/#17/#21/#25/#28/#30. Probable cause: the `bull-open` trigger has no Step 0 that clones `main` into `/tmp/dreamcatcher` (premarket, EOD and weekly do). It commits in the session checkout and runs `git push origin main`, which doesn't push the branch HEAD. Before calling any routine silent, run `git fetch && git branch -r | grep claude/` and look at open PRs. The fix (Step 0 or `push origin HEAD:main`) is a trigger edit, so it's the user's call (W47 proposal 1).

## 2026-11-20 [entry] — weekly W47
In a tape well under its 50d, the open routine's execution gates did the work a regime gate would have done. Premarket queued 6 names on 11/19–11/20 that passed every per-name F+T check. At 09:35 the open routine rejected all 6: volume 0.40×/0.53× (UNP, TXN), chase limit (TXN, TJX, WMT) and a broken 4EMA stack (TJX, UNP). By the 11/20 close that avoided ≈ $400; TXN alone fell 11.9% from its would-be fill. Keep the chase limit hard (don't re-base it intraday). Take one volume read at the scheduled time, not repeated reads until one passes. Note that the 4EMA check is in the open trigger prompt but not in STRATEGY.md leg 3; the user should codify it or drop it so the playbook and executor agree.

## 2026-11-20 [exit] — weekly W47
First closed trades: 0/3, avg −0.43R, realized −$296.56 (−0.30% of equity). All three (ELV, MRK, MMM) were post-earnings F+T half-size entries with no forward catalyst, held 12–20 days and exited by the 10% trail during a sector-led selloff. The losses stayed small, as sized. Two costs are now measurable. (1) MMM's +10.6% → −0.5% round trip: a 7% trail at ≥ +10% would have exited ≈ 183 for ≈ +$72, about $85 better. (2) ELV went into managed care while it was suing CMS over star ratings; that headwind was live at entry, and the universe filter's "active major regulatory headwind" should have caught it. Don't draw a setup verdict from n=3. Re-run hit rate and avg R once 10 trades have closed, before the user widens deployment.

## 2026-11-19 [risk]
A −5% index week was absorbed almost entirely by exposure level, again. Mon–Thu 11/16–11/19 SPY fell 5.10% (754.27 → 715.84) and the account fell 0.69%, because 81–89% sat in cash. The 10% trails clipped three half-size names (ELV, MRK, MMM) for −$296.56 total (−0.30% of equity); that's the trail working as sized, each loss ≤ 0.17% of equity. But the per-name F+T gates kept queueing new longs (UNP, TXN) into a tape where SPY was −4% under its 50d, and on the day they would have opened, they fell 3.4% and 2.3%. Per-name gates don't see the regime. Don't invent a gate mid-session, but every queue in a sub-50d tape should state the regime risk, and the user should decide on issue #13 before the account redeploys 3 open slots.

## 2026-11-19 [research]
For guidance claims on a same-day earnings print, go to the SEC filing, not search. WebSearch returned only 2025 articles for 11/18, aggregators mislabeled Lowe's 2025 numbers as 2026, and TJX's IR site returned 403. EDGAR full-text search (`efts.sec.gov/LATEST/search-index?q=...&forms=8-K&ciks=<CIK>&startdt=<date>`, with a descriptive User-Agent) found the TJX 8-K exhibit within hours of filing. Check one-offs before calling it a beat: LOW's and TJX's Q3 EPS both included IEEPA tariff refunds, which turned LOW's "beat" into a y/y decline (≈ $2.76 vs $3.06).

## 2026-11-18 [exit]
The 10% trail, not S2, is the real loss cut once a name has run a few percent above entry. MRK's trail (138.03, from a 153.37 hwm) sat just under its S2 line (138.40), and ELV's trail (403.69, from 448.54) fired at only −5.2% from entry, well before S2. Both filled 3–9 cents under the stop, within a minute of each other at the 14:00 ET FOMC-minutes release. Both had been flagged in premarket as weakening (MRK under its 50d plus a pipeline cut; ELV hit by the CMS CRUSH sector proposal). The rules exited them without discretion, for −$284 total (−0.28% of equity, inside planned risk). Don't add a discretionary "sell on headwind" step. When premarket flags a holding's thesis as weakening, record the trail distance so EOD can tell whether the exit came from the rule or from a missed decision. A sector regulatory shock took ELV from +1.9% to stopped out in one session, which is the gap risk the trail is for.

## 2026-11-18 [research]
WebSearch's index runs about a day behind, so premarket kept logging "cause unverified" for moves in holdings. Alpaca's news endpoint (`GET data.alpaca.markets/v1beta1/news?symbols=<list>&start=<prior day>&sort=desc`, same key headers, `include_content=true` for bodies) returned same-day headlines for every holding on 11/18. That's how this run caught the CMS CRUSH proposal behind ELV's −2.8% and UNH's −5.4%. Query it first for holdings and watchlist names, then use WebSearch to get detail on whatever it surfaces.

## 2026-11-16 [ops]
Peak equity has two Alpaca sources that disagree. The open routine's `/account` read showed $100,475.28 at 09:35 ET, but the 15-min `portfolio/history` for the day tops out at $100,430.58 (the bars smooth intrabar spikes). For D5, take the higher of the two, because a higher peak makes the kill switch trip earlier. Any routine that sees equity above the recorded peak should write the reading and timestamp into portfolio.md, so EOD doesn't have to reconstruct it.

## 2026-11-13 [risk] — weekly W46
Half-size entries × C2 (8 slots) cap deployment at about 20% of equity, and C2 filled on Mon 11/9. For the rest of the week the account was locked at 81% cash while SPY rose 2.57% and QQQ 3.61%. Result: account +0.35% vs SPY +2.57% (−2.22% excess) even though the book itself was +1.75% with 7 of 8 names green, and UNP passed every gate but couldn't be bought. Until sizing or C2 changes, the weekly excess is mostly a beta readout: roughly −0.8 × SPY's week return. Grade it honestly by the rubric, report book vs SPY next to it, and don't loosen gates mid-week to chase. The levers (full size by default, higher C2, or benchmarking against 0.2 × SPY) are the user's call — proposed in the W46 review.

## 2026-11-13 [ops] — weekly W46
Peak equity must come from Alpaca's 15-min portfolio history, not from routine snapshots. The account hit $100,448.15 at 12:30 ET Thu 11/12 between the midday and EOD reads; portfolio.md kept $100,428.38 until the weekly scan found it. D5 is measured from the peak, so an understated peak understates drawdown. EOD should take max(today's 15-min equity) into `peak_equity`.

## 2026-11-12 [risk]
"Defensive" names are not a hedge on mild down days. On Thu 11/12, SPY fell 0.35% and the 8-name book fell about 0.48% on its own value; only 2 of 8 closed green. The +0.26% excess came entirely from 81% cash. Low beta helped on the −4% day (11/5) but didn't help on a −0.35% drift. Attribute excess to cash vs selection every day before calling the book defensive. Separately, MMM went from a +10.6% open gain at its 196.90 hwm to +4.7% with no rule acting: the 10% trail only protects breakeven, and S3 doesn't start until +15%. Evidence for the intermediate-S3 proposal; still the user's call.

## 2026-11-09 [risk]
Single-day excess swings are an exposure readout. Thu 11/5 was +4.10% (SPY −4.34%) and Mon 11/9 was −2.18% (SPY +2.36%, QQQ +3.42%), with no change in thesis on any name. Measured across the whole drop and rebound (11/4 close → 11/9 close), the account is +1.74% ahead of SPY. With ~80% cash and an all-defensive book, a one-day excess is mostly β × SPY. Report the drop-to-rebound or rolling window next to the daily number, and don't treat a lagging rebound day as a signal to deploy faster or rotate into beta.

## 2026-11-06 [risk] — weekly W45
Split account excess into exposure and selection every week, and grade on selection. W45 excess was +2.76%, but ≈ +2.3 pts came from holding ~86% cash on a −2.69% SPY week. The positions themselves made ≈ +0.5% on deployed capital, which is ≈ +0.4 pts at the account level. W44 was the same shape (+0.42% excess, nearly all cash). Two "positive excess" weeks in a falling tape say little about the entry framework. In the weekly review, always report book return vs SPY next to account return vs SPY. Don't let the rubric's account-level number stand in for skill.

## 2026-11-06 [ops] — weekly W45
UTC crons don't follow DST. After DST ended on 11/1, `bull-open` (still at 13:35 UTC) fired at 08:35 ET on 11/2–11/4, before the open. The run had to wait in-session, and its stale prompt skipped the volume gate on MRK/KO. The user fixed it 11/5 (now 14:35 UTC). All five triggers are now plain UTC tuned for EST, so they will fire an hour late in ET from **Sun 2027-03-14**. Before then, every trigger should use `CRON_TZ=America/New_York`. Any routine that fires and finds the Alpaca clock disagreeing with its intended ET time should flag it in its first log line.

## 2026-11-06 [exit]
A 10% trail lets a +9% winner round-trip to breakeven before S3 (+15%) ever tightens it. MMM peaked at 196.90 (+10.6% from entry) on 11/4 and closed 11/6 at 183.67 (+3.2%); its trail is 177.21, $0.74 under entry. Between +10% and +15% there's no rule that protects open gains. Don't improvise a tighter stop mid-session. If the user wants gains protected earlier, the lever is an intermediate S3 step (e.g. 7% trail at +10%), which is a RULES decision.

## 2026-11-05 [risk]
A down tape confirmed the cash lesson from the other side. On Thu 11/5, SPY fell 4.34% and the account fell only 0.24% (+4.10% excess), because 86% was cash. The positions fell 1.68%, so the selection was defensive too, but the cash did most of the work. The week went from −1.10% excess on Wed to +3.07% on Thu without a single trade. Judge excess over rolling windows, not single days, and don't credit stock-picking for what is really exposure level. Also: no index-level regime gate exists, and per-name 50d checks can still pass right after a −4% index day. Surface that to the user before redeploying. Don't invent a gate mid-session.

## 2026-11-04 [risk]
Cash drag is the mirror image of the 10/30 lesson. On Wed 11/4 the five names held overnight rose +4.26% against SPY's +1.64%, yet the account only made +0.44% because 86% sat in cash. Week to date that's −1.10% vs SPY despite positive stock selection. Half-size entries plus C1's 3/week cap mean deployment ramps slowly (~2.5% per entry), so in up tapes the account will lag the index even when picks work. Don't read a lagging up-day as bad selection, and don't loosen gates to "catch up." If the user wants less lag, the lever is sizing (full vs half) or C1, which is a RULES/STRATEGY decision for the user, not the routine.

## 2026-11-04 [ops]
Editing a file under `routines/` doesn't change what a routine actually runs. Each trigger stores its own inline copy of the prompt, so the trigger has to be updated too. On 11/3 the volume-gate ownership change went into `routines/open.md`, but the `bull-open` trigger still runs the older text, which says "Do NOT check intraday volume". That explains why the open routine kept skipping the gate. When a routine file changes, check the trigger prompt with `list_triggers` and flag any drift for the user. Better still, make the triggers `cat routines/<name>.md` so the repo is the single source.

## 2026-11-03 [ops]
Volume gate ownership: premarket cannot measure entry-day volume (session hasn't opened at 06:00 ET). Gate transferred to open routine — always checked at 09:35 ET. Premarket must not write ad-hoc blocking conditions into queued entries; context notes are fine, but the only blocking gates are STRATEGY.md legs. Both changes locked into routines/open.md, routines/premarket.md, and STRATEGY.md leg 3.

## 2026-10-30 [risk] — resolved 2026-11-03
Compute R/R (RULES.md P4) against the stop that is **actually live on Alpaca**, not the planned one. On 10/30, DHR/ELV/MMM targets were set at 2R off the STRATEGY 8% initial stop (entry × 1.16). S1 swapped that stop for a 10% trailing stop, making real R/R 1.6:1, below the 2:1 minimum. **Fixed:** RULES.md P4 now states stop distance = 10% of entry (the trailing stop S1 requires); target ≥ entry × 1.20. STRATEGY.md updated to match. Initial 8% stop is used for sizing math only; the 10% trail governs P4.

## 2026-10-30 [entry]
A one-day sector rotation is not a defensive signal. On Thu 10/29, health care and industrials closed green while SPY fell, and the Fri premarket ranked DHR/ELV/MMM up for being on the "rotation side." On Friday, SPY fell 1.79% and all three fell 1.4–2.1% from their fills. Don't rank or size up on the prior day's rotation. This week's +0.42% excess came almost entirely from holding 93–100% cash on a down week, not from stock selection. Don't mistake that for edge.

## 2026-10-30 [ops]
Every gate needs exactly one routine that can measure it. STRATEGY's "volume on entry day ≥ 1.0×" can't be measured in premarket, because the day hasn't started. routines/open.md says premarket already validated it, so the 10/30 entries went in with that leg unmeasured. Premarket also wrote an ad-hoc "green on the day" condition that the open routine treated as out of scope. When a routine sees a gate that it can't measure and that no other routine owns, it should flag the gap in research_log for the user instead of assuming someone else checked it.

## 2026-10-29 [entry]
Volume gate threshold is **1.0× 20-day median (time-of-day relative volume)**, not 1.5×. STRATEGY.md always specified ≥ 20-day average. The bot self-elevated to 1.5× in early runs, causing 12/12 rejections on 10/26–10/27 in a pre-FOMC tape where even SPY was printing 0.59× median. 1.5× is for breakout/momentum entries; this strategy enters post-earnings swings where the catalyst already happened — institutional interest is confirmed by the earnings-day surge. At the open routine we need normal volume (1.0×), not elevated volume. Apply 1.0× going forward.

## 2026-10-27 [research]
The 10/26 premarket wrote down NOC as "RSI 26, −9% below the 50d." Alpaca bars showed it was *above* its 50d with RSI in the 60s–70s. It also called UNH's guidance "raised" when it was only maintained. Those numbers can't be trusted unless they are computed from Alpaca bars in the same run. Don't carry technical numbers forward from a prior log entry or a web summary. Recompute SMA50, RSI and swing low from `data.alpaca.markets` bars every premarket, and cite a source for every guidance claim ("raised" vs "maintained" changes the fundamental leg).

## 2026-10-26 [ops]
The premarket volume gate (≥ 1.5× 20d avg "on entry day") can't be measured at 09:35 ET against a full-day average — the full day doesn't exist yet. Correct approach: compare today's volume since 09:30 vs. the same window over the prior 20 sessions (time-of-day relative volume), using the median not mean (earnings-day spikes inflate the mean). This is what the open routine did. The IEX-only data feed is NOT a problem for this calculation — both sides of the ratio use IEX, so it is self-consistent. On 10/26 none of the 6 queued names cleared 1.5× (best was DHR at 1.12× median) — market was genuinely quiet ahead of FOMC week. Gate worked as designed.
