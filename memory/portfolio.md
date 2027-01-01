# Portfolio — current state

> Refreshed at the top of every routine. Source of truth is Alpaca; this file is a snapshot for context.

## Account

- **EOD (UTC):** 2027-01-01 21:16 (EOD routine, 16:16 ET **Fri, New Year's Day — market closed**; Alpaca clock `is_open: false`, next open Mon 1/4 09:30). No session today. Equity $99,232.97 (= last_equity; day $0.00 / 0.00%) vs SPY 0.00% (no session; last close 12/31 723.41 SIP) → 0.00% excess. Equity is −$2.20 vs the $99,235.17 logged at the 12/31 EOD because Alpaca re-marked to official 12/31 closes (CTAS 225.65, LIN 499.12, AVGO 386.85, RTX 207.66); no fills. Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,223.03 (16.3% deployed). Peak unchanged $100,475.28; drawdown −1.24% (D5 clear, kill line $90,427.75). D1 clear. No orders placed or filled since EOD 12/31. 7/7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized −$270.20. **CL 94.06 (−5.28%), 1.9% above S2 92.35.** Week of 12/28 closed −0.28% at the Thu 12/31 close (D4 clear); week of 1/4 measures vs $99,235.17 (Thu 12/31 EOD) — equivalently $99,232.97 re-marked. C1 resets 0/3 Mon 1/4; C2 7/8. Flags all NO. Recap issue #78.
- **Midday refresh (UTC):** 2027-01-01 17:32 (midday routine, 12:32 ET **Fri New Year's Day — market closed**; Alpaca clock `is_open: false`, next open Mon 1/4 09:30). Equity $99,232.97 = last_equity (day $0.00, D1 clear). Cash $83,009.94. Drawdown −1.24% from $100,475.28 peak (D5 clear, kill line $90,427.75). **No S2 cuts, no S3 tightens** (worst CL 94.06 −5.28%, 1.9% above S2 92.35; best CTAS +1.43%). All 7 GTC 10% trails live (status `new`, qty = position, stops unchanged) — S1/S4 ✅. Flags all NO. No orders placed.
- **Open refresh (UTC):** 2027-01-01 14:35 (open routine, 09:35 ET **Fri, New Year's Day — market closed**; Alpaca clock `is_open: false`, next open Mon 1/4 09:30). Equity $99,232.97, cash $83,009.94 = BP (unchanged vs premarket). 7/7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Flags all NO. Premarket queue carried to Mon 1/4 open — **0 entries placed** (no session).
- **Premarket refresh (UTC):** 2027-01-01 11:07 (premarket routine, 06:07 ET **Fri New Year's Day — market closed**; Alpaca clock `is_open: false`, next open **Mon 1/4 09:30**, closes 16:00). Equity $99,232.97 (= last_equity; Alpaca re-marked to official 12/31 closes, −$2.20 vs the EOD-logged $99,235.17). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,223.03 (16.3% deployed). Peak unchanged $100,475.28; drawdown −1.24% (D5 clear, kill line $90,427.75). No fills or order changes since EOD 12/31; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized −$270.20. C1 resets 0/3 Mon 1/4, C2 7/8 (one slot). **CL 94.06 (−5.28%), 1.9% above S2 92.35.** Queued for Mon: SPGI (rank 1, half size 5 sh), JBL fallback; GE parked (RTX held). Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-31 21:16 (EOD routine, 16:16 ET **Thu New Year's Eve, not D3; last session of 2026 and of the week**; Alpaca clock `is_open: false`, Fri 1/1 closed, next open Mon 1/4 09:30). Close equity $99,235.17 (day −$156.90 / −0.16% vs last_equity $99,392.07; D1 clear, cap −$1,987.84; 15-min range $99,184.38–$99,328.66) vs SPY −0.85% (SIP 729.61 → 723.41) / QQQ −1.06% (SIP 669.63 → 662.52) → **+0.69% excess** (all from cash again: invested book −0.94%, slightly worse than SPY; 6 of 7 red, CL the smallest loser −0.15%). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,225.23 (16.4% deployed). No new peak. Drawdown −1.23% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **Week of 12/28 closed −0.28%** vs the $99,509.18 Thu 12/24 close (D4 clear); week of 1/4 measures vs today's $99,235.17 close. 0 fills today (open rejected SPGI/JBL on the volume gate, both 0.13×). 7/7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). C1 0/3 (week closed 0/3), C2 7/8. Unrealized −$268.00. **CL 94.06 (−5.28%), 1.9% above S2 92.35.** Since inception (10/30) −0.76% vs SPY −4.79% (759.83 → 723.41) → +4.03% excess. Flags all NO. Recap issue #77.
- **Midday refresh (UTC):** 2026-12-31 17:32 (midday routine, 12:32 ET **Thu New Year's Eve, not D3**; Alpaca clock open, closes 16:00; next open Mon 1/4). Equity $99,205.04 (day −$187.03 / −0.19% vs last_equity $99,392.07; D1 clear, cap −$1,987.84). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,195.10 (16.3% deployed). Drawdown −1.26% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **No S2 cuts, no S3 tightens** (worst CL 93.845 −5.49%, 1.6% above S2 92.35; best CTAS 225.66 +1.43%). No fills today; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged) — S1/S4 ✅. Flags all NO. No orders placed.
- **Open refresh (UTC):** 2026-12-31 14:36 (open routine, 09:35 ET **Thu New Year's Eve, not D3**; Alpaca clock open, closes 16:00; next open Mon 1/4). **0 entries: SPGI (0.13×) and JBL fallback (0.13×) rejected on the 1.0× volume gate** (every other gate passed). halt_today/halt_until_human/weekly_defensive all NO. Equity $99,323.64 (day −$68.43 / −0.07% vs last_equity $99,392.07; D1 clear). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,313.70 (16.4% deployed). Drawdown −1.15% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). C1 0/3, C2 7/8. Marks 14:36 UTC: CTAS 228.14 (+2.54%), DHR 236.71 (+0.30%), RTX 208.16 (−0.68%), KO 93.95 (−0.86%), LIN 505.47 (−1.72%), AVGO 389.34 (−1.72%), CL 93.87 (−5.47%, 1.6% above S2 92.35). No orders placed.
- **Premarket refresh (UTC):** 2026-12-31 11:07 (premarket routine, 06:07 ET **Thu New Year's Eve, full session, not D3; jobless claims 08:30 ET**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00; Fri 1/1 closed). Pre-open equity $99,361.13 (last_equity $99,392.07; −$30.94 on overnight marks, mostly AVGO 389.80). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,351.19 (16.5% deployed). Peak unchanged $100,475.28; drawdown −1.11% (D5 clear, kill line $90,427.75). No fills or order changes since EOD 12/30; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized −$141.55. C1 0/3, C2 7/8 (one slot). **CL 94.20 (−5.14%), 2.0% above S2 92.35; now under its 50d (96.82), stack mixed.** Overnight soft (SPY 726.89 −0.37%, QQQ −0.40%, SMH −0.74%, AVGO 388.97 −1.20% vs 12/30 SIP close). Queue: SPGI rank 1 (half, 5 sh), JBL fallback. Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-30 21:16 (EOD routine, 16:16 ET **Wed, not D3; FOMC minutes 14:00 ET**; Alpaca clock `is_open: false`, next open Thu 12/31 09:30, closes 16:00; Fri 1/1 closed). Close equity $99,389.13 (day −$159.11 / −0.16% vs last_equity $99,548.24; D1 clear, cap −$1,990.96; 15-min range $99,364.04–$99,552.69) vs SPY −0.90% (SIP 736.27 → 729.61) / QQQ −0.75% (SIP 674.72 → 669.63) → **+0.74% excess** (all from cash: the invested book fell −0.96%, in line with SPY; 6 of 7 red, RTX the only green +0.16%). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,379.19 (16.5% deployed). No new peak. Drawdown −1.08% from the $100,475.28 peak (D5 clear, kill line $90,427.75). WTD −0.12% vs the $99,509.18 Thu 12/24 close (D4 clear). 0 fills today (open rejected SPGI/JBL on the volume gate). 7/7 GTC 10% trails live (status `new`, qty = position; DHR hwm 240.71 / stop 216.64 from midday, others unchanged). C1 0/3, C2 7/8. Unrealized −$114.04. **CL 94.20 (−5.14%), new position low, 2.0% above S2 92.35.** Since inception −0.61% vs SPY −3.98% (759.83 → 729.61) → +3.37% excess. Flags all NO. Recap issue #76.
- **Midday refresh (UTC):** 2026-12-30 17:32 (midday routine, 12:32 ET **Wed, not D3; FOMC minutes 14:00 ET**; Alpaca clock open, closes 16:00). Equity $99,437.03 (day −$111.21 / −0.11% vs last_equity $99,548.24; D1 clear, cap −$1,990.96). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,427.09 (16.5% deployed). Drawdown −1.03% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **No S2 cuts, no S3 tightens** (worst CL 94.61 −4.72%, 2.4% above S2 92.35 — new position low, watch; best CTAS 230.15 +3.45%). No fills today (0 entries at open); all 7 GTC 10% trails live (status `new`, qty = position; **DHR ratcheted to hwm 240.71 / stop 216.64**, others unchanged) — S1/S4 ✅. Flags all NO. No orders placed.
- **Premarket refresh (UTC):** 2026-12-30 11:07 (premarket routine, 06:07 ET **Wed, not D3; FOMC minutes 14:00 ET**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,557.10 (last_equity $99,548.24; +$8.86 on overnight marks). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,547.16 (16.6% deployed). Peak unchanged $100,475.28; drawdown −0.91% (D5 clear, kill line $90,427.75). No fills or order changes since EOD 12/29; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized +$53.93. C1 0/3, C2 7/8 (one slot). Overnight flat/green (SPY 736.45 +0.02%, QQQ +0.22%, SMH +0.92%). Queue: SPGI rank 1 (half, 5 sh), JBL fallback.
- **EOD (UTC):** 2026-12-29 21:16 (EOD routine, 16:16 ET **Tue, not D3**; Alpaca clock `is_open: false`, next open Wed 12/30 09:30, closes 16:00). Close equity $99,547.78 (day −$15.57 / −0.02% vs last_equity $99,563.35; D1 clear, cap −$1,991.27) vs SPY −0.31% (SIP 738.58 → 736.27; IEX 738.63 → 736.21) / QQQ −0.58% (SIP 678.67 → 674.72) → **+0.30% excess** (83% cash + CTAS/DHR/LIN green on a second soft down day). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,537.84 (16.6% deployed). No new peak. Drawdown −0.92% from the $100,475.28 peak (D5 clear, kill line $90,427.75). WTD +0.04% vs the $99,509.18 Thu 12/24 close (D4 clear). 0 fills today (open rejected SPGI 0.28× / JBL 0.09× on the volume gate). 7/7 GTC 10% trails live (**CTAS ratcheted to hwm 231.99 / stop 208.79**; AVGO hwm 405.65 / stop 365.09 from midday; others unchanged). C1 0/3, C2 7/8. Unrealized +$44.61. Flags all NO.
- **Midday refresh (UTC):** 2026-12-29 17:32 (midday routine, 12:32 ET **Tue, not D3**; Alpaca clock open, closes 16:00). Equity $99,526.88 (day −$36.47 / −0.04% vs last_equity $99,563.35; D1 clear, cap −$1,991.27). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,516.94 (16.6% deployed). Drawdown −0.94% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **No S2 cuts, no S3 tightens** (worst CL 95.255 −4.07%, 3.1% above S2 92.35; best CTAS 230.27 +3.50%). No fills today; all 7 GTC 10% trails live (status `new`, qty = position; **AVGO ratcheted to hwm 405.65 / stop 365.09**, others unchanged) — S1/S4 ✅. Flags all NO. No orders placed.
- **Open refresh (UTC):** 2026-12-29 14:36 (open routine, 09:35 ET **Tue, not D3**; Alpaca clock open, closes 16:00). **0 entries: SPGI (0.28×) and JBL fallback (0.09×) rejected on the 1.0× volume gate** (every other gate passed). halt_today/halt_until_human/weekly_defensive all NO. Equity $99,514.44 (day −$48.91 / −0.05% vs last_equity $99,563.35; D1 clear). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,504.50 (16.6% deployed). Drawdown −0.96% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). C1 0/3, C2 7/8. Marks 14:36 UTC: CTAS 229.05 (+2.95%), AVGO 403.01 (+1.73%), DHR 238.77 (+1.17%), RTX 209.13 (−0.22%), KO 94.38 (−0.40%), LIN 511.82 (−0.48%), CL 95.11 (−4.22%, 3.0% above S2 92.35). No orders placed.
- **Premarket refresh (UTC):** 2026-12-29 11:07 (premarket routine, 06:07 ET **Tue, not D3**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,541.87 (last_equity $99,563.35; −$21.48 on overnight marks). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,531.93 (16.6% deployed). Peak unchanged $100,475.28; drawdown −0.93% (D5 clear, kill line $90,427.75). No fills or order changes since EOD 12/28; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized +$38.70. C1 0/3, C2 7/8 (one slot). Overnight tape flat/green (SPY 738.81 +0.03%, QQQ 679.41 +0.11%, SMH 453.47 +0.35%, AVGO 405.78 +0.41% vs 12/28 SIP close). Chip-export bill became law without signature 12/28; AVGO rose +1.44% on the day anyway. Queued for the open: SPGI (rank 1, half size), JBL fallback. Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-28 21:16 (EOD routine, 16:16 ET **Mon, not D3**; Alpaca clock `is_open: false`, next open Tue 12/29 09:30, closes 16:00). Close equity $99,564.22 (day +$45.83 / +0.05% vs last_equity $99,518.39; D1 clear, cap −$1,990.37) vs SPY −0.20% (740.08 → 738.63 IEX; SIP 740.23 → 738.58) / QQQ −0.32% (SIP 680.84 → 678.67) → **+0.24% excess** (83% cash + staples/AVGO green on a soft down day). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,554.28 (16.6% deployed). No new peak. Drawdown −0.91% from the $100,475.28 peak (D5 clear, kill line $90,427.75). WTD +0.05% vs the $99,509.18 Thu 12/24 close (D4 clear). 0 fills today (open rejected SPGI 0.72× / JBL 0.28× on the volume gate). 7/7 GTC 10% trails live (**AVGO ratcheted to hwm 404.62 / stop 364.16; CTAS hwm 230.49 / stop 207.44**; others unchanged). C1 0/3, C2 7/8. Unrealized +$61.05. Flags all NO.
- **Midday refresh (UTC):** 2026-12-28 17:32 (midday routine, 12:32 ET **Mon, not D3**; Alpaca clock open, closes 16:00). Equity $99,574.97 (day +$56.58 / +0.06% vs last_equity $99,518.39; D1 clear, cap −$1,990.37). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,565.03 (16.6% deployed). Drawdown −0.90% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **No S2 cuts, no S3 tightens** (worst CL 96.585 −2.73%, 4.6% above S2 92.35; best CTAS 230.32 +3.52%). No fills today; all 7 GTC 10% trails live (status `new`, qty = position, hwm/stops unchanged vs open) — S1/S4 ✅. Flags all NO. No orders placed.
- **Open refresh (UTC):** 2026-12-28 14:36 (open routine, 09:35 ET **Mon, not D3**; Alpaca clock open, closes 16:00). **0 entries: SPGI (0.72×) and JBL fallback (0.28×) rejected on the 1.0× volume gate** (every other gate passed). halt_today/halt_until_human/weekly_defensive all NO. Equity $99,536.52 (day +$18.13 / +0.02% vs last_equity $99,518.39; D1 clear). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,526.58 (16.6% deployed). Drawdown −0.93% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills; all 7 GTC 10% trails live (status `new`, qty = position; **RTX hwm 213.30 / stop 191.97**, others unchanged). C1 0/3, C2 7/8. Marks 14:36 UTC: CTAS 229.10 (+2.98%), DHR 239.09 (+1.31%), RTX 212.28 (+1.29%), KO 94.58 (−0.20%), AVGO 394.76 (−0.35%), LIN 510.31 (−0.77%), CL 96.47 (−2.85%, 4.5% above S2 92.35). No orders placed.
- **Premarket refresh (UTC):** 2026-12-28 11:07 (premarket routine, 06:07 ET **Mon, not D3 — no FOMC decision/CPI/NFP this week**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00; Fri 1/1 closed). Pre-open equity $99,577.56 (last_equity $99,518.39; Alpaca marks now include overnight prints, so +$59.17 vs the 12/25 EOD). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,567.62 (16.6% deployed). Peak unchanged $100,475.28; drawdown −0.89% (D5 clear, kill line $90,427.75). No fills or order changes since EOD 12/24; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized +$74.39. C1 0/3 (reset today), C2 7/8 (one slot). Overnight tape risk-off in semis (SPY −0.51%, QQQ −1.01%, SMH −1.96% vs 12/24 close) on the pending chip-export bill. Queued for the open: SPGI (rank 1, half size), JBL fallback. Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-25 21:16 (EOD routine, 16:16 ET **Fri, Christmas — market closed**; Alpaca clock `is_open: false`, next open Mon 12/28 09:30, closes 16:00). No session today. Equity $99,518.39 (= last_equity; day $0.00 / 0.00%) vs SPY 0.00% (no session; last bar 12/24 close 740.08 IEX) → 0.00% excess. Equity is +$9.21 vs the $99,509.18 logged at the 12/24 EOD because Alpaca re-marked to official closes (CTAS 228.32, LIN 508.25, AVGO 398.38); no fills. Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,508.45 (16.6% deployed). Peak unchanged $100,475.28; drawdown −0.95% (D5 clear, kill line $90,427.75). D1 clear. No orders placed or filled since EOD 12/24. 7/7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized +$35.22. Week closed at the Thu 12/24 close: +0.22% vs Fri 12/18 close $99,286.45 (D4 clear); week of 12/28 measures vs $99,509.18 (Thu 12/24 close). C1 2/3 resets Mon 12/28; C2 7/8. Flags all NO.
- **Midday refresh (UTC):** 2026-12-25 17:32 (midday routine, 12:32 ET **Fri, Christmas — market closed**; Alpaca clock `is_open: false`, next open Mon 12/28 09:30). Equity $99,518.39 (= last_equity; day $0.00, D1 clear) — unchanged vs premarket/open. Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,508.45. Drawdown −0.95% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **No S2 cuts, no S3 tightens** (marks = 12/24 close: worst CL 96.31 −3.01%, 4.3% above S2 92.35; best CTAS 228.32 +2.62%). All 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged) — S1/S4 ✅. Flags all NO. No orders placed.
- **Open refresh (UTC):** 2026-12-25 14:35 (open routine, 09:35 ET **Fri, Christmas — market closed**; Alpaca clock `is_open: false`, next open Mon 12/28 09:30). Equity $99,518.39, cash $83,009.94 (unchanged vs premarket). 7/7 GTC 10% trails live. Flags all NO. SPGI/JBL queue carried to Mon 12/28 open — **0 entries placed** (no session).
- **Premarket refresh (UTC):** 2026-12-25 11:07 (premarket routine, 06:07 ET **Fri, Christmas — market closed**; Alpaca clock `is_open: false`, next open **Mon 12/28 09:30**, closes 16:00). Equity $99,518.39 (= last_equity; Alpaca re-marked AVGO to its 398.38 official close vs the 396.00 EOD mark, so +$9.21 vs the EOD-logged $99,509.18). Cash $83,009.94 = BP, multiplier 1 ✅; LMV $16,508.45 (16.6% deployed). Peak unchanged $100,475.28; drawdown −0.95% (D5 clear, kill line $90,427.75). No fills or order changes since EOD 12/24; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized +$35.22. C1 resets 0/3 Mon 12/28, C2 7/8 (one slot). Queued for Mon: SPGI (rank 1, half size), JBL fallback; GE parked (RTX held). Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-24 21:16 (EOD routine, 16:16 ET **Thu, Christmas Eve half day (closed 13:00), not D3**; Alpaca clock confirms closed; Fri 12/25 holiday, next open Mon 12/28 09:30). Close equity $99,509.18 (day +$105.84 / +0.11% vs last_equity $99,403.34; D1 clear, cap −$1,988.07) vs SPY +0.76% (734.48 → 740.08 IEX) / QQQ +0.53% (677.21 → 680.77) → **−0.66% excess** (83% cash on a quiet risk-on half day). Cash $83,009.95 = BP, multiplier 1 ✅; LMV $16,499.23 (16.6% deployed). No new peak. Drawdown −0.96% from the $100,475.28 peak (D5 clear, kill line $90,427.75). WTD +0.22% vs Fri 12/18 close $99,286.45 (D4 clear; week closes at the Thu 12/24 close since Fri is a holiday). 1 fill today: RTX 11 @ 209.58 (open). 7/7 GTC 10% trails live (**RTX ratcheted to hwm 211.54 / stop 190.39**). C1 2/3 (resets Mon 12/28), C2 7/8. Unrealized +$26.00. Flags all NO.
- **Midday refresh (UTC):** 2026-12-24 17:32 (midday routine, 12:32 ET **Thu, Christmas Eve half day, not D3**; Alpaca clock open, closes 13:00; next open Mon 12/28 09:30). Equity $99,518.46 (day +$115.12 / +0.12% vs last_equity $99,403.34; D1 clear, cap −$1,988.07) vs SPY +0.74% (734.48 → 739.92 IEX) / QQQ +0.62% (677.21 → 681.41) → ≈ −0.62% excess intraday. Cash $83,009.95 = BP, multiplier 1 ✅; LMV $16,508.51 (16.6% deployed). Drawdown −0.95% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **No S2 cuts, no S3 tightens** (worst CL −3.03%, 3.6% above S2 92.35; best CTAS +2.45%). All 7 GTC 10% trails live (status `new`, qty = position) — S1/S4 ✅. halt_today/halt_until_human/weekly_defensive all NO. C1 2/3, C2 7/8. No fills, no orders placed.
- **Open-routine refresh (UTC):** 2026-12-24 14:37 (open routine, 09:35 ET **Thu, Christmas Eve half day, not D3**; Alpaca clock confirms open, closes 13:00). **1 entry: RTX 11 @ 209.58** (OTO market buy `bull-20261224-RTX-open`, filled 14:36:32 UTC; static 8% stop 192.70 cancelled and replaced by GTC 10% trail `bull-20261224-RTX-trail`, status `new`, stop 188.55, hwm 209.50 — S1/S4 ✅). RTX was the GE-slot fallback: **GE 0.80×, SPGI 0.30×, JBL 0.22× rejected on the 1.0× volume gate; RTX 1.37×.** halt_today/halt_until_human/weekly_defensive all NO. Equity $99,416.09 (day +$12.75 / +0.01% vs last_equity $99,403.34; D1 clear). Cash $83,009.95 = BP, multiplier 1 ✅; LMV $16,406.14 (16.5% deployed). Drawdown −1.06% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **C1 2/3, C2 7/8.** All 7 GTC 10% trails live (status `new`, qty = position). Marks 14:36 UTC: AVGO 399.11 (+0.74%), CTAS 225.74 (+1.46%), DHR 237.00 (+0.42%), RTX 209.49 (−0.04%), KO 93.70 (−1.12%), LIN 505.46 (−1.72%), CL 95.85 (−3.47%, 3.8% above S2 92.35).
- **Mode:** paper
- **Premarket refresh (UTC):** 2026-12-24 11:07 (premarket routine, 06:07 ET **Thu, Christmas Eve, not D3**; Alpaca clock `is_open: false`, opens 09:30, **closes 13:00**; Fri 12/25 closed). Pre-open equity $99,387.56 (last_equity $99,403.34, Alpaca re-mark; EOD logged $99,407.42). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $14,072.23 (14.2% deployed). Peak unchanged $100,475.28; drawdown −1.08% (D5 clear, kill line $90,427.75). No fills or orders since EOD 12/23. All 6 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized −$115.62. C1 1/3, C2 6/8. Queued for the open: GE (rank 1), SPGI (rank 2), RTX/JBL fallbacks, all half size; expect zero entries on the half-day volume gate. Flags all NO.
- **EOD (UTC):** 2026-12-23 21:16 (EOD routine, 16:16 ET **Wed, not D3**; Alpaca clock confirms closed, next open Thu 12/24 09:30, early close 13:00). Close equity $99,407.42 (day +$103.58 / +0.10% vs last_equity $99,303.84; D1 clear, cap −$1,986.08) vs SPY +0.80% (728.62 → 734.48 IEX) / QQQ +1.20% (669.16 → 677.21) → **−0.70% excess** (86% cash on a risk-on PCE/GDP day). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $14,092.09 (14.2% deployed). No new peak. Drawdown −1.06% from the $100,475.28 peak (D5 clear, kill line $90,427.75). WTD +0.12% vs Fri 12/18 close $99,286.45 (D4 clear). No fills or orders today; 6/6 GTC 10% trails live (**AVGO ratcheted to hwm 400.68 / stop 360.61**). C1 1/3, C2 6/8. Unrealized −$95.76. Flags all NO.
- **Midday refresh (UTC):** 2026-12-23 17:32 (midday routine, 12:32 ET **Wed, not D3**; Alpaca clock open, closes 16:00). Equity $99,398.83 (day +$94.99 / +0.10% vs last_equity $99,303.84; D1 clear, cap −$1,986.08) vs SPY +0.27% (728.62 → 730.56 IEX) / QQQ +0.51% (669.16 → 672.60) → ≈ −0.17% excess intraday (86% cash). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $14,083.50 (14.2%). Drawdown −1.07% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills today. No S2 (worst CL −3.24%, 4.0% above S2 92.35), no S3 (best CTAS +1.47%). All 6 GTC 10% trails verified live (status `new`, qty = position, stops/hwm unchanged) (S1/S4 ✅). Flags all NO. No orders placed. Unrealized −$104.34.
- **Open-routine refresh (UTC):** 2026-12-23 14:36 (open routine, 09:36 ET **Wed, not D3**; Alpaca clock confirms open, closes 16:00). **0 entries: GE (0.81×), SPGI (0.70×) and RTX fallback (0.69×) all rejected on the 1.0× volume gate** (every other gate passed; GE downgrade headline judged sentiment, F leg intact). halt_today/halt_until_human/weekly_defensive all NO. Equity $99,369.10 (day +$65.26 / +0.07% vs last_equity $99,303.84; D1 clear). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $14,053.77 (14.1%). Drawdown −1.10% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills; all 6 GTC 10% trails live (status `new`, qty = position). C1 1/3, C2 6/8. Marks: AVGO 388.77 (−1.87%), CL 96.24 (−3.08%), LIN 504.81 (−1.84%), KO 93.72 (−1.10%), CTAS 224.62 (+0.96%), DHR 238.85 (+1.20%). No orders placed.
- **Premarket refresh (UTC):** 2026-12-23 11:07 (premarket routine, 06:07 ET **Wed, not D3 — Nov PCE, durable goods, Q3 GDP final, new home sales only**; Alpaca clock closed, opens 09:30, closes 16:00; Thu 12/24 closes 13:00, Fri 12/25 closed). Pre-open equity $99,317.88 (last_equity re-marked to $99,303.84 from the EOD's $99,299.22). Cash = BP $85,315.33, multiplier 1 ✅; LMV $14,002.55 (14.1%). Drawdown −1.15% from the $100,475.28 peak (D5 clear, kill line $90,427.75). Flags all NO. No fills since EOD 12/22; all 6 GTC 10% trails live (status `new`, qty = position). Queue for the open: **GE (rank 1) + SPGI (rank 2, stack now ✅), RTX fallback only if GE is rejected.**
- **EOD (UTC):** 2026-12-22 21:17 (EOD routine, 16:17 ET **Tue, not D3**; Alpaca clock confirms closed, next open Wed 12/23 09:30). Close equity $99,299.22 (day −$31.04 / −0.03% vs last_equity $99,330.26; D1 clear, cap −$1,986.61) vs SPY −0.40% (731.55 → 728.62 IEX) / QQQ −1.30% (677.97 → 669.16) → **+0.37% excess** (MATCH Act semis selloff; 86% cash cushioned it). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $13,983.89 (14.1% deployed). 15-min equity range $99,251.79–$99,365.13; no new peak. Drawdown −1.17% from the $100,475.28 peak (D5 clear, kill line $90,427.75). WTD +0.01% vs Fri 12/18 close $99,286.45 (D4 clear). No fills today; 6/6 GTC 10% trails live (DHR hwm 240.42 / stop 216.38). C1 1/3, C2 6/8. Unrealized −$203.96. Flags all NO.
- **Midday refresh (UTC):** 2026-12-22 17:32 (midday routine, 12:32 ET **Tue, not D3**; Alpaca clock open, closes 16:00). Equity $99,282.28 (day −$47.98 / −0.05% vs last_equity $99,330.26; D1 clear, cap −$1,986.61) vs SPY −0.90% (731.55 → 724.97 IEX) / QQQ −2.08% (677.97 → 663.90) → ≈ +0.85% excess intraday (MATCH Act semis selloff; 86% cash). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $13,966.95 (14.1%). Drawdown −1.19% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills today. No S2 (worst AVGO −3.16%, 4.1% above S2 368.43; CL −3.49%), no S3 (best CTAS +0.96%). All 6 GTC 10% trails verified live (status `new`, qty = position); **DHR trail ratcheted to hwm 240.42 / stop 216.38** (S1/S4 ✅). Flags all NO. No orders placed. Unrealized −$220.90.
- **Open-routine refresh (UTC):** 2026-12-22 14:36 (open routine, 09:35 ET **Tue, not D3**; Alpaca clock confirms open, closes 16:00). **0 entries: GE (0.65×) and RTX (0.26×) both rejected on the 1.0× volume gate** (every other gate passed). halt_today/halt_until_human/weekly_defensive all NO. Equity $99,325.49 (day −$4.77 / −0.00% vs last_equity $99,330.26; D1 clear). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $14,010.16 (14.1%). Drawdown −1.15% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills; all 6 GTC 10% trails live (status `new`, qty = position; AVGO stop 360.00). C1 1/3, C2 6/8. Marks: AVGO 384.35 (−2.98%), CL 95.57 (−3.76%), LIN 502.93 (−2.21%), KO 93.42 (−1.42%), CTAS 225.51 (+1.36%), DHR 239.60 (+1.52%). No orders placed.
- **Premarket refresh (UTC):** 2026-12-22 11:07 (premarket routine, 06:07 ET **Tue, not D3 — consumer confidence only**; Alpaca clock closed, opens 09:30, closes 16:00). Pre-open equity $99,333.82 (last_equity re-marked to $99,330.26 from the EOD's $99,323.39; AVGO's official close was 399.79, not 398.60). Cash $85,315.33 = BP, multiplier 1 ✅; LMV $14,018.49 (14.1%). Drawdown −1.14% from the $100,475.28 peak (no new peak; D5 clear, kill line $90,427.75). No fills or order changes since EOD; all 6 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged) (S1/S4 ✅). Flags all NO. C1 1/3, C2 6/8. Unrealized −$169.36 (Alpaca pre-open marks). **⚠️ Semis gap risk: the House passed the MATCH Act chip-export bill 331-0 Mon 12/21; NVDA/AMD −4.3% after hours, AVGO overnight print 386.49 (−3.3% vs close, −2.4% vs entry; 4.9% above S2 368.43, 7.4% above trail 360.00).** **GE `decision: queued` (half size, rank 1); RTX queued as fallback only** — see research_log. No orders placed.
- **EOD (UTC):** 2026-12-21 21:15 (EOD routine, 16:15 ET **Mon, not D3**; Alpaca clock confirms closed, next open Tue 12/22 09:30). Close equity $99,323.39 (day +$45.50 / +0.05% vs last_equity $99,277.89; D1 clear, cap −$1,985.56) vs SPY +0.58% (727.31 → 731.55 IEX) / QQQ +0.03% (677.80 → 677.97) → **−0.54% excess**. Cash $85,315.34 = BP, multiplier 1 ✅; LMV $14,008.05 (14.1% deployed). 15-min equity range $99,229.95–$99,327.73; no new peak. Drawdown −1.15% from the $100,475.28 peak (D5 clear, kill line $90,427.75). WTD +0.04% vs Fri 12/18 close $99,286.45 (D4 clear). No fills after the AVGO open entry; 6/6 GTC 10% trails live (AVGO ratcheted to hwm 400.00 / stop 360.00). C1 1/3, C2 6/8. Unrealized −$179.80. Flags all NO.
- **Midday refresh (UTC):** 2026-12-21 17:32 (midday routine, 12:32 ET **Mon, not D3**; Alpaca clock open, closes 16:00). Equity $99,247.30 (day −$30.59 / −0.03% vs last_equity $99,277.89; D1 clear, cap −$1,985.56) vs SPY +0.31% (727.31 → 729.54 IEX) / QQQ −0.39% (677.80 → 675.13) → ≈ −0.34% excess intraday (86% cash). Cash $85,315.34 = BP, multiplier 1 ✅; LMV $13,931.96 (14.0%). Drawdown −1.22% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills since the AVGO open entry. No S2 (worst CL −5.12%, 2.0% above S2 92.35; LIN −3.38%, 3.4% above its trail), no S3 (best DHR +0.60%). All 6 GTC 10% trails verified live (status `new`, qty = position); trails ratcheted: **DHR hwm 239.44 → stop 215.50**, **AVGO hwm 399.00 → stop 359.10** (S1/S4 ✅). Flags all NO. No orders placed. Unrealized −$255.89.
- **Open-routine refresh (UTC):** 2026-12-21 14:39 (open routine, 09:35 ET **Mon, not D3**; Alpaca clock confirms open, closes 16:00). **1 entry: AVGO 6 @ 396.16** (OTO market buy, `bull-20261221-AVGO-open`, 3 partial fills 14:37:47–14:38:37 UTC; static 8% stop 364.65 cancelled and replaced by GTC 10% trail `bull-20261221-AVGO-trail`, status `new`, stop 356.43, hwm 396.03 — S1/S4 ✅). halt_today/halt_until_human/weekly_defensive all NO. Equity $99,313.67 (day +$35.78 / +0.04% vs last_equity $99,277.89; D1 clear). Cash $85,315.34 = BP, multiplier 1 ✅; LMV $13,998.33 (14.1% deployed). Drawdown −1.16% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **C1 1/3, C2 6/8.** All 6 GTC 10% trails live. Marks 14:39 UTC: CTAS 225.63 (+1.42%), AVGO 395.95 (−0.05%), DHR 235.41 (−0.25%), KO 93.27 (−1.58%), LIN 496.86 (−3.39%), CL 94.99 (−4.34%, 2.9% above S2 92.35).
- **Premarket refresh (UTC):** 2026-12-21 11:07 (premarket routine, 06:07 ET **Mon, not D3**; Alpaca clock closed, opens 09:30, closes 16:00; **Thu 12/24 early close 13:00 and Fri 12/25 closed confirmed via `/calendar`**). Pre-open equity $99,282.98 (last_equity $99,277.89 after the KO/LIN SIP re-mark). Cash $87,692.32 = BP, multiplier 1 ✅; LMV $11,590.66 (11.7%). Drawdown −1.19% from the $100,475.28 peak (no new peak; D5 clear, kill line $90,427.75). No fills or order changes since EOD 12/18. All 5 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged) (S1/S4 ✅). Flags all NO. C1 0/3 (week of 12/21, reset today), C2 5/8. Unrealized −$220.21. **AVGO `decision: queued` (half size)** for the open routine — see research_log.
- **EOD (UTC):** 2026-12-18 21:15 (EOD routine, 16:15 ET **Fri, not D3; quad witching**; Alpaca clock confirms closed, next open Mon 12/21 09:30). Close equity $99,286.45 (day +$35.49 / +0.04% vs last_equity $99,250.96; D1 clear, cap −$1,985.02) vs SPY +1.15% (719.07 → 727.31 IEX) / QQQ +1.54% (667.54 → 677.80) → **−1.11% excess**. **Week (Fri 12/11 close $99,553.26 → Fri 12/18 $99,286.45) −0.27%** vs SPY +3.11% (705.35 → 727.31) → **−3.38% excess**; D4 clear (> −5%). Cash $87,692.32 = BP, multiplier 1 ✅; LMV $11,594.13 (11.7% deployed). Drawdown −1.18% from the $100,475.28 peak (no new peak; 15-min range $99,222.76–$99,397.53; D5 clear, kill line $90,427.75). **No orders or fills today.** 5/8, C2 three slots open; C1 0/3 (week closed 0/3, third straight zero-entry week). All 5 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Unrealized −$216.74. Alpaca marks vs SIP close: KO 93.48 vs 93.38, LIN 495.64 vs 494.15 (expect a small re-mark). Since inception −0.71% vs SPY −4.28% (759.83 → 727.31) → +3.57% excess. Recap issue #65.
- **Midday refresh (UTC):** 2026-12-18 17:32 (midday routine, 12:32 ET **Fri, not D3; quad witching**; Alpaca clock open, closes 16:00). Equity $99,347.52 (day +$96.56 / +0.10% vs last_equity $99,250.96; D1 clear, cap −$1,985.02) vs SPY +1.21% (719.07 → 727.75 IEX) / QQQ +1.30% (667.54 → 676.22) → ≈ −1.11% excess intraday (88% cash). Cash $87,692.32 = BP, multiplier 1 ✅; LMV $11,655.20 (11.7%). Drawdown −1.12% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills today. No S2 (worst CL −3.96%, 3.3% above 92.35; LIN −3.54%, 3.2% above its trail), no S3 (best CTAS +1.96%). All 5 GTC 10% trails verified live (status `new`, qty = position, stops/hwm unchanged) (S1/S4 ✅). Flags all NO. No orders placed. Unrealized −$155.67.
- **Open refresh (UTC):** 2026-12-18 14:36 (open routine, 09:36 ET **Fri, not D3**; Alpaca clock open, closes 16:00). Equity $99,262.24 (day +$11.28 / +0.01% vs last_equity $99,250.96; D1 clear). Cash = BP $87,692.32, multiplier 1 ✅; LMV $11,569.92 (11.7%). Drawdown −1.21% from the $100,475.28 peak (D5 clear). Flags all NO. Nothing queued → **0 entries placed**; no fills; all 5 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). C1 0/3, C2 5/8. Unrealized −$241.50.
- **Premarket refresh (UTC):** 2026-12-18 11:07 (premarket routine, 06:07 ET **Fri, not D3 — UMich final only; quad witching**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,285.60 (last_equity re-marked to $99,250.96 from the EOD's $99,270.03, LIN/KO SIP re-mark as expected). Cash = BP $87,692.32, multiplier 1 ✅; LMV $11,593.28 (11.7%). Drawdown −1.18% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No new peak. No fills or order changes since EOD; all 5 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). **CTAS Q2 FY27 sourced (Alpaca news body): rev $3.07B vs $3.03B est, adj EPS $1.41; FY27 guide raised to rev $12.24–12.30B (from $12.15–12.27B) and adj EPS $5.55–5.61 (from $5.45–5.54)** → F leg reinforced. Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-17 21:15 (EOD routine, 16:15 ET **Thu, not D3**; Alpaca clock confirms closed, next open Fri 12/18 09:30). Close equity $99,270.03 (day +$142.29 / +0.14% vs last_equity $99,127.74; D1 clear, cap −$1,982.55) vs SPY +3.30% (696.11 → 719.07 IEX) / QQQ +4.46% (639.02 → 667.54) → **−3.16% excess** (88% cash in a broad rip). Week-to-date (Fri 12/11 close $99,553.26 → $99,270.03) **−0.28%** vs SPY +1.95% (705.35 → 719.07) → −2.23% excess; D4 clear (> −5%). Cash $87,692.32 = BP, multiplier 1 ✅; LMV $11,577.71 (11.7% deployed). Drawdown −1.20% from the $100,475.28 peak (no new peak; 15-min range $99,124.33–$99,250.88; D5 clear, kill line $90,427.75). **No orders or fills today.** 5/8, C2 three slots open; C1 0/3. All 5 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). **CTAS reported Q2 FY27 BMO and raised its outlook (Alpaca news headline 14:32 UTC; numbers not yet sourced)** → closed 225.39 SIP (+3.58%), now +1.2% from entry; F leg intact, no exit #4. CL closed flat 94.25 (−5.09%), intraday low 92.925 came within 0.6% of S2 92.35. LIN Alpaca mark 495.56 vs SIP close 492.35 (post-close print; expect a ≈ −$13 re-mark). KO: bottling-rights transition announced with CCEP (Alpaca news; neutral). Unrealized −$233.16. Since inception −0.73% vs SPY −5.36% (759.83 → 719.07) → +4.63% excess. Recap issue #64.
- **Midday refresh (UTC):** 2026-12-17 17:32 (midday routine, 12:32 ET **Thu, not D3**; Alpaca clock open, closes 16:00). Equity $99,197.38 (day +$69.64 / +0.07% vs last_equity $99,127.74; D1 clear, cap −$1,982.55) vs SPY +2.86% (696.11 → 716.01 IEX) / QQQ +3.88% (639.02 → 663.79) → ≈ −2.79% excess intraday (88% cash in a broad rip). Cash $87,692.32 = BP, multiplier 1 ✅; LMV $11,505.06 (11.6%). Drawdown −1.27% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills today. No S2 (worst CL −5.35%, 1.8% above 92.35; LIN −4.50%), no S3 (best CTAS +0.49% after Q2 FY27 BMO print, +2.75% day). All 5 GTC 10% trails verified live (status `new`, qty = position, stops/hwm unchanged) (S1/S4 ✅). Flags all NO. No orders placed.
- **Premarket refresh (UTC):** 2026-12-17 11:07 (premarket routine, 06:07 ET **Thu, not D3 — jobless claims, housing starts, Philly Fed only**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,165.97 (last_equity $99,127.74). Cash = BP $87,692.32, multiplier 1 ✅; LMV $11,473.65 (11.6%). Drawdown −1.30% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No new peak. No fills or order changes since EOD; all 5 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Pre-open marks: CL 93.07 (−6.27%, **0.8% above S2 92.35**), CTAS 224.57 (+0.94%; **reports Q2 FY27 today BMO**), DHR 231.99 (−1.70%), KO 92.45 (−2.44%), LIN 488.25 (−5.06%). Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-16 21:15 (EOD routine, 16:15 ET **Wed, not D3**; Alpaca clock confirms closed, next open Thu 12/17 09:30). Close equity $99,127.85 (day −$19.68 / −0.02% vs last_equity $99,147.53; D1 clear, cap −$1,982.95) vs SPY +1.10% (688.52 → 696.11 IEX) / QQQ +2.02% (626.38 → 639.02) → **−1.12% excess**. Week-to-date (Fri 12/11 close $99,553.26 → $99,127.85) **−0.43%** vs SPY −1.31% (705.35 → 696.11) → +0.88% excess; D4 clear (> −5%). Cash $87,692.43 = BP, multiplier 1 ✅; LMV $11,435.42 (11.5% deployed). Drawdown −1.34% from the $100,475.28 peak (no new peak; 15-min range $99,007.86–$99,213.07; D5 clear, kill line $90,427.75). **Two trail fills today: WMT 19 @ 119.63 at 14:35:40 UTC (−$148.78) and NOC 4 @ 535.04 at 20:22:36 UTC (stop 536.42, hwm 596.02; −$20.09)** → realized −$168.87; **5/8, C2 three slots open; C1 0/3.** Remaining 5 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Held five +$87 on the day (DHR +4.19%); exits −$107 vs Tue close. Unrealized −$375.45. **CTAS reports Thu 12/17 BMO** (217.59; trail 207.42 / S2 206.91). LIN 487.91 (−5.13%) is 1.5% above its trail and 2.0% above S2; CL 94.25 (−5.09%) 2.1% above S2. Since inception −0.87% vs SPY −8.39% (759.83 → 696.11) → +7.52% excess. Recap issue #62.
- **Midday refresh (UTC):** 2026-12-16 17:32 (midday routine, 12:32 ET **Wed, not D3**; Alpaca clock open, closes 16:00). Equity $99,187.12 (day +$39.59 / +0.04% vs last_equity $99,147.53; D1 clear, cap −$1,982.95) vs SPY +0.52% (688.52 → 692.10 IEX) / QQQ +0.98% (626.38 → 632.52) → ≈ −0.48% excess intraday. Cash $85,552.28 = BP, multiplier 1 ✅; LMV $13,634.84 (13.7% deployed). Drawdown −1.28% from the $100,475.28 peak (D5 clear, kill line $90,427.75). 6/8. Only fill today: WMT trail 19 @ 119.63 at 14:35:40 UTC (open routine logged it). **No S2** (worst LIN 492.31, −4.27%, 2.9% above S2 478.29 / 2.4% above its 480.55 trail), **no S3** (best NOC +0.71%). All 6 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). **Watch: NOC 543.91 (−2.60% day) is 1.4% above its 536.42 trail** (trail sits 0.7% under entry). DHR bounced +3.06% to 228.71 (−3.09%, 4.2% above S2). CTAS reports Thu 12/17 BMO. No orders placed.
- **Open-routine refresh (UTC):** 2026-12-16 14:36 (open routine, 09:35 ET **Wed, not D3**; Alpaca clock confirms open, closes 16:00). **No entries: nothing `decision: queued` by premarket.** **WMT trail filled 14:35:40 UTC 19 @ 119.63 (−$148.78, −6.14%)** → 6/8, C2 two slots open; C1 0/3. halt_today/halt_until_human/weekly_defensive all NO. Equity $99,013.53 (day −$134.00 / −0.14% vs last_equity $99,147.53; D1 clear, cap −$1,982.95). Cash $85,552.28 = BP, multiplier 1 ✅; LMV $13,461.25 (13.6% deployed). Drawdown −1.45% from the $100,475.28 peak (D5 clear, kill line $90,427.75). Remaining 6 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Marks: LIN 483.48 (−5.99%, 0.6% above its 480.55 trail, 1.1% above S2 478.29); CL 93.55 (−5.79%, 1.3% above S2 92.35); DHR 222.57 (−5.70%, 1.4% above S2 219.49); CTAS 215.04 (−3.34%); KO 92.02 (−2.89%); NOC 551.24 (+2.07%). No orders placed.
- **Premarket refresh (UTC):** 2026-12-16 11:07 (premarket routine, 06:07 ET **Wed, not D3 — November retail sales + industrial production only**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,129.75 (last_equity re-marked to $99,147.53 from the EOD's $99,192.37; LIN's official SIP close was 487.88, not the 497.30 EOD logged). Cash = BP $83,279.32, multiplier 1 ✅; LMV $15,850.43 (16.0%). Drawdown −1.34% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No new peak. No fills or order changes since EOD; all 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Flags all NO. No orders placed.
- **EOD (UTC):** 2026-12-15 21:15 (EOD routine, 16:15 ET **Tue, not D3**; Alpaca clock confirms closed, next open Wed 12/16 09:30). Close equity $99,192.37 (day −$205.56 / −0.21% vs last_equity $99,397.93; D1 clear, cap −$1,987.96) vs SPY −1.27% (697.40 → 688.52 IEX) / QQQ −0.85% (631.77 → 626.38) → **+1.07% excess**. Week-to-date (Fri 12/11 close $99,553.26 → $99,192.37) **−0.36%** vs SPY −2.39% (705.35 → 688.52) → +2.02% excess; D4 clear (> −5%). Cash $83,279.32 = BP, multiplier 1 ✅; LMV $15,913.05 (16.0% deployed). Drawdown −1.28% from the $100,475.28 peak (no new peak; 15-min range $99,149.02–$99,401.96; D5 clear, kill line $90,427.75). No orders placed or filled today. 7/8, C1 0/3. All 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). **All 7 red; held sleeve ≈ −1.28% (−$205.56 on $16,118.61) = 1.0× SPY's down move** — excess came entirely from cash. Unrealized −$479.79. **⚠️ WMT 120.50 (−5.46%) is 0.5% above its 119.87 trail** (likely fills on a soft open); **DHR 221.93 (−5.97%) is 1.1% above S2 219.49** (midday owns). CTAS reports Thu 12/17 BMO. Exit #5: KO calendar day 43 (−1.43%) and CTAS day 36 (−2.58%) inside band, LIN day 36 (−3.30%) out; not applied (user decision pending). Since inception −0.81% vs SPY −9.39% (759.83 → 688.52) → +8.58% excess. Recap issue #61.
- **Open-routine refresh (UTC):** 2026-12-15 14:35 (open routine, 09:35 ET **Tue, not D3**; Alpaca clock confirms open, closes 16:00). **No entries: nothing `decision: queued` by premarket** (SPGI failed T leg). C1 0/3, C2 7/8; halt_today/halt_until_human/weekly_defensive all NO. Equity $99,380.15 (day −$17.78 / −0.02% vs last_equity $99,397.93; D1 clear). Cash $83,279.32 = BP, multiplier 1 ✅; LMV $16,100.83 (16.2% deployed). Drawdown −1.09% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). No orders or fills since EOD 12/14. All 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Marks: DHR 222.67 (−5.65%, 1.4% above S2 219.49 — midday owns it); WMT 122.69 (−3.74%, 2.4% above its 119.87 trail); CL 95.99 (−3.33%); LIN 500.55 (−2.67%); CTAS 218.69 (−1.70%); KO 93.57 (−1.26%); NOC 575.67 (+6.59%) best. No orders placed.
- **Midday refresh (UTC):** 2026-12-15 17:32 (midday routine, 12:32 ET **Tue, not D3**; Alpaca clock open, closes 16:00). Equity $99,215.02 (day −$182.91 / −0.18% vs last_equity $99,397.93; D1 clear, cap −$1,987.96). Cash $83,279.32 = BP, multiplier 1 ✅; LMV $15,935.70 (16.1%). Drawdown −1.25% from the $100,475.28 peak (D5 clear, kill line $90,427.75). No fills today. No S2 (worst DHR −5.86%, 222.18 is 1.2% above S2 219.49), no S3 (best NOC +4.50%). All 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). **WMT −5.05%, 121.02 is 1.0% above its 119.87 trail** (trail fires before S2 118.54). No orders placed.
- **Premarket refresh (UTC):** 2026-12-15 11:07 (premarket routine, 06:07 ET **Tue, not D3 — November PPI 08:30 ET only**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,422.84 (last_equity $99,397.93, Alpaca re-mark; EOD logged $99,416.04). Cash $83,279.32 = BP, multiplier 1 ✅ (−$0.06 vs EOD read, no fills); LMV $16,143.52 (16.2% deployed). Peak unchanged $100,475.28; drawdown −1.05% (D5 clear, trigger ≤ $90,427.75). 7/8 (C2 one slot open), C1 0/3. All 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). No orders or fills since EOD 12/14. Flags all NO. **Nothing queued for the open: SPGI closed under its 50d (446.55 vs 449.09) with the stack mixed → T leg fails.**
- **Earlier EOD (UTC):** 2026-12-14 21:16 (EOD routine, 16:16 ET **Mon, not D3**; Alpaca clock confirms closed, next open Tue 12/15 09:30). Close equity $99,416.04 (day −$80.74 / −0.08% vs last_equity $99,496.78; D1 clear, cap −$1,989.94) vs SPY −1.13% (705.35 → 697.40 IEX) / QQQ −1.32% (640.19 → 631.77) → **+1.05% excess**. Week-to-date (Fri 12/11 close $99,553.26 → $99,416.04) **−0.14%** vs SPY −1.13% → +0.99% excess; D4 clear (> −5%). Cash $83,279.38 = BP, multiplier 1 ✅; LMV $16,136.66 (16.2% deployed). Drawdown −1.05% from the $100,475.28 peak (no new peak; 15-min range $99,397.51–$99,565.49; D5 clear, kill line $90,427.75). **TGT trail filled 14:39 UTC 13 @ 162.50 (−$31.02)** → 7/8, C2 one slot open; C1 0/3. All 7 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Sleeve ≈ −0.35% on the held 7 (−$57.39) + TGT exit vs Fri close (−$23.40). Unrealized −$256.18. DHR 223.59 (−5.26%) 1.9% above S2 219.49; WMT 122.79 (−3.66%) 2.4% above its 119.87 trail. Since inception −0.58% vs SPY −8.22% (759.83 → 697.40) → +7.64% excess. Recap issue #60.
- **Midday refresh (UTC):** 2026-12-14 17:32 (midday routine, 12:32 ET **Mon, not D3**; Alpaca clock open, closes 16:00). Equity $99,406.90 (day −$89.88 / −0.09% vs last_equity $99,496.78; D1 clear, cap −$1,989.94). Cash $83,279.38 = BP, multiplier 1 ✅; LMV $16,127.52 (16.2%). Drawdown −1.06% from the $100,475.28 peak (D5 clear, kill line $90,427.75). **TGT trail filled 14:39 UTC: 13 @ 162.50 (stop 162.77, hwm 180.86), realized −$31.02, held 15 trading days → C2 7/8, one slot open for premarket to queue.** No S2 (worst DHR −5.17%, 1.9% above 219.49), no S3 (best NOC +5.84%). All 7 trails live. No orders placed.
- **Open-routine refresh (UTC):** 2026-12-14 14:35 (open routine, 09:35 ET **Mon, not D3**; Alpaca clock confirms open, closes 16:00). **No entries: SPGI's conditional queue lapsed — Alpaca `/positions` = 8 at 09:35 (C2 8/8; TGT's trail did not fill).** C1 0/3; halt_today/halt_until_human/weekly_defensive all NO. Equity $99,447.80 (day −$48.98 / −0.05% vs last_equity $99,496.78; D1 clear). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,280.97 (18.4% deployed). Drawdown −1.02% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). No orders or fills since EOD 12/11. All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Marks: **TGT 163.53 (−0.83%), only 0.46% above its 162.77 trail**; DHR 222.97 (−5.53%, 1.6% above S2 219.49 — midday owns it); CL 96.22 (−3.10%); WMT 123.67 (−2.97%); LIN 502.74 (−2.25%); KO 93.57 (−1.26%); CTAS 223.05 (+0.26%); NOC 568.22 (+5.21%) best. No orders placed.
- **Premarket refresh (UTC):** 2026-12-14 11:07 (premarket routine, 06:07 ET **Mon, not D3 — no D3 day this week**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,546.99 (last_equity $99,496.78, Alpaca re-mark; EOD logged $99,553.26). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,380.16 (18.5% deployed). Peak unchanged $100,475.28; drawdown −0.92% (D5 clear, trigger ≤ $90,427.75). No fills or order changes since EOD 12/11; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Flags all NO. C1 resets 0/3 (week of 12/14), C2 8/8. **Data correction:** CL's official 12/11 close was **96.65 (−1.56%)** per Alpaca SIP/IEX bars and `/positions` lastday, not the 98.67 (+0.50%) the EOD logged; CL is −2.67% from entry, not −0.63%. Pre-open marks: **TGT 166.95 (+1.6% vs Fri; 2.6% above its 162.77 trail)** — the trail is less likely to fill at the open than EOD expected. DHR 223.07 (−5.48%), 1.6% above S2 219.49. CTAS reports Q2 FY27 Thu 12/17 BMO. Exit #5: KO calendar day 42, −0.18% (inside band); not applied, user decision pending.
- **EOD (UTC):** 2026-12-11 21:16 (EOD routine, 16:16 ET **Fri, not D3**; Alpaca clock confirms closed, next open Mon 12/14 09:30). Close equity $99,553.26 (day −$28.00 / −0.03% vs last_equity $99,581.26; D1 clear, cap −$1,991.63) vs SPY +0.27% (703.47 → 705.35 IEX) / QQQ +1.26% (632.21 → 640.19) → **−0.30% excess**. Week (Fri 12/4 close $100,067.27 → $99,553.26) **−0.51%** vs SPY −3.13% (728.16 → 705.35) → **+2.62% excess**; D4 clear (> −5%). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,386.43 (18.5% deployed). Drawdown −0.92% from the $100,475.28 peak (D5 clear, kill line $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). No fills or new orders today. **DHR 222.37 (−5.78%) closes 1.3% above S2 219.49; TGT 164.30 closes 0.9% above its 162.77 trail** (GS Sell 12/10) → likely to fill on a weak Monday open, which would free a C2 slot. Unrealized −$149.95. Exit #5: KO calendar day 39, −0.59% (inside band); not applied, user decision pending.
- **Last refresh (UTC):** 2026-12-11 14:35 (open routine, 09:35 ET **Fri, not D3**; Alpaca clock confirms open, closes 16:00). **No entries: SPGI's conditional queue lapsed — Alpaca `/positions` = 8 at 09:35 (C2 8/8; TGT's trail did not fill).** C1 0/3; halt_today/halt_until_human/weekly_defensive all NO. Equity $99,643.01 (day +61.75 / +0.06% vs last_equity $99,581.26; D1 clear). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,476.18 (18.5% deployed). Drawdown -0.83% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). No orders or fills since EOD 12/10. All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Marks: DHR 221.27 (−6.25%, **$1.78 / 0.8% above S2 219.49** — midday owns it); TGT 166.24 (+0.82%, 2.1% above its 162.77 trail); NOC 573.99 (+6.28%) best. No orders placed.
- **Midday refresh (UTC):** 2026-12-11 17:32 (midday routine, 12:32 ET **Fri, not D3**; Alpaca clock open, closes 16:00). Equity $99,627.01 (day +$45.75 / +0.05% vs last_equity $99,581.26; D1 clear, cap −$1,991.63) vs SPY +0.81% (703.47 → 709.14 IEX) / QQQ +1.68% (632.21 → 642.83) → ≈ −0.76% excess intraday. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,460.18 (18.5% deployed). Drawdown −0.84% from the $100,475.28 peak (D5 clear, kill line $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). No fills or closed orders since EOD 12/10. **No S2/S3 actions; no orders placed.** DHR 222.97 (−5.53%) held 1.6% above S2 219.49; TGT 166.33 (+0.88% from entry) 2.2% above its trail. Unrealized −$76.20. Exit #5: KO calendar day 39, −0.27% (inside band) — not applied, user decision still pending.
- **Premarket refresh (UTC):** 2026-12-11 11:07 (premarket routine, 06:07 ET **Fri, not D3**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,561.00 (last_equity $99,581.26, Alpaca re-mark; EOD logged $99,579.21). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,394.17 (18.5% deployed). Peak unchanged $100,475.28; drawdown −0.91% (D5 clear, trigger ≤ $90,427.75). No fills or closed orders since EOD 12/10; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). **⚠️ TGT: Goldman Sachs downgraded to Sell (PT $138) late 12/10; pre-open 164.38 is only 1.0% above its 162.77 trail.** DHR pre-open 222.55 (−5.70%), 1.4% above S2 219.49, and closed 12/10 2.4% under its 50d.
- **Earlier EOD (UTC):** 2026-12-10 21:16 (EOD routine, 16:16 ET **Thu, CPI day**; Alpaca clock confirms closed, next open Fri 12/11 09:30). Close equity $99,579.21 (day −$342.72 / −0.34% vs last_equity $99,921.93) vs SPY −2.92% (724.61 → 703.47 IEX) / QQQ −3.27% (653.61 → 632.21) → **+2.57% excess** (≈ +2.38 pts cash, ≈ +0.20 pts selection). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,412.38 (18.5% deployed). Drawdown −0.89% from the $100,475.28 peak (no new peak; 15-min range $99,558.66–$99,660.69; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today (D3 CPI, C2 8/8). 8/8, C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position); stops/hwm unchanged since 12/4. Sleeve −1.83% on the day (7 of 8 red; TGT −3.84%, **DHR −3.69%**, LIN −2.30%, CTAS −1.66%; NOC +0.32% only green). Unrealized −$124.00. **⚠️ DHR closed 222.15 (−5.87%), 1.2% / $2.66 above S2 219.49 → Fri midday cuts it if ≤ 219.49.** TGT 165.17 is 1.5% above its 162.77 trail (dead zone). Exit #5: KO calendar day 38, +0.34% (inside band); DHR out of band. Not applied — user decision pending. Week (since Fri 12/4 close $100,067.27) −0.49% vs SPY −3.39% (728.16 → 703.47) → +2.90% excess (D4 clear). Since inception −0.42% vs SPY −7.42% (759.83 → 703.47) → +7.00% excess. Recap issue #57.
- **Earlier EOD (UTC):** 2026-12-09 21:16 (EOD routine, 16:16 ET **Wed, FOMC day**; Alpaca clock confirms closed, next open Thu 12/10 09:30). Close equity $99,915.06 (day −$69.50 / −0.07% vs last_equity $99,984.56) vs SPY +0.01% (724.57 → 724.61 IEX) / QQQ +0.57% (649.90 → 653.61) → **−0.08% excess**. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,748.23 (18.7% deployed). Drawdown −0.56% from the $100,475.28 peak (no new peak; 15-min range $99,795.14–$99,990.77; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today (D3 FOMC, C2 8/8). 8/8 (C2 full), C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position); stops/hwm unchanged since EOD 12/4. Sleeve ≈ −0.37% on the day: **DHR −2.11% (235.62 → 230.65, −$49.7)**, TGT −1.10%, KO −1.07%, NOC −0.30%, WMT −0.17%; CTAS +1.02%, LIN +0.75%, CL +0.09%. Unrealized +$211.85. Nothing at S2/S3. **Exit #5: KO calendar day 37, +1.32%; DHR calendar day 40, −2.27% (both inside band). Not applied — user decision pending.** Week (since Fri 12/4 close $100,067.27) −0.15% vs SPY −0.49% (728.16 → 724.61) → +0.34% excess (D4 clear). Since inception −0.08% vs SPY −4.63% (759.83 → 724.61) → +4.55% excess. Recap issue #56.
- **Premarket refresh (UTC):** 2026-12-10 11:07 (premarket routine, 06:07 ET **Thu, November CPI 08:30 ET = D3**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,796.52 (last_equity $99,921.93, Alpaca re-mark; EOD logged $99,915.06). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,629.69 (18.7% deployed). Peak unchanged $100,475.28; drawdown −0.68% (D5 clear, trigger ≤ $90,427.75). No fills or order changes since EOD 12/9; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Flags all NO. **Thu 12/10 is D3 (CPI) → no entries; Step 4 research skipped.** Fri 12/11 is the only eligible day left this week. C1 0/3, C2 8/8 → no entry capacity, nothing queued. Unrealized +$93.31 on thin pre-open marks: **TGT 166.57 (−3.03% vs close, no Alpaca news; trail 162.77 now 2.3% below)**, DHR 228.00 (−1.15%). Exit #5: KO calendar day 38, +1.36% (inside band); **DHR calendar day 41, −3.39% pre-open, just outside the ±3% band on a thin mark**. Not applied by premarket (midday owns; user decision pending on #44–#56).
- **Open-routine refresh (UTC):** 2026-12-10 14:35 (open routine, 09:35 ET **Thu**; Alpaca clock confirms open, closes 16:00). **No entries: November CPI D3 blackout, and nothing `decision: queued` by premarket** (C1 0/3, C2 8/8 full; halt_today/halt_until_human/weekly_defensive all NO). Equity $99,749.16 (day −$172.77 / −0.17% vs last_equity $99,921.93; D1 clear). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,582.33 (18.6% deployed). Drawdown −0.72% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). No orders or fills since EOD 12/9. All 8 GTC 10% trails live (status `new`, qty = position) (S1/S4 ✅); stops/hwm unchanged. Marks vs entry: NOC 571.49 (+5.82%), KO 95.71 (+1.00%), TGT 166.07 (+0.72%), LIN 515.86 (+0.31%), CTAS 222.83 (+0.16%), CL 98.52 (−0.79%), WMT 125.22 (−1.76%), DHR 229.24 (−2.87%); nothing at S2/S3 (DHR S2 219.49).
- **Midday refresh (UTC):** 2026-12-10 17:42 (midday routine, 12:42 ET **Thu, CPI day**; Alpaca clock open, closes 16:00). Equity $99,580.51 (day −$341.42 / −0.34% vs last_equity $99,921.93; D1 clear, cap −$1,998.44) vs SPY −2.15% (724.61 → 709.05 IEX) / QQQ −2.23% (653.61 → 639.01) post-CPI → ≈ +1.81% excess intraday (cash did the work; sleeve ≈ −1.8%). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,413.68 (18.5% deployed). Drawdown −0.89% from the $100,475.28 peak (D5 clear, kill line $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). No fills since EOD 12/9. **No S2/S3 actions; no orders placed.** Worst DHR 224.48 (−4.88%, 2.2% above S2 219.49; trail 214.61); TGT 165.69 (−3.54% day) now 1.8% above its 162.77 trail. Unrealized −$122.70. Exit #5: DHR −4.88% (out of band); KO calendar day 38, −0.58% (inside band) — not applied, same strict reading, user decision still pending.
- **Earlier EOD (UTC):** 2026-12-08 21:16 (EOD routine, 16:16 ET **Tue**; Alpaca clock confirms closed, next open Wed 12/9 09:30). Close equity $99,968.33 (day −$25.91 / −0.03% vs last_equity $99,994.24) vs SPY +0.48% (721.09 → 724.57 IEX) / QQQ +0.90% (644.13 → 649.90) → **−0.51% excess**. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,801.50 (18.8% deployed). Drawdown −0.50% from the $100,475.28 peak (no new peak; 15-min range $99,935.44–$100,017.77; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today (nothing queued, C2 8/8). 8/8 (C2 full), C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position); stops/hwm unchanged since EOD 12/4. Sleeve ≈ −0.14% on the day: **TGT −3.33% (178.70 → 172.74, no Alpaca news) = −$77.5**, LIN −1.22%; other six green (DHR +0.99%, CTAS +0.73%, KO +0.71%, WMT +0.60%, CL +0.37%), ex-TGT ≈ +0.31%. Unrealized +$265.12. Nothing at S2/S3. **Exit #5: KO calendar day 36, +2.38% (inside band); DHR calendar day 39, −0.17% (inside band, not continuously). Neither applied — user decision pending (no reply on #44–#52).** Week (since Fri 12/4 close $100,067.27) −0.10% vs SPY −0.49% (728.16 → 724.57) → +0.39% excess (D4 clear). Since inception −0.03% vs SPY −4.64% (759.83 → 724.57) → +4.61% excess. Recap issue #54.
- **Premarket refresh (UTC):** 2026-12-09 11:07 (premarket routine, 06:07 ET **Wed**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $100,001.31 (last_equity $99,984.56, Alpaca re-mark; EOD logged $99,968.33). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,834.48 (18.8% deployed). Peak unchanged $100,475.28; drawdown −0.47% (D5 clear, trigger ≤ $90,427.75). No fills or order changes since EOD 12/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Flags all NO. **Wed 12/9 is D3 (FOMC decision + SEP, 14:00 ET) → no entries; Step 4 research skipped.** Thu 12/10 CPI is also D3; Fri 12/11 is the only eligible day left this week. C1 0/3, C2 8/8 → no entry capacity, nothing queued. Unrealized +$298.10. Exit #5: KO calendar day 37, +2.80% pre-open (inside band, near the +3% edge); DHR calendar day 40, −0.17% (inside band, not continuously). Not applied by premarket (midday owns; user decision pending on #44–#54).
- **Midday refresh (UTC):** 2026-12-09 17:42 (midday routine, 12:42 ET **Wed**, FOMC day — decision 14:00 ET; Alpaca clock open, closes 16:00). Equity $99,884.46 (day −$100.10 / −0.10% vs last_equity $99,984.56; D1 clear, cap −$1,999.69) vs SPY −0.23% (724.57 → 722.91 IEX) / QQQ +0.07% → ≈ +0.13% excess intraday. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,717.63 (18.7% deployed). Drawdown −0.59% from the $100,475.28 peak (D5 clear, kill line $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). No fills since EOD 12/8. No S2/S3 actions; no orders placed. Exit #5: KO calendar day 37 (+1.05%), DHR calendar day 40 (−1.97%) both inside the ±3% band — not applied, same strict reading, user decision still pending.
- **Earlier EOD (UTC):** 2026-12-07 21:16 (EOD routine, 16:16 ET **Mon**; Alpaca clock confirms closed, next open Tue 12/8 09:30). Close equity $99,999.30 (day −$75.67 / −0.08% vs last_equity $100,074.97) vs SPY −0.97% (728.16 → 721.09 IEX) / QQQ −1.59% (654.57 → 644.13) → **+0.89% excess**. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,832.47 (18.8% deployed). Drawdown −0.47% from the $100,475.28 peak (no new peak; 15-min range $99,963.55–$100,229.60; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today (nothing queued; open routine committed to branch `claude/brave-shannon-6abihc` only). 8/8 (C2 full), C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position); stops/hwm unchanged since EOD 12/4. Sleeve ≈ −0.40% on the day (NOC −2.00%, LIN −1.24%, CTAS −1.01%; TGT +1.05%, KO +0.65%). Unrealized +$296.09. Nothing at S2/S3. **Exit #5: KO calendar day 35, +1.66% (inside band); DHR calendar day 38, −1.15% (inside band, not continuously). Neither applied — user decision pending (no reply on #44–#50).** Week (since Fri 12/4 close $100,067.27) −0.07% vs SPY −0.97% (D4 clear). Since inception −0.00% vs SPY −5.10% (759.83 → 721.09) → +5.10% excess. Recap issue #52.
- **Earlier EOD (UTC):** 2026-12-04 21:16 (EOD routine, 16:16 ET **Fri**; Alpaca clock confirms closed, next open Mon 12/7 09:30). Close equity $100,067.27 (day +$149.56 / +0.15% vs last_equity $99,917.71) vs SPY −1.47% (739.03 → 728.16 IEX) / QQQ −2.61% (672.095 → 654.57) → **+1.62% excess**. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,900.44 (18.9% deployed). Drawdown −0.41% from the $100,475.28 peak (no new peak; 15-min range $100,009.66–$100,226.63; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today (D3 NFP). 8/8 (C2 full), C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position); stops/hwm unchanged since midday (NOC 536.42/596.02, TGT 162.77/180.86). **All 8 names green on the day** (sleeve ≈ +0.80%: CTAS +1.83%, DHR +1.75%, KO +0.83%). Unrealized +$364.06. Nothing at S2/S3. **Exit #5: KO calendar day 32, +0.93% (inside band); DHR calendar day 35, −1.54% (back inside band, not continuously). Neither applied — user decision pending (no reply on #44–#48).** Week (since Fri 11/27 close $100,155.20) −0.09% vs SPY −0.10% (728.86 → 728.16) → +0.01% excess (D4 clear). Since inception +0.07% vs SPY −4.17% (759.83 → 728.16) → +4.24% excess. Recap issue #49.
- **Premarket refresh (UTC):** 2026-12-08 11:07 (premarket routine, 06:07 ET **Tue**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,936.55 (last_equity $99,994.24, Alpaca re-mark; EOD logged $99,999.30). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,769.72 (18.8% deployed). Peak unchanged $100,475.28; drawdown −0.54% (D5 clear, trigger ≤ $90,427.75). No fills or order changes since EOD 12/7; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Flags all NO. Tue 12/8 not D3 (FOMC Wed 12/9, CPI Thu 12/10 are). C1 0/3, C2 8/8 → no entry capacity, nothing queued. Unrealized +$233.34. CL pre-open mark 97.15 (−1.56% vs close, −2.17% from entry; no news found, thin pre-open mark). Exit #5: KO calendar day 36, +1.36% (inside band); DHR calendar day 39, −1.03% (inside band, not continuously). Not applied by premarket (midday owns; user decision pending on #44–#52).
- **Midday refresh (UTC):** 2026-12-08 17:42 (midday routine, 12:42 ET **Tue**; Alpaca clock open, closes 16:00). Equity $99,953.84 (day −$40.40 / −0.04% vs last_equity $99,994.24; D1 clear, cap −$1,999.88) vs SPY +0.23% (721.09 → 722.78 IEX) / QQQ +0.67% → ≈ −0.27% excess intraday. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,787.01 (18.8% deployed). Drawdown −0.52% from the $100,475.28 peak (D5 clear, kill line $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). No fills since EOD 12/7. No S2/S3 actions. Exit #5: KO calendar day 36 (+1.51%), DHR calendar day 39 (−0.74%), both inside band; not applied (user decision pending).
- **Midday refresh (UTC):** 2026-12-07 17:42 (midday routine, 12:42 ET **Mon**; Alpaca clock open, closes 16:00). Equity $100,031.39 (day −$43.58 / −0.04% vs last_equity $100,074.97; D1 clear, cap −$2,001.50) vs SPY −1.13% (728.16 → 719.95 IEX) / QQQ −1.84% → ≈ +1.09% excess intraday. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,864.56 (18.9% deployed). Drawdown −0.44% from the $100,475.28 peak (D5 clear, kill line $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). No S2/S3 actions.
- **Premarket refresh (UTC):** 2026-12-07 11:07 (premarket routine, 06:07 ET **Mon**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $100,114.25 (last_equity $100,074.97, Alpaca re-mark; EOD logged $100,067.27). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,947.42 (18.9% deployed). Peak unchanged $100,475.28; drawdown −0.36% (D5 clear, trigger ≤ $90,427.75). No fills or order changes since EOD 12/4; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Flags all NO. Not D3 (FOMC Wed 12/9, CPI Thu 12/10 are). C1 resets 0/3 (week of 12/7); C2 8/8 → no entry capacity, nothing queued. Unrealized +$411.06. Exit #5: KO calendar day 35, +1.76% (inside band); DHR calendar day 38, −1.44% (inside band, not continuously). Not applied by premarket (midday owns; user decision pending on #44–#48).
- **Premarket refresh (UTC):** 2026-12-04 11:07 (premarket routine, 06:07 ET **Fri**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $100,054.70 (last_equity $99,917.71, Alpaca re-mark; EOD logged $99,940.34). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,887.87 (18.9% deployed). Peak unchanged $100,475.28; drawdown −0.42% (D5 clear, trigger ≤ $90,427.75). No fills since EOD 12/3. 8/8 (C2 full), C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Pre-open marks: DHR 229.81 (−2.63%), KO 95.70 (+0.99%), NOC 588.50 (+8.97%), CTAS 219.50 (−1.34%), LIN 530.50 (+3.15%), WMT 127.96 (+0.39%), TGT 176.91 (+7.29%), CL 99.20 (−0.10%); unrealized +$351.49. **Fri 12/4 is D3 (November NFP 08:30 ET) → no entries today; Step 4 research skipped.** **CTAS set Q2 FY27 earnings for Thu 12/17** (Alpaca news 12/3 21:32 UTC). KO exit #5 still awaiting user (calendar day 32; no reply on #44–#48).
- **Open-routine refresh (UTC):** 2026-12-04 14:36 (open routine, 09:36 ET **Fri**; Alpaca clock confirms open, closes 16:00). **No entries: NFP D3 blackout, and nothing `decision: queued` by premarket** (C1 0/3, C2 8/8 full; halt_today/halt_until_human/weekly_defensive all NO). Equity $100,125.40 (day +$207.69 / +0.21% vs last_equity $99,917.71; D1 clear). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,958.57 (18.9% deployed). Drawdown −0.35% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). No fills since EOD 12/3. All 8 GTC 10% trails live (status `new`, qty = position) (S1/S4 ✅); hwm moved on NOC 588.00→595.17 (stop 529.20→535.65) and TGT 178.41→180.42 (stop 160.57→162.37), others unchanged. Marks: NOC 594.00 (+9.99%), TGT 179.34 (+8.76%), LIN +2.92%, KO +0.29%, CL +0.16%, CTAS +0.08%, WMT −0.12%, DHR −2.19%; nothing at S2/S3.
- **Midday refresh (UTC):** 2026-12-04 17:42 (midday routine, 12:42 ET **Fri**; Alpaca clock open, closes 16:00, next open Mon 12/7 09:30). Equity $100,071.69 (day +$153.98 / +0.15% vs last_equity $99,917.71; D1 clear, cap −$1,998.35). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,904.86 (18.9% deployed). Drawdown −0.40% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position); Alpaca ratcheted NOC hwm 596.02 (stop 536.42) and TGT hwm 180.86 (stop 162.77). Nothing at S2/S3; no orders placed. SPY −1.22% (739.03 → 730.03) / QQQ −2.34% post-NFP → book ≈ +1.37% excess intraday.
- **Premarket refresh (UTC):** 2026-12-03 11:08 (premarket routine, 06:08 ET **Thu**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,839.33 (last_equity $99,889.98, Alpaca re-mark; EOD logged $99,905.67). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,672.50 (18.7% deployed). Peak unchanged $100,475.28; drawdown −0.63% (D5 clear, trigger ≤ $90,427.75). No fills since EOD 12/2. 8/8 (C2 full), C1 0/3 → nothing queued (no slot). All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Pre-open marks: DHR 228.68 (−3.11%), KO 94.35 (−0.44%), NOC 565.61, CTAS 222.49 (+0.00%), LIN 520.00, WMT 125.75 (−1.34%), TGT 176.50 (+7.04%), CL 98.36 (−0.95%); unrealized +$167.12. Not D3 (Fri 12/4 NFP is). **⚠️ CTAS: FTC + 7 states + DC sued 12/2 after the close to block the $5.5B UniFirst deal (Canada's Competition Bureau too); the noted binary risk has resolved adversely — midday thesis review flagged (see research_log). TGT: Roth downgraded to Sell, PT $142.** KO exit #5 still awaiting user (calendar day 31).
- **Midday refresh (UTC):** 2026-12-03 17:43 (midday routine, 12:43 ET **Thu**; Alpaca clock open, closes 16:00). Equity $99,858.85 (day −$31.13 / −0.03% vs last_equity $99,889.98; D1 clear, cap −$1,997.80). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,692.02 (18.7% deployed). Drawdown −0.61% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position); Alpaca ratcheted **NOC hwm 567.38→584.63 (stop 526.17)** and **TGT hwm 176.73→178.41 (stop 160.57)**, others unchanged. No fills since EOD 12/2. Nothing at S2/S3, no actions. Worst DHR 227.77 (−3.49%, 3.6% above S2), best NOC +8.15%. Unrealized +$155.66. SPY 739.70 (+0.12% IEX vs 738.845), QQQ +1.14% → ≈ −0.15% excess on the day. **CTAS thesis review (FTC suit): HOLD**: 216.57 (−3.17% day, −2.66% from entry; under the 21 EMA 223.13 and the 20-bar low 216.87, so the T leg weakened), but exit #4 is not met: the suit was the named binary risk at entry and doesn't touch the organic beat/raise thesis; trail 207.42 / S2 206.91 govern (see research_log). **KO exit #5 (day 32, −0.29%) still not applied; user decision pending.**
- **Earlier EOD (UTC):** 2026-12-01 21:16 (EOD routine, 16:16 ET **Tue**; Alpaca clock confirms closed, next open Wed 12/2 09:30). Close equity $99,719.67 (day −$231.86 / −0.23% vs last_equity $99,951.53) vs SPY +0.96% (732.13 → 739.16 IEX) / QQQ +1.84% (658.03 → 670.16) → **−1.19% excess**. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,552.84 (18.6% deployed). Drawdown −0.75% from the $100,475.28 peak (no new peak; 15-min range $99,696.29–$99,900.68; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today. 8/8 (C2 full), C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position); no hwm moved since midday. Book −1.23% on the day (7 of 8 red; KO −1.86%, WMT −1.96%, DHR −1.83%, CL −1.60%; TGT the only green +0.17%) vs SPY +0.96%; attribution ≈ −0.78 pts cash, ≈ −0.41 pts selection. Unrealized +$16.46. **DHR closed 224.79 (−4.75%), 2.4% above S2 219.49; out of the exit #5 band.** **KO −0.64% on calendar day 29 (inside band 91.92–97.61) → day 30 is Wed 12/2; exit #5 likely due at midday.** Week (since Fri 11/27 close $100,155.20) −0.43% (D4 clear). Since inception −0.28% vs SPY −2.72% (759.83 → 739.16) → +2.44% excess. Recap issue #44
- **Midday refresh (UTC):** 2026-12-02 17:42 (midday routine, 12:42 ET **Wed**; Alpaca clock open, closes 16:00). Equity $99,929.69 (day +$216.74 / +0.22% vs last_equity $99,712.95; D1 clear, cap −$1,994.26). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,762.86 (18.8% deployed). Drawdown −0.54% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position); NOC hwm 565.19→567.18 (stop 510.46), others unchanged. No fills since EOD 12/1. Nothing at S2/S3, no actions. Worst DHR 228.91 (−3.01%, 4.3% above S2), best NOC +4.98% / TGT +4.97%. Unrealized +$226.47. SPY 740.43 (+0.17% IEX vs 739.16), QQQ −0.29% → ≈ +0.05% excess on the day. **Exit #5 ruling on KO (day 30, 95.51 = +0.79%, inside band): NOT applied** — strict "flat for 30 days" reading (hwm 100.56 = +6.1%), same reading used for DHR on 11/30, and exit #5 still has no owning routine. Needs a user decision (see research_log).
- **Premarket refresh (UTC):** 2026-12-02 11:08 (premarket routine, 06:08 ET **Wed**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,784.13 (last_equity $99,712.95, Alpaca re-mark; EOD logged $99,719.67). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,617.30 (18.7% deployed). Peak unchanged $100,475.28; drawdown −0.69% (D5 clear, trigger ≤ $90,427.75). No fills since EOD 12/1. 8/8 (C2 full), C1 0/3 → nothing queued (no slot). All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Pre-open marks: DHR 225.80 (−4.33%), KO 95.14 (+0.40%), NOC 554.95, CTAS 224.15, LIN 527.29, WMT 128.95, TGT 169.50, CL 97.50 (−1.81%); unrealized +$80.92. Not D3. Next D3: Fri 12/4 NFP, Wed 12/9 FOMC, Thu 12/10 CPI. **KO hits calendar day 30 today, inside the exit #5 band**
- **Earlier EOD (UTC):** 2026-11-30 21:16 (EOD routine, 16:16 ET **Mon**; Alpaca clock confirms closed, next open Tue 12/1 09:30). Close equity $99,923.82 (day −$214.09 / −0.21% vs last_equity $100,137.91) vs SPY +0.45% (728.86 → 732.13 IEX) / QQQ +1.11% (650.805 → 658.03) → **−0.66% excess**. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,756.99 (18.8% deployed). Drawdown −0.55% from the $100,475.28 peak (no new peak; 15-min range $99,901.89–$100,115.03; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today. 8/8 (C2 full), C1 0/3. All 8 GTC 10% trails live (status `new`, qty = position); no hwm moved since midday. Book −1.13% on the day (staples/retail: WMT −2.56%, CTAS −2.00%, KO −1.22%, CL −1.06%) vs SPY +0.45%; attribution ≈ −0.36 pts cash, ≈ −0.30 pts selection. Unrealized +$220.61. **DHR closed 228.98 (−2.98%), back inside the ±3% exit #5 band on calendar day 31** (not continuously flat: −4.38% on 11/24). Week (since Fri 11/27 close $100,155.20) −0.23% (D4 clear). Since inception −0.08% vs SPY ≈ −3.65%. Recap issue #43
- **Premarket refresh (UTC):** 2026-12-01 11:08 (premarket routine, 06:08 ET **Tue**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $99,877.49 (last_equity $99,951.53, Alpaca re-mark; EOD logged $99,923.82). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,710.66 (18.7% deployed). Peak unchanged $100,475.28; drawdown −0.59% (D5 clear, trigger ≤ $90,427.75). No fills since EOD 11/30. 8/8 (C2 full), C1 0/3 → nothing queued (no slot). All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Pre-open marks: DHR 228.65 (−3.12%), KO 94.94 (+0.19%), NOC 558.59, CTAS 224.72, LIN 529.02, WMT 128.88, TGT 170.55, CL 98.70 (−0.60%); unrealized +174.28. Not D3. Next D3: Fri 12/4 NFP, Wed 12/9 FOMC, Thu 12/10 CPI
- **Open-routine refresh (UTC):** 2026-12-01 14:36 (open routine, 09:36 ET **Tue**; Alpaca clock confirms open, closes 16:00). **No entries: nothing `decision: queued` by premarket** (C1 0/3, C2 8/8 full; not D3; halt_today/halt_until_human/weekly_defensive all NO). Equity $99,891.36 (day −$60.17 / −0.06% vs last_equity $99,951.53; D1 clear). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,724.53 (18.7% deployed). Drawdown −0.58% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Marks: DHR 231.04 (−2.11%), CL 98.29 (−1.02%), KO 95.26 (+0.52%), CTAS 225.02 (+1.14%), WMT 129.12 (+1.30%), LIN 526.15 (+2.31%), TGT 169.77 (+2.96%), NOC 560.18 (+3.73%).
- **Midday refresh (UTC):** 2026-12-01 17:43 (midday routine, 12:43 ET **Tue**; Alpaca clock open, closes 16:00). Equity $99,781.05 (day −$170.48 / −0.17% vs last_equity $99,951.53; D1 clear, cap −$1,999.03). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,614.22 (18.7% deployed). Drawdown −0.69% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position); NOC hwm 562.89→565.19 (stop 508.67), others unchanged. No fills since EOD 11/30. Nothing at S2/S3, no actions. Worst DHR 228.51 (−3.18%, 4.1% above S2), best TGT +3.85%. Staples lagging again (WMT −2.25%, CL −1.52%, KO −1.49% on the day). Unrealized +$77.84. SPY 738.79 (+0.91% IEX vs 732.13), QQQ +1.53% → ≈ −1.08% excess on the day. **Exit #5 courtesy check:** DHR day 32 at −3.18%, outside band (228.93–243.09) → not triggered; KO day 29 at −0.26% (inside band), day 30 is Wed 12/2
- **Earlier EOD (UTC):** 2026-11-27 21:16 (EOD routine, 16:16 ET **Fri, post-Thanksgiving half day, 13:00 close**; Alpaca clock confirms closed, next open Mon 11/30 09:30). Close equity $100,155.20 (day +$114.56 / +0.11% vs last_equity $100,040.64) vs SPY +1.69% (716.735 → 728.86 IEX) / QQQ +2.66% (633.92 → 650.805) → **−1.58% excess**. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,988.37 (19.0% deployed). Drawdown −0.32% from the $100,475.28 peak (no new peak; 15-min range $100,027.20–$100,149.25; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today. 8/8 (C2 full), C1 3/3 (resets Mon 11/30). All 8 GTC 10% trails live (status `new`, qty = position); LIN hwm 531.92→532.78 (stop 479.50). Book +0.61% on the day (+$114.56 on ~$18.9k) vs SPY +1.69%; 7 of 8 green, TGT the only red (−$3.25). **DHR closed 228.89 (−3.02%), 4.3% above S2.** Unrealized +$451.99. Week (since Fri 11/20 close $99,499.14) **+0.66% vs SPY +5.53%** (D4 clear). Since inception +0.16% vs SPY −4.08%
- **Midday refresh (UTC):** 2026-11-30 17:42 (midday routine, 12:42 ET **Mon**; Alpaca clock open, closes 16:00). Equity $99,928.74 (day −$209.17 / −0.21% vs last_equity $100,137.91; D1 clear, cap −$2,002.76). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,761.91 (18.8% deployed). Drawdown −0.54% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position); LIN hwm 532.78→533.94 (stop 480.55), others unchanged. No fills since EOD 11/27. Nothing at S2/S3, no actions. All 8 names red on the day (WMT −2.97%, KO −1.43% the largest). **DHR 228.03 (−3.38%), 3.9% above S2; outside the ±3% band, so exit #5 not triggered.** KO +1.31% (inside band; day 30 is Wed 12/2). Unrealized +$225.83. SPY 732.86 (+0.55% IEX vs 728.86), QQQ +1.23% → ≈ −0.76% excess on the day
- **Premarket refresh (UTC):** 2026-11-30 11:08 (premarket routine, 06:08 ET **Mon**; Alpaca clock `is_open: false`, opens 09:30, closes 16:00). Pre-open equity $100,109.02 (last_equity $100,137.91; EOD logged $100,155.20). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,942.19 (18.9% deployed). Peak unchanged $100,475.28; drawdown −0.36% (D5 clear, trigger ≤ $90,427.75). No fills since EOD 11/27. 8/8 (C2 full), C1 resets 0/3 → nothing queued (no slot). All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Pre-open marks: DHR 228.89 (−3.02%, 4.3% above S2), KO 97.00 (+2.36%), NOC 560.00, CTAS 229.57, LIN 531.91, WMT 132.96, TGT 171.78, CL 99.16 (−0.14%); unrealized +$405.81. Not D3. Next D3: Fri 12/4 NFP, Wed 12/9 FOMC, Thu 12/10 CPI
- **Prior EOD (UTC):** 2026-11-26 21:16 (EOD routine, 16:16 ET **Thu, Thanksgiving, market closed**; Alpaca clock: next open Fri 11/27 09:30, early close 13:00). No session today. Equity $100,040.64 (= last_equity; day $0.00 / 0.00%) vs SPY 0.00% (no session) → 0.00% excess. Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,873.81 (18.9% deployed). Peak unchanged $100,475.28; drawdown −0.43% (D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled since EOD 11/25. 8/8 (C2 full), C1 3/3. All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Marks = 11/25 close (Alpaca re-mark: KO 97.59, CTAS 227.65, TGT 172.22, WMT 131.94); unrealized +$337.43. Week (since Fri 11/20 close $99,499.14) +0.54% vs SPY +3.77% (D4 clear). Since inception +0.04% vs SPY −5.68%
- **Premarket refresh (UTC):** 2026-11-27 11:08 (premarket routine, 06:08 ET **Fri, post-Thanksgiving half day**; Alpaca clock: opens 09:30, **early close 13:00**). Pre-open equity $100,030.36 (last_equity $100,040.64). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,863.53 (18.9% deployed). Peak unchanged $100,475.28; drawdown −0.44% (D5 clear, trigger ≤ $90,427.75). 8/8 (C2 full), C1 3/3 → nothing queued. All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged); no fills since EOD 11/25. Pre-open marks: DHR 227.95 (−3.42%, 3.9% above S2 219.49), KO 97.04, NOC 555.79, CTAS 227.87, LIN 526.26, WMT 131.64, TGT 172.68 (+4.73%), CL 99.21 (−0.09%); unrealized +$327.66. Not D3. Next D3: Fri 12/4 NFP, Wed 12/9 FOMC, Thu 12/10 CPI
- **Midday refresh (UTC):** 2026-11-27 17:42 (midday routine, 12:42 ET **Fri, post-Thanksgiving half day**; Alpaca clock: open, **early close 13:00**, next open Mon 11/30 09:30). Equity $100,134.58 (day +$93.94 / +0.09% vs last_equity $100,040.64; D1 clear, cap −$2,000.81). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,967.75 (18.9% deployed). Drawdown −0.34% from the $100,475.28 peak (no new peak; D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position); NOC hwm 558.83→562.89 (stop 506.60), LIN hwm 530.35→531.92 (stop 478.73). No fills since EOD 11/25. Nothing at S2/S3, no actions. **DHR 228.72 (−3.09%), 4.2% above S2 219.49.** Best TGT +4.48%. Unrealized +$431.38. SPY 726.26 (+1.33% IEX vs 716.735) → ≈ −1.24% excess on the day
- **Earlier EOD (UTC):** 2026-11-25 21:16 (EOD routine, 16:16 ET Wed; Alpaca clock confirms closed; Thu 11/26 Thanksgiving closed, next open Fri 11/27 09:30, early close 13:00). Close equity $100,045.98 (day +$10.91 / +0.01% vs last_equity $100,035.07) vs SPY −0.30% (718.91 → 716.735 IEX) / QQQ −0.66% (638.12 → 633.92) → **+0.31% excess**. Cash $81,166.84 = BP, multiplier 1 ✅; LMV $18,879.14 (18.9% deployed). Drawdown −0.43% from the $100,475.28 peak (no new peak; 15-min range $99,908.54–$100,119.44; D5 clear, trigger ≤ $90,427.75). D1 clear. 1 fill today: CL 25 @ 99.30 (open routine); no exits. **8/8 (C2 full), C1 3/3.** All 8 GTC 10% trails live (status `new`, qty = position); no hwm moved since midday. SPY gapped to 703.16 after GDP/PCE and closed 716.74, recovering most of the −2.2% gap; book roughly flat (+0.06% on ~$18.9k), TGT −$49.53 the drag, LIN +$31.12 the best. **DHR closed 227.35 (−3.67%), 3.6% above S2.** Week (since Fri 11/20 close $99,499.14) +0.55% vs SPY +3.77% (D4 clear). Since inception +0.05% vs SPY −5.68%
- **Premarket refresh (UTC):** 2026-11-26 11:08 (premarket routine, 06:08 ET **Thu, Thanksgiving, market closed**; Alpaca clock: next open Fri 11/27 09:30, close 13:00). Equity $100,040.64 (= last_equity; EOD logged $100,045.98). Cash $81,166.83 = BP, multiplier 1 ✅; LMV $18,873.81 (18.9% deployed). Drawdown −0.43% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8, C1 3/3 → nothing queued for Fri. All 8 GTC 10% trails live (status `new`); no hwm moved, no fills since EOD. Marks = 11/25 close: DHR 227.35 (−3.67%, 3.6% above S2), KO 97.59, NOC 555.79, CTAS 227.65, LIN 524.61, WMT 131.94, TGT 172.22, CL 99.66; unrealized +$337.43. Next D3: Fri 12/4 NFP
- **Midday refresh (UTC):** 2026-11-26 17:42 (midday routine, 12:42 ET **Thu, Thanksgiving, market closed**; Alpaca clock: next open Fri 11/27 09:30, early close 13:00). Equity $100,040.64 (= last_equity; day $0.00, D1 clear). Cash $81,166.83 = BP. Drawdown −0.43% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged); no fills since EOD 11/25. Marks = 11/25 close: worst DHR 227.35 (−3.67%, 3.6% above S2 219.49), best TGT 172.22 (+4.45%) — nothing at S2 (−7%) or S3 (+15%), no actions; unrealized +$337.43. No orders possible (market closed)
- **Earlier EOD (UTC):** 2026-11-24 21:16 (EOD routine, 16:16 ET Tue; Alpaca clock confirms closed, next open Wed 11/25 09:30). Close equity $100,027.20 (day +$282.85 / +0.28% vs last_equity $99,744.35) vs SPY −0.51% (722.56 → 718.91 IEX) / QQQ −2.01% (651.18 → 638.12) → **+0.79% excess**. Cash $83,649.34 = BP, multiplier 1 ✅; LMV $16,377.86 (16.4% deployed). Drawdown −0.45% from the $100,475.28 peak (no new peak; intraday high $100,095.67; D5 clear, trigger ≤ $90,427.75). D1 clear. No orders placed or filled today. 7/8; all 7 GTC 10% trails live (status `new`, qty = position); no hwm moved since midday. All 7 names up on the day except LIN (−$0.68). **DHR closed 229.09 (−2.93%), 4.4% above S2.** Week (since Fri 11/20 close $99,499.14) +0.53% vs SPY +4.09% (D4 clear). Back above $100k (since inception +0.03% vs SPY −5.39%)
- **Premarket refresh (UTC):** 2026-11-25 11:08 (premarket routine, 06:08 ET Wed; Alpaca clock confirms closed, opens 09:30). Pre-open equity $100,109.15 (last_equity $100,035.07; EOD logged $100,027.20). Cash $83,649.34 = BP, multiplier 1 ✅; LMV $16,459.81 (16.4% deployed). Drawdown −0.36% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 7/8; all 7 GTC 10% trails live (status `new`); no hwm moved, no fills since EOD. Wed 11/25 not D3 (GDP/PCE 08:30); C1 2/3, C2 7/8 → **CL queued half (25 sh)**, see research_log. Marks: DHR 229.09 (−2.93%, 4.4% above S2), KO 98.67, NOC 555.83, CTAS 226.29, LIN 517.20, WMT 133.03, TGT 176.51 (+7.05%); unrealized +$405.93
- **Open-routine refresh (UTC):** 2026-11-25 14:37 (open routine, 09:36 ET Wed; Alpaca clock confirms open). **1 entry: CL 25 @ 99.30** (OTO filled in 10s; static leg 90.65 cancelled, GTC 10% trail live 14:37:29, stop 89.42 / hwm 99.36). Post-trade equity $99,951.53 (day −$83.54 / −0.08% vs last_equity $100,035.07; D1 clear). Cash $81,166.84 = BP, multiplier 1 ✅; LMV $18,784.69 (18.8% deployed). Drawdown −0.52% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). **8/8 (C2 full), C1 3/3 (no more entries this week).** All 8 GTC 10% trails live (status `new`); WMT hwm 132.42→133.19 (stop 119.87). **SPY gapped −2.7% after GDP/PCE (703.16 open, 699.5 at 09:36 vs 718.91)**; book held near flat. Marks: DHR 224.46 (−4.89%, 2.2% above S2 219.49), KO 97.86, NOC 549.33, CTAS 225.65, LIN 515.65, WMT 132.56, TGT 173.16 (+5.02%), CL 99.35
- **Midday refresh (UTC):** 2026-11-25 17:42 (midday routine, 12:42 ET Wed; Alpaca clock confirms open, early-close Fri). Equity $100,116.83 (day +$81.76 / +0.08% vs last_equity $100,035.07; D1 clear, cap −$2,000.70). Cash $81,166.84 = BP, multiplier 1 ✅; LMV $18,949.99 (18.9% deployed). Drawdown −0.36% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 8/8; all 8 GTC 10% trails live (status `new`, qty = position); CL hwm 99.36→100.50 (stop 90.45), WMT hwm 133.19 (stop 119.87). No fills since open. Nothing at S2/S3, no actions. **DHR 228.73 (−3.08%), 4.2% above S2.** SPY 710.71 (−1.14% IEX vs 718.91), QQQ −2.19% → ≈ +1.22% excess. Open-routine commit 7b595d6 (CL) was on branch `claude/brave-shannon-w1wsku` only; midday fast-forwarded it onto main
- **Earlier EOD (UTC):** 2026-11-23 21:16 (EOD routine, 16:16 ET Mon; Alpaca clock confirms closed, next open Tue 11/24 09:30). Close equity $99,749.96 (day +$241.33 / +0.24% vs last_equity $99,508.63) vs SPY +4.62% (690.68 → 722.56 IEX) / QQQ +6.80% → **−4.37% excess**. Cash $83,649.35 = BP, multiplier 1 ✅; LMV $16,100.61 (16.1% deployed). Drawdown −0.72% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). D1 clear. Entries today: WMT 19 @ 127.46, TGT 13 @ 164.89 (open routine); no exits. 7/8; all 7 GTC 10% trails live (status `new`); WMT hwm 128.90→129.93 (stop 116.94), TGT hwm 168.45→169.89 (stop 152.90). **DHR closed 226.10 (−4.20%), 3.0% above S2.** Week (since Fri 11/20 close $99,499.14) +0.25% vs SPY +4.62% (D4 clear)
- **Premarket refresh (UTC):** 2026-11-24 11:09 (premarket routine, 06:09 ET Tue; Alpaca clock confirms closed, opens 09:30). Pre-open equity $99,810.08 (last_equity $99,744.35; EOD logged $99,749.96). Cash $83,649.34 = BP, multiplier 1 ✅; LMV $16,160.74 (16.2% deployed). Drawdown −0.66% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 7/8; all 7 GTC 10% trails live (status `new`); no hwm moved, no fills since EOD. Tue 11/24 not D3; C1 2/3, C2 7/8 → **nothing queued** (regime + no clean F+T candidate), see research_log. **DHR 225.66 pre-open (−4.38%), 2.8% above S2 219.49**
- **Open-routine refresh (UTC):** 2026-11-24 14:36 (open routine, 09:36 ET Tue; Alpaca clock confirms open). **No entries: nothing `decision: queued` by premarket** (C1 2/3, C2 7/8, not D3, no halt flags). Equity $99,935.32 (day +$190.97 / +0.19% vs last_equity $99,744.35; D1 clear). Cash $83,649.34 = BP, multiplier 1 ✅; LMV $16,285.98 (16.3% deployed). Drawdown −0.54% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 7/8; all 7 GTC 10% trails live (status `new`); TGT hwm 169.89→174.06 (stop 156.65), WMT hwm 129.93→131.11 (stop 118.00). Marks: DHR 230.44 (−2.36%, 5.0% above S2), KO 96.62, NOC 551.00, CTAS 224.53, LIN 514.31, WMT 131.03, TGT 172.99 (+4.91%); unrealized +$232.10
- **Midday refresh (UTC):** 2026-11-24 17:42 (midday routine, 12:42 ET Tue; Alpaca clock confirms open). Equity $100,101.21 (day +$356.86 / +0.36% vs last_equity $99,744.35; D1 clear, cap −$1,994.89). Cash $83,649.34 = BP, multiplier 1 ✅; LMV $16,451.87 (16.4% deployed). Drawdown −0.37% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 7/8; all 7 GTC 10% trails live (status `new`, qty matches position); TGT hwm 174.06→176.73 (stop 159.06), WMT hwm 131.11→132.42 (stop 119.18), NOC hwm 558.00→558.83 (stop 502.95). No fills since open. Nothing at S2/S3, no actions. **DHR 228.96 (−2.99%), 4.3% above S2.** SPY 719.68 (−0.40% IEX vs 722.56) → ≈ +0.76% excess
- **Prior premarket refresh (UTC):** 2026-11-23 11:08 (premarket routine, 06:08 ET Mon; Alpaca clock confirms closed, opens 09:30). Pre-open equity $99,573.83 (Alpaca last_equity $99,508.63, re-marked from the $99,499.14 EOD read). Cash $88,214.62 = BP, multiplier 1 ✅; LMV $11,359.21. Drawdown −0.90% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 5/8; all 5 GTC 10% trails live (status `new`); no hwm moved; no orders filled since EOD. Mon 11/23 not D3; C1 0/3, C2 5/8 → WMT/TJX queued half (TGT alternate), see research_log. **DHR 223.15 pre-open (−5.45%), 1.7% above S2**
- **Open-routine refresh (UTC):** 2026-11-23 14:39 (open routine, 09:36 ET Mon; Alpaca clock confirms open). **2 entries: WMT 19 @ 127.46, TGT 13 @ 164.89 (13/15 partial); TJX rejected (4EMA inverted).** Post-trade equity $99,588.59 (day +$79.96 / +0.08% vs last_equity $99,508.63; D1 clear). Cash $83,649.35 = BP, multiplier 1 ✅; LMV $15,939.24 (16.0% deployed). Drawdown −0.88% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 7/8; all 7 GTC 10% trails live (status `new`). C1 2/3 this week. DHR 225.76 at 09:36 (−4.35%), back above S2
- **Midday refresh (UTC):** 2026-11-23 17:42 (midday routine, 12:42 ET Mon; Alpaca clock confirms open). Equity $99,687.31 (day +$178.68 / +0.18% vs last_equity $99,508.63; D1 clear, cap −$1,990.17). Cash $83,649.35 = BP, multiplier 1 ✅; LMV $16,037.96. Drawdown −0.78% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 7/8; all 7 GTC 10% trails live (status `new`); WMT hwm 127.42→128.90, TGT hwm 165.00→168.45; no fills since open. Nothing at S2/S3, no actions. **DHR recovered to 226.30 (−4.11%), 3.1% above S2.** SPY 721.50 (+4.46% IEX vs 690.68) → ≈ −4.28% excess: broad rebound, 84% cash lags it
- **Prior midday refresh (UTC):** 2026-11-20 17:42 (midday routine, 12:42 ET Fri; Alpaca clock confirms open). Equity $99,632.20 (day +$25.44 / +0.03% vs last_equity $99,606.76; D1 clear, cap −$1,992.14). Cash $88,214.62 = BP, multiplier 1 ✅; LMV $11,417.58. Drawdown −0.84% from the $100,475.28 peak (D5 clear, trigger ≤ $90,427.75). 5/8; all 5 GTC 10% trails live (status `new`, no hwm moved); no orders placed or filled since EOD 11/19. Nothing at S2/S3, no actions. **DHR −5.88% (222.14), 1.2% above its S2 line 219.49, at its intraday low.** Open routine again placed no orders (TJX/WMT not bought) and pushed no commit. SPY 700.25 (−2.18% IEX) → ≈ +2.21% excess
- **Prior open-routine refresh (UTC):** 2026-11-18 14:35 (open routine, 09:35 ET Wed; Alpaca clock confirms open). Equity $99,953.26 (day −$96.23 / −0.10% vs last_equity $100,049.49; D1 clear). Cash $81,509.68 = BP, multiplier 1 ✅; LMV $18,443.58. Drawdown −0.52% from the $100,475.28 peak (D5 clear). 8/8; all 8 GTC 10% trails live (status `new`, no hwm moved); no orders filled. No entries: nothing queued, C2 full. Marks: DHR 228.63 (−3.13%), MRK 141.79 (−4.72%, S2 138.40 is 2.4% away), ELV 430.85 (+1.17%), KO 98.71, NOC 542.91, CTAS 221.79, LIN 511.27, MMM 179.40
- **Earlier refresh (UTC):** 2026-11-16 11:09 (premarket routine, 06:09 ET Mon). Pre-open equity $100,365.19 (last_equity $100,298.83). Cash $81,509.68 = BP, multiplier 1 ✅; LMV $18,855.51. Drawdown −0.08% from the $100,448.15 peak (D5 clear). 8/8; all 8 GTC 10% trails live; no orders filled since Fri EOD
- **Cash:** $83,009.94 at the 12/28 close (no fills); $83,009.95 at the 12/24 close (RTX buy); $85,315.33 at the 12/23 close (no fills); $87,692.32 at the 12/17 close (no fills); $87,692.43 at the 12/16 close (WMT + NOC exits); $83,279.32 at the 12/15 close (no fills); $83,279.38 at the 12/14 close (TGT exit); $81,166.83 at the 12/11 close (no fills); $81,166.83 at the 12/10 close (no fills); $81,166.83 at the 12/9 close (no fills); $81,166.83 at the 12/8 close (no fills); $81,166.83 at the 12/7 close (no fills); $81,166.83 at the 12/4 close (no fills); $81,166.83 at the 12/3 close (no fills); $81,166.83 at the 12/2 close (no fills); $81,166.83 at the 12/1 close (no fills); $81,166.83 at the 11/30 close (no fills); $81,166.83 at the 11/27 close (unchanged, no fills); $81,166.84 at the 11/25 close; $81,166.84 at 17:42 UTC 11/25 (midday), unchanged since the CL buy (14:37 UTC 11/25); $83,649.34 (Alpaca pre-open 11/25; 11/24 close; 17:42 UTC 11/24 midday; 14:36 UTC 11/24 open, unchanged from 11:09 UTC pre-open; 11/23 close $83,649.35; unchanged since the open fills; EOD 11/20 was $88,214.62)
- **Equity:** $99,564.22 at the 12/28 close; $99,509.18 at the 12/24 close; $99,407.42 at the 12/23 close; $99,270.03 at the 12/17 close; $99,127.85 at the 12/16 close; $99,129.75 pre-open 12/16 (Alpaca re-mark; last_equity $99,147.53); $99,192.37 at the 12/15 close (EOD read; Alpaca later re-marked to $99,147.53); $99,215.02 at 17:32 UTC 12/15 (midday); $99,416.04 at the 12/14 close; $99,546.99 pre-open 12/14 (Alpaca re-mark); $99,553.26 at the 12/11 close; $99,627.01 at 17:32 UTC 12/11 (midday); $99,561.00 pre-open 12/11 (Alpaca re-mark); $99,579.21 at the 12/10 close; $99,580.51 at 17:42 UTC 12/10 (midday); $99,915.06 at the 12/9 close; $99,884.46 at 17:42 UTC 12/9 (midday); $99,968.33 at the 12/8 close; $99,953.84 at 17:42 UTC 12/8 (midday); $99,999.30 at the 12/7 close; $100,031.39 at 17:42 UTC 12/7 (midday); $100,067.27 at the 12/4 close; $100,071.69 at 17:42 UTC 12/4 (midday); $99,940.34 at the 12/3 close (Alpaca re-marked last_equity to $99,917.71); $99,858.85 at 17:43 UTC 12/3 (midday); $99,839.33 pre-open 11:08 UTC 12/3; $99,905.67 at the 12/2 close; $99,719.67 at the 12/1 close; $99,923.82 at the 11/30 close; $100,155.20 at the 11/27 close; $100,134.58 at 17:42 UTC 11/27 (midday); $100,045.98 at the 11/25 close; $100,116.83 at 17:42 UTC 11/25 (midday); $99,951.53 at 14:37 UTC 11/25 (open, post-trade); $100,109.15 pre-open 11:08 UTC 11/25; $100,027.20 at the 11/24 close; $100,101.21 at 17:42 UTC 11/24 (midday); $99,935.32 at 14:36 UTC 11/24 (open); $99,810.08 pre-open 11:09 UTC 11/24; $99,749.96 at the 11/23 close; $99,687.31 at 17:42 UTC 11/23 (midday); $99,499.14 at the 11/20 close (11/19 close $99,612.15; 11/18 close $99,766.32; 11/17 $100,064.43; Fri 11/13 close $100,299.56)
- **Long market value:** $16,554.28 at the 12/28 close (16.6% deployed; 7 names); $16,499.23 at the 12/24 close (16.6% deployed; 7 names after RTX); $14,092.09 at the 12/23 close (14.2% deployed; 6 names); $13,983.89 at the 12/22 close (14.1% deployed; 6 names); $14,008.05 at the 12/21 close (14.1% deployed; 6 names after AVGO); $11,577.71 at the 12/17 close (11.7% deployed; 5 names); $11,435.42 at the 12/16 close (11.5% deployed; 5 names after WMT and NOC trail fills); $15,913.05 at the 12/15 close (16.0% deployed; 7 names); $16,136.66 at the 12/14 close (16.2% deployed; 7 names after TGT's trail fill); $18,386.43 at the 12/11 close (18.5% deployed); $18,412.38 at the 12/10 close (18.5% deployed); $18,748.23 at the 12/9 close (18.7% deployed); $18,801.50 at the 12/8 close (18.8% deployed); $18,832.47 at the 12/7 close (18.8% deployed); $18,900.44 at the 12/4 close (18.9% deployed); $18,773.51 at the 12/3 close (18.8% deployed); $18,738.84 at the 12/2 close (18.8% deployed); $18,552.84 at the 12/1 close (18.6% deployed); $18,756.99 at the 11/30 close (18.8% deployed); $18,988.37 at the 11/27 close (19.0% deployed; cash 81.0%); $18,879.14 at the 11/25 close (18.9% deployed; cash 81.1%); $18,949.99 at 17:42 UTC 11/25 (18.9% deployed; cash 81.1%); $16,377.86 at the 11/24 close (16.4% deployed; cash 83.6%); $16,100.61 at the 11/23 close (16.1% deployed; cash 83.9%); $16,037.96 at 17:42 UTC 11/23; $11,284.52 at the 11/20 close
- **Peak equity:** $100,475.28 (Alpaca `/account` read by the open routine at 09:35 ET Mon 11/16; the 15-min portfolio history tops out at $100,430.58 for the day, but the higher Alpaca reading is adopted because it is the conservative choice for D5). Prior peak $100,448.15 intraday 11/12; best close $100,356.36 on 11/11. Drawdown −0.91% at the 12/28 close; −0.96% at the 12/24 close; −1.06% at the 12/23 close; −1.17% at the 12/22 close (15-min range $99,251.79–$99,365.13, no new peak); −1.15% at the 12/21 close (15-min range $99,229.95–$99,327.73, no new peak); Drawdown −1.20% at the 12/17 close (15-min range $99,124.33–$99,250.88, no new peak); −1.34% at the 12/16 close (15-min range $99,007.86–$99,213.07, no new peak); −1.28% at the 12/15 close (15-min range $99,149.02–$99,401.96, no new peak); −1.05% at the 12/14 close (15-min range $99,397.51–$99,565.49, no new peak); −0.92% at the 12/11 close (unchanged peak; −0.89% at the 12/10 close) (15-min range $99,558.66–$99,660.69, no new peak); −0.56% at the 12/9 close (15-min range $99,795.14–$99,990.77); −0.50% at the 12/8 close (15-min range $99,935.44–$100,017.77, no new peak); −0.47% at the 12/7 close (15-min range $99,963.55–$100,229.60, no new peak); −0.41% at the 12/4 close (15-min range $100,009.66–$100,226.63, no new peak); −0.53% at the 12/3 close (15-min range $99,671.41–$99,937.55, no new peak); −0.63% pre-open 12/3; −0.57% at the 12/2 close (15-min range $99,731.44–$99,936.31, no new peak); −0.75% at the 12/1 close (15-min range $99,696.29–$99,900.68, no new peak); −0.55% at the 11/30 close (15-min range $99,901.89–$100,115.03, no new peak); −0.32% at the 11/27 close (11/27 15-min range $100,027.20–$100,149.25, no new peak); −0.43% at the 11/25 close (−0.45% at the 11/24 close; −0.72% at the 11/23 close; −0.97% at the 11/20 close). 11/25 15-min range $99,908.54–$100,119.44, no new peak. 11/24 15-min range $99,862.00–$100,095.67, no new peak (D5 trigger ≤ $90,427.75). 11/20 15-min range $99,513.94–$99,742.57, no new peak
- **Buying power:** $83,009.95 (= cash), multiplier 1× ✅ (RULES.md A4)

## Flags

- `halt_today: NO` (reset by EOD 2027-01-01, New Year's Day, no session, D1 clear. Prior: reset by EOD 2026-12-31; day −0.16%, D1 clear. Prior: midday 12/31: day −0.19%, D1 clear. reset by EOD 2026-12-30; day −0.16%, D1 clear. Prior: midday 12/30: day −0.11%, D1 clear. reset by EOD 2026-12-29; day −0.02%, D1 clear. Prior: midday 12/29: day −0.04%, D1 clear. reset by EOD 2026-12-28; day +0.05%, D1 clear. Prior: midday 12/28: day +0.06%, D1 clear. reset by EOD 2026-12-25, Christmas, no session, D1 clear. Prior: reset by EOD 2026-12-24; day +0.11%, D1 clear. Prior: reset by EOD 2026-12-23; day +0.10%, D1 clear; midday 12/24: day +0.12%, D1 clear)
- `halt_until_human: NO`
- `weekly_defensive: NO` (EOD 1/1 (New Year's Day, no session): unchanged; week of 12/28 closed −0.28% at the Thu 12/31 close. EOD 12/31 (Thu, last session of the week; Fri 1/1 holiday): week −0.28% vs Thu 12/24 close $99,509.18 > −5%, D4 clear; week of 1/4 measures vs the $99,235.17 Thu 12/31 close. EOD 12/30: WTD −0.12% vs Thu 12/24 close $99,509.18 > −5%, D4 clear. EOD 12/29: WTD +0.04% vs Thu 12/24 close $99,509.18 > −5%, D4 clear. EOD 12/28: WTD +0.05% vs Thu 12/24 close $99,509.18 > −5%, D4 clear. EOD 12/25 (Christmas, no session): unchanged; week of 12/21 closed +0.22% vs Fri 12/18 close at the Thu 12/24 close. EOD 12/24 (Thu, last session of the week; Fri 12/25 holiday): week +0.22% vs prior Fri close $99,286.45 > −5%; week of 12/28 measures vs the $99,509.18 Thu 12/24 close. EOD 12/23: WTD +0.12% vs prior Fri close $99,286.45 > −5%. EOD 12/22: WTD +0.01% vs prior Fri close $99,286.45 > −5%. EOD 12/21: WTD +0.04% vs prior Fri close $99,286.45 > −5%. EOD 12/18 (Fri, week closed): week −0.27% vs prior Fri close $99,553.26 > −5%; week of 12/21 measures vs the $99,286.45 Fri 12/18 close. EOD 12/17: WTD −0.28% vs prior Fri close $99,553.26 > −5%. EOD 12/16: WTD −0.43% vs prior Fri close $99,553.26 > −5%. EOD 12/15: WTD −0.36% vs prior Fri close $99,553.26 > −5%. EOD 12/14: WTD −0.14% vs prior Fri close $99,553.26 > −5%. Prior: EOD 12/11: week −0.51% vs prior Fri close $100,067.27 > −5%; week of 12/14 starts fresh vs the $99,553.26 Fri close)

## Open positions

| Ticker | Qty | Entry | Entry date | Cost | Stop (trail 10%) | Target (2R) | Risk $ at stop | Thesis |
|---|---|---|---|---|---|---|---|---|
| DHR | 10 | 236.01 | 2026-10-30 | 2,360.10 | 216.64 (hwm 240.71) | 283.21 | 194 | Q3 beat+raise, life-sciences recovery (half size, F+T) |
| KO | 26 | 94.76 | 2026-11-02 | 2,463.83 | 90.50 (hwm 100.56) | 113.72 | 140 | Q3 beat, comparable EPS growth guide raised ≥11% (half size, F+T) |
| CTAS | 11 | 222.48 | 2026-11-09 | 2,447.28 | 208.79 (hwm 231.99) | 266.98 | 151 | Q1 FY27 beat, FY27 guide raised; **Q2 FY27 beat + FY27 raised again 12/17** (rev $12.24–12.30B, adj EPS $5.55–5.61); FTC/UniFirst decision is a binary risk (half size, F+T) |
| LIN | 4 | 514.29 | 2026-11-09 | 2,057.16 | 480.55 (hwm 533.94) | 617.15 | 135 | Q3 adj EPS +9%, FY26 guide raised to $17.82–17.92; materials diversifier (half size, F+T) |
| CL | 25 | 99.30 | 2026-11-25 | 2,482.50 | 90.45 (hwm 100.50) | 119.16 | 221 | Q3 Base Business EPS +7%, FY26 EPS guide raised to +5–7%, GM guide raised; NA organic −1.6% the weak spot (half size, F+T) |
| AVGO | 6 | 396.16 | 2026-12-21 | 2,376.98 | 365.09 (hwm 405.65) | 475.40 | 186 | Q4 FY26 rev +97% beat, Q1 FY27 guide ≈ $38.7B (+100% y/y), AI semis $26.0B guide; semis/high-beta diversifier vs staples block. Risk noted 12/21: guaranteeing most of OpenAI's custom-chip deployment financing (vendor-financing/credit exposure) (half size, F+T) |
| RTX | 11 | 209.58 | 2026-12-24 | 2,305.38 | 191.97 (hwm 213.30) | 251.50 | 194 | Aerospace/defense, F+T (taken as fallback for GE slot after GE failed the volume gate); same theme as GE, so never hold both (half size, F+T) |

Open positions: **7/8 (C2 one slot open)** — **RTX 11 @ 209.58 opened 12/24 (open routine); C1 2/3 for week of 12/21.** — **AVGO 6 @ 396.16 opened 12/21 (open routine).** — **NOC (4 @ 535.04, −$20.09) stopped out on its 10% trail at 20:22:36 UTC 12/16 (stop 536.42, hwm 596.02 = +10.4%): the dead-zone case, round-tripped a +$224 open gain.** **WMT (19 @ 119.63, −$148.78) stopped out on its 10% trail at 14:35:40 UTC 12/16, 40 s after the open.** TGT (13 @ 162.50, −$31.02) stopped out on its 10% trail at 14:39 UTC 12/14, 4 min after the open routine checked. **New entries this week (C1): 1/3** (week of 12/21: AVGO Mon 12/21; week of 12/14 closed 0/3; week of 12/7 closed 0/3; prior week 11/30 also 0; last week's 3 were WMT, TGT on Mon 11/23 and CL on Wed 11/25). All 7 GTC 10% trailing stops verified live on Alpaca at 17:32 UTC 12/14 (midday; status `new`, qty = position, stops/hwm match the table) (S1/S4 ✅). MMM (14 @ 177.08, −$12.19) stopped out on its 10% trail at 17:06 UTC 11/19. ELV and MRK stopped out 11/18. "Risk $ at stop" = (entry − current trail) × qty.

### Premarket snapshot (2027-01-01 11:07 UTC, 06:07 ET, New Year's Day — market closed; marks = 12/31 official close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 236.33 | $2,363.30 | +$3.20 | +0.14% | 219.49 | 216.64 (240.71) | 63 |
| KO | 93.24 | $2,424.24 | −$39.59 | −1.61% | 88.13 | 90.50 (100.56) | 60 |
| CTAS | 225.65 | $2,482.15 | +$34.87 | +1.42% | 206.91 | 208.79 (231.99) | 53 |
| LIN | 499.12 | $1,996.48 | −$60.68 | −2.95% | 478.29 | 480.55 (533.94) | 53 |
| CL | 94.06 | $2,351.50 | −$131.00 | −5.28% | 92.35 | 90.45 (100.50) | 37 |
| AVGO | 386.85 | $2,321.10 | −$55.88 | −2.35% | 368.43 | 365.09 (405.65) | 11 |
| RTX | 207.66 | $2,284.26 | −$21.12 | −0.92% | 194.91 | 191.97 (213.30) | 8 |

Total unrealized −$270.20. Nothing at S2/S3. Closest: CL 1.9% above S2 (under its 50d 96.81, RSI 40.0, 20-bar low 92.92). Alpaca news since 12/31 11:00 UTC: only an S&P Global Energy report (SPGI, immaterial). No thesis-relevant news.

### EOD snapshot (2027-01-01, New Year's Day — no session; marks = 12/31 official close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | Day chg | Days held (sessions) | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 236.33 | $2,363.30 | +$3.20 | +0.14% | 0.00% | 42 | 219.49 | 216.64 (240.71) |
| KO | 93.24 | $2,424.24 | −$39.59 | −1.61% | 0.00% | 41 | 88.13 | 90.50 (100.56) |
| CTAS | 225.65 | $2,482.15 | +$34.87 | +1.43% | 0.00% | 36 | 206.91 | 208.79 (231.99) |
| LIN | 499.12 | $1,996.48 | −$60.68 | −2.95% | 0.00% | 36 | 478.29 | 480.55 (533.94) |
| CL | 94.06 | $2,351.50 | −$131.00 | −5.28% | 0.00% | 24 | 92.35 | 90.45 (100.50) |
| AVGO | 386.85 | $2,321.10 | −$55.88 | −2.35% | 0.00% | 7 | 368.43 | 365.09 (405.65) |
| RTX | 207.66 | $2,284.26 | −$21.12 | −0.92% | 0.00% | 4 | 194.91 | 191.97 (213.30) |

Total unrealized −$270.20. Session counts unchanged (no session).

### EOD snapshot (2026-12-31 close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | Day chg | Days held (sessions) | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 236.33 | $2,363.30 | +$3.20 | +0.14% | −0.38% | 42 | 219.49 | 216.64 (240.71) |
| KO | 93.24 | $2,424.24 | −$39.59 | −1.61% | −0.92% | 41 | 88.13 | 90.50 (100.56) |
| CTAS | 225.25 | $2,477.75 | +$30.47 | +1.25% | −1.62% | 36 | 206.91 | 208.79 (231.99) |
| LIN | 500.01 | $2,000.04 | −$57.12 | −2.78% | −1.24% | 36 | 478.29 | 480.55 (533.94) |
| CL | 94.06 | $2,351.50 | −$131.00 | −5.28% | −0.15% | 24 | 92.35 | 90.45 (100.50) |
| AVGO | 387.76 | $2,326.56 | −$50.42 | −2.12% | −1.51% | 7 | 368.43 | 365.09 (405.65) |
| RTX | 207.44 | $2,281.84 | −$23.54 | −1.02% | −0.89% | 4 | 194.91 | 191.97 (213.30) |

Total unrealized −$268.00. Worst CL −5.28% (1.9% above S2 92.35; held its 12/30 close while the tape fell); best CTAS +1.25% (gave back 1.6% on the day). Book −0.94% vs SPY −0.85%: third straight red day with the book tracking SPY ~1.0×.

### Midday snapshot (2026-12-31 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 235.40 | $2,354.00 | −$6.10 | −0.26% | 219.49 | 216.64 (240.71) |
| KO | 93.25 | $2,424.50 | −$39.33 | −1.60% | 88.13 | 90.50 (100.56) |
| CTAS | 225.66 | $2,482.26 | +$34.98 | +1.43% | 206.91 | 208.79 (231.99) |
| LIN | 499.845 | $1,999.38 | −$57.78 | −2.81% | 478.29 | 480.55 (533.94) |
| CL | 93.845 | $2,346.13 | −$136.38 | −5.49% | 92.35 | 90.45 (100.50) |
| AVGO | 386.68 | $2,320.08 | −$56.90 | −2.39% | 368.43 | 365.09 (405.65) |
| RTX | 206.25 | $2,268.75 | −$36.63 | −1.59% | 194.91 | 191.97 (213.30) |

Total unrealized −$298.14. Nothing at S2/S3. CL closest to S2 (1.6% above 92.35). Broad red tape; every name down on the day.

### EOD snapshot (2026-12-30 close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | Day chg | Days held (sessions) | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 237.23 | $2,372.30 | +$12.20 | +0.52% | −1.02% | 41 | 219.49 | 216.64 (240.71) |
| KO | 94.11 | $2,446.86 | −$16.97 | −0.69% | −0.62% | 40 | 88.13 | 90.50 (100.56) |
| CTAS | 228.95 | $2,518.45 | +$71.17 | +2.91% | −1.24% | 35 | 206.91 | 208.79 (231.99) |
| LIN | 506.27 | $2,025.08 | −$32.08 | −1.56% | −1.11% | 35 | 478.29 | 480.55 (533.94) |
| CL | 94.20 | $2,355.00 | −$127.50 | −5.14% | −1.67% | 23 | 92.35 | 90.45 (100.50) |
| AVGO | 393.20 | $2,359.20 | −$17.78 | −0.75% | −1.20% | 6 | 368.43 | 365.09 (405.65) |
| RTX | 209.30 | $2,302.30 | −$3.08 | −0.13% | +0.16% | 3 | 194.91 | 191.97 (213.30) |

Total unrealized −$114.04. Worst CL −5.14% (2.0% above S2 92.35; S2 fires on a close ≤ 92.35); best CTAS +2.91%. Book −0.96% vs SPY −0.90%: staples/materials gave no defense on a broad down day.

### Midday snapshot (2026-12-30 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 238.91 | $2,389.10 | +$29.00 | +1.23% | 219.49 | 216.64 (240.71) |
| KO | 94.16 | $2,448.16 | −$15.67 | −0.64% | 88.13 | 90.50 (100.56) |
| CTAS | 230.15 | $2,531.65 | +$84.37 | +3.45% | 206.91 | 208.79 (231.99) |
| LIN | 507.38 | $2,029.52 | −$27.64 | −1.34% | 478.29 | 480.55 (533.94) |
| CL | 94.61 | $2,365.25 | −$117.25 | −4.72% | 92.35 | 90.45 (100.50) |
| AVGO | 395.86 | $2,375.16 | −$1.82 | −0.08% | 368.43 | 365.09 (405.65) |
| RTX | 208.045 | $2,288.50 | −$16.89 | −0.73% | 194.91 | 191.97 (213.30) |

Total unrealized −$65.89. Nothing at S2/S3. CL closest to S2 (2.4% above 92.35).

### Premarket snapshot (2026-12-30 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 239.68 | $2,396.80 | +$36.70 | +1.55% | 219.49 | 216.38 (240.42) | 61 |
| KO | 94.42 | $2,454.92 | −$8.91 | −0.36% | 88.13 | 90.50 (100.56) | 58 |
| CTAS | 231.82 | $2,550.02 | +$102.74 | +4.20% | 206.91 | 208.79 (231.99) | 51 |
| LIN | 512.52 | $2,050.08 | −$7.08 | −0.34% | 478.29 | 480.55 (533.94) | 51 |
| CL | 95.68 | $2,392.00 | −$90.50 | −3.65% | 92.35 | 90.45 (100.50) | 35 |
| AVGO | 402.30 | $2,413.80 | +$36.82 | +1.55% | 368.43 | 365.09 (405.65) | 9 |
| RTX | 208.14 | $2,289.54 | −$15.84 | −0.69% | 194.91 | 191.97 (213.30) | 6 |

Total unrealized +$53.93. Nothing at S2/S3; closest to S2 is CL, 3.6% above. News: Argus raised CTAS PT to $255; Raytheon contract up to $137.4M (immaterial). No thesis breaks. Exit #5 (flat ±3%, 30+ days) still reads on DHR, KO, LIN; W52 proposed rule not adopted, so no action.

### EOD snapshot (2026-12-29 close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | Day chg | Days held (sessions) | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 239.68 | $2,396.80 | +$36.70 | +1.56% | +0.24% | 40 | 219.49 | 216.38 (240.42) |
| KO | 94.71 | $2,462.46 | −$1.37 | −0.06% | −0.16% | 39 | 88.13 | 90.50 (100.56) |
| CTAS | 231.82 | $2,550.02 | +$102.74 | +4.20% | +1.01% | 34 | 206.91 | 208.79 (231.99) |
| LIN | 511.96 | $2,047.84 | −$9.32 | −0.45% | +0.33% | 34 | 478.29 | 480.55 (533.94) |
| CL | 95.80 | $2,395.00 | −$87.50 | −3.52% | +0.08% | 22 | 92.35 | 90.45 (100.50) |
| AVGO | 397.86 | $2,387.16 | +$10.18 | +0.43% | −1.55% | 5 | 368.43 | 365.09 (405.65) |
| RTX | 208.96 | $2,298.56 | −$6.82 | −0.30% | −0.61% | 2 | 194.91 | 191.97 (213.30) |

Total unrealized +$44.61. Worst CL −3.52% (3.7% above S2 92.35); best CTAS +4.20% (new hwm 231.99, trail ratcheted). Nothing near S2/S3. AVGO gave back −1.55% with QQQ −0.58%.

### Midday snapshot (2026-12-29 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 239.31 | $2,393.05 | +$32.95 | +1.40% | 219.49 | 216.38 (240.42) | 60 |
| KO | 94.61 | $2,459.77 | −$4.06 | −0.16% | 88.13 | 90.50 (100.56) | 57 |
| CTAS | 230.27 | $2,532.97 | +$85.69 | +3.50% | 206.91 | 207.44 (230.49) | 50 |
| LIN | 510.96 | $2,043.82 | −$13.34 | −0.65% | 478.29 | 480.55 (533.94) | 50 |
| CL | 95.26 | $2,381.38 | −$101.13 | −4.07% | 92.35 | 90.45 (100.50) | 34 |
| AVGO | 401.16 | $2,406.96 | +$29.98 | +1.26% | 368.43 | 365.09 (405.65) | 8 |
| RTX | 209.00 | $2,299.00 | −$6.38 | −0.28% | 194.91 | 191.97 (213.30) | 5 |

Total unrealized +$23.71. **No S2 cuts, no S3 tightens** (worst CL −4.07%, 3.1% above S2 92.35 — new low for the position, drifting toward the cut; best CTAS +3.50%, far from +15%). All 7 GTC 10% trails live (status `new`, qty = position) — S1/S4 ✅. No orders placed.

### Premarket snapshot (2026-12-29 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 239.10 | $2,391.00 | +$30.90 | +1.31% | 219.49 | 216.38 (240.42) | 60 |
| KO | 94.82 | $2,465.32 | +$1.49 | +0.06% | 88.13 | 90.50 (100.56) | 57 |
| CTAS | 229.50 | $2,524.50 | +$77.22 | +3.16% | 206.91 | 207.44 (230.49) | 50 |
| LIN | 509.46 | $2,037.84 | −$19.32 | −0.94% | 478.29 | 480.55 (533.94) | 50 |
| CL | 95.72 | $2,393.00 | −$89.50 | −3.61% | 92.35 | 90.45 (100.50) | 34 |
| AVGO | 401.62 | $2,409.72 | +$32.74 | +1.38% | 368.43 | 364.16 (404.62) | 8 |
| RTX | 210.05 | $2,310.55 | +$5.17 | +0.22% | 194.91 | 191.97 (213.30) | 5 |

Total unrealized +$38.70. Nothing at S2/S3. Closest to S2: CL 3.6% above. AVGO overnight 405.78 (+0.41%): the export-controls bill became law without signature on 12/28, the overhang the 12/28 premarket flagged has resolved, and the stock closed +1.44% that day, so no thesis break (custom-ASIC demand is US hyperscaler-led). **DHR Q4 call confirmed Wed 1/27/2027 08:00 ET** (Alpaca news 12/28), so its pre-earnings blackout window starts ≈ 1/20. Exit #5 (flat ±3%, 30+ days) still reads on DHR (day 60), KO (day 57) and LIN (day 50). Under the W52 learning's proposed time+catalyst rule, KO and LIN qualify (no catalyst within 15 trading days); DHR is borderline (the 1/27 call is ≈ 19 trading days out, outside 15). Left to the midday/user.

### EOD snapshot (2026-12-28 close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | Day chg | Days held (sessions) | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 239.10 | $2,391.00 | +$30.90 | +1.31% | −0.16% | 39 | 219.49 | 216.38 (240.42) |
| KO | 94.92 | $2,468.01 | +$4.18 | +0.17% | +0.91% | 38 | 88.13 | 90.50 (100.56) |
| CTAS | 229.50 | $2,524.50 | +$77.22 | +3.16% | +0.52% | 33 | 206.91 | 207.44 (230.49) |
| LIN | 510.27 | $2,041.08 | −$16.08 | −0.78% | +0.40% | 33 | 478.29 | 480.55 (533.94) |
| CL | 95.72 | $2,393.00 | −$89.50 | −3.61% | −0.61% | 21 | 92.35 | 90.45 (100.50) |
| AVGO | 403.99 | $2,423.94 | +$46.96 | +1.98% | +1.41% | 4 | 368.43 | 364.16 (404.62) |
| RTX | 210.25 | $2,312.75 | +$7.37 | +0.32% | −0.53% | 1 | 194.91 | 191.97 (213.30) |

Total unrealized +$61.05. Worst CL −3.61% (3.5% above S2 92.35); best CTAS +3.16%. Nothing near S2/S3.

### Midday snapshot (2026-12-28 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 239.19 | $2,391.90 | +$31.80 | +1.35% | 219.49 | 216.38 (240.42) | 59 |
| KO | 95.13 | $2,473.38 | +$9.55 | +0.39% | 88.13 | 90.50 (100.56) | 56 |
| CTAS | 230.32 | $2,533.52 | +$86.24 | +3.52% | 206.91 | 207.42 (230.47) | 49 |
| LIN | 510.75 | $2,043.02 | −$14.14 | −0.69% | 478.29 | 480.55 (533.94) | 49 |
| CL | 96.58 | $2,414.62 | −$67.88 | −2.73% | 92.35 | 90.45 (100.50) | 33 |
| AVGO | 397.93 | $2,387.58 | +$10.60 | +0.45% | 368.43 | 361.06 (401.18) | 7 |
| RTX | 211.00 | $2,321.00 | +$15.62 | +0.68% | 194.91 | 191.97 (213.30) | 4 |

Total unrealized +$71.80. **No S2 cuts, no S3 tightens** (worst CL −2.73%, 4.6% above S2 92.35; best CTAS +3.52%, far from +15%). All 7 GTC 10% trails live (status `new`, qty = position; hwm/stops unchanged vs open) — S1/S4 ✅. AVGO recovered to +0.45% despite the export-bill overhang. No orders placed.

### Premarket snapshot (2026-12-28 11:07 UTC, 06:07 ET, Alpaca pre-open marks incl. overnight prints)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 239.36 | $2,393.60 | +$33.50 | +1.42% | 219.49 | 216.38 (240.42) | 59 |
| KO | 94.87 | $2,466.62 | +$2.79 | +0.11% | 88.13 | 90.50 (100.56) | 56 |
| CTAS | 229.88 | $2,528.68 | +$81.40 | +3.33% | 206.91 | 207.42 (230.47) | 49 |
| LIN | 510.98 | $2,043.92 | −$13.24 | −0.64% | 478.29 | 480.55 (533.94) | 49 |
| CL | 96.91 | $2,422.75 | −$59.75 | −2.41% | 92.35 | 90.45 (100.50) | 33 |
| AVGO | 394.75 | $2,368.50 | −$8.48 | −0.36% | 368.43 | 361.06 (401.18) | 7 |
| RTX | 213.05 | $2,343.55 | +$38.17 | +1.66% | 194.91 | 190.39 (211.54) | 4 |

Total unrealized +$74.39. Nothing at S2/S3. Closest to S2: CL 4.9% above; AVGO last overnight print 392.77 (−1.41% vs 12/24 close), 6.6% above S2. **Holding risk to watch at midday: AVGO** — Congress passed the Export Controls Modernization Act unanimously; Trump said 12/24 he will sign it (deadline ≈ 1/1) and China has threatened countermeasures. Exit #5 (flat ±3%, 30+ days) still reads on DHR, KO, LIN, CL — left to the midday/user per the W52 learning.

### EOD snapshot (2026-12-25, Christmas — no session; marks = 12/24 official close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | Day chg | Days held (sessions) | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 239.49 | $2,394.90 | +$34.80 | +1.47% | 0.00% | 38 | 219.49 | 216.38 (240.42) |
| KO | 94.07 | $2,445.82 | −$18.01 | −0.73% | 0.00% | 37 | 88.13 | 90.50 (100.56) |
| CTAS | 228.32 | $2,511.52 | +$64.24 | +2.63% | 0.00% | 32 | 206.91 | 207.42 (230.47) |
| LIN | 508.25 | $2,033.00 | −$24.16 | −1.17% | 0.00% | 32 | 478.29 | 480.55 (533.94) |
| CL | 96.31 | $2,407.75 | −$74.75 | −3.01% | 0.00% | 20 | 92.35 | 90.45 (100.50) |
| AVGO | 398.38 | $2,390.28 | +$13.30 | +0.56% | 0.00% | 3 | 368.43 | 361.06 (401.18) |
| RTX | 211.38 | $2,325.18 | +$19.80 | +0.86% | 0.00% | 0 | 194.91 | 190.39 (211.54) |

Total unrealized +$35.22. Session counts unchanged (no session).

### Premarket snapshot (2026-12-25 11:07 UTC, 06:07 ET, Christmas — market closed; marks = 12/24 official close)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 239.49 | $2,394.90 | +$34.80 | +1.47% | 219.49 | 216.38 (240.42) | 56 |
| KO | 94.07 | $2,445.82 | −$18.01 | −0.73% | 88.13 | 90.50 (100.56) | 53 |
| CTAS | 228.32 | $2,511.52 | +$64.24 | +2.63% | 206.91 | 207.42 (230.47) | 46 |
| LIN | 508.25 | $2,033.00 | −$24.16 | −1.17% | 478.29 | 480.55 (533.94) | 46 |
| CL | 96.31 | $2,407.75 | −$74.75 | −3.01% | 92.35 | 90.45 (100.50) | 30 |
| AVGO | 398.38 | $2,390.28 | +$13.30 | +0.56% | 368.43 | 361.06 (401.18) | 4 |
| RTX | 211.38 | $2,325.18 | +$19.80 | +0.86% | 194.91 | 190.39 (211.54) | 1 |

Total unrealized +$35.22. Nothing at S2/S3. Closest: CL 3.6% above S2; KO 3.8% above its trail. News since EOD: AVGO named a JPMorgan top semis pick for 2027 (12/24) and routine insider Form 4 sales (12/25); KO, a Tanzania watershed grant. No thesis-relevant news.

### EOD snapshot (2026-12-24 close, half day)

| Ticker | Close (Alpaca mark) | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 239.49 | $2,394.90 | +$34.80 | +1.47% | +1.20% | 38 | 219.49 | 216.38 (240.42) |
| KO | 94.07 | $2,445.82 | −$18.01 | −0.73% | +0.51% | 37 | 88.13 | 90.50 (100.56) |
| CTAS | 228.38 | $2,512.18 | +$64.90 | +2.65% | +1.45% | 32 | 206.91 | 207.42 (230.47) |
| LIN | 509.35 | $2,037.40 | −$19.76 | −0.96% | +0.92% | 32 | 478.29 | 480.55 (533.94) |
| CL | 96.31 | $2,407.75 | −$74.75 | −3.01% | +0.52% | 20 | 92.35 | 90.45 (100.50) |
| AVGO | 396.00 | $2,376.00 | −$0.98 | −0.04% | −0.91% | 3 | 368.43 | 361.06 (401.18) |
| RTX | 211.38 | $2,325.18 | +$19.80 | +0.86% | +0.86% vs fill | 0 | 194.91 | 190.39 (211.54) |

Total unrealized +$26.00. Market value $16,499.23 (16.6%); cash 83.4%. Day: account +$105.84 (+0.11%) vs SPY +0.76% / QQQ +0.53% → **−0.66% excess**. 1 fill (RTX open). Nothing at S2/S3. Closest: CL 3.6% above S2; KO 3.8% above its trail (90.50). 6/7 names green on the day (AVGO −0.91% the exception). Day chg vs Alpaca `lastday_price` (RTX vs its 209.58 fill); days held = trading days.

### Midday snapshot (2026-12-24 17:32 UTC, 12:32 ET, Alpaca marks — half day)

| Ticker | Mark | Value | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 239.405 | $2,394.05 | +$33.95 | +1.44% | +1.17% | 219.49 | 216.38 (240.42) |
| KO | 94.03 | $2,444.78 | −$19.05 | −0.77% | +0.47% | 88.13 | 90.50 (100.56) |
| CTAS | 227.93 | $2,507.23 | +$59.95 | +2.45% | +1.25% | 206.91 | 207.42 (230.47) |
| LIN | 508.20 | $2,032.80 | −$24.36 | −1.18% | +0.69% | 478.29 | 480.55 (533.94) |
| CL | 96.295 | $2,407.38 | −$75.13 | −3.03% | +0.51% | 92.35 | 90.45 (100.50) |
| AVGO | 399.91 | $2,399.46 | +$22.48 | +0.95% | +0.07% | 368.43 | 361.06 (401.18) |
| RTX | 211.165 | $2,322.82 | +$17.44 | +0.76% | +0.85% vs fill | 194.91 | 190.22 (211.35) |

Total unrealized +$15.28. 7/7 names at or above yesterday's close; nothing at S2 (≤ −7%) or S3 (≥ +15%). Closest to S2: CL 3.6% above 92.35. AVGO and RTX set new hwms (trails ratcheted to 361.06 / 190.22). Day chg vs Alpaca `lastday_price` (RTX vs its 209.58 fill).

### Premarket snapshot (2026-12-24 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 235.00 | $2,350.00 | −$10.10 | −0.43% | 219.49 | 216.38 (240.42) | 55 |
| KO | 93.75 | $2,437.50 | −$26.33 | −1.07% | 88.13 | 90.50 (100.56) | 52 |
| CTAS | 225.12 | $2,476.32 | +$29.04 | +1.19% | 206.91 | 207.42 (230.47) | 45 |
| LIN | 503.65 | $2,014.60 | −$42.56 | −2.07% | 478.29 | 480.55 (533.94) | 45 |
| CL | 95.81 | $2,395.25 | −$87.25 | −3.52% | 92.35 | 90.45 (100.50) | 29 |
| AVGO | 399.76 | $2,398.56 | +$21.58 | +0.91% | 368.43 | 360.61 (400.68) | 3 |

Total unrealized −$115.62. Nothing at S2/S3. Closest: CL 3.6% above S2; KO 3.5% above its trail. Overnight-feed prints (≈ 08:57 UTC): SPY 736.06 (+0.2%), QQQ 678.72 (+0.2%), SMH 450.84, AVGO 399.30, KO 93.85. Quiet. CL: UBS named it a 2027 top pick (sentiment). Marks are Alpaca's pre-open `current_price`; the open will re-price them.

### EOD snapshot (2026-12-23 close)

| Ticker | Close (Alpaca mark) | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 236.64 | $2,366.40 | +$6.30 | +0.27% | −0.33% | 37 | 219.49 | 216.38 (240.42) |
| KO | 93.59 | $2,433.34 | −$30.49 | −1.24% | +0.33% | 36 | 88.13 | 90.50 (100.56) |
| CTAS | 225.12 | $2,476.32 | +$29.04 | +1.19% | +0.37% | 31 | 206.91 | 207.42 (230.47) |
| LIN | 504.70 | $2,018.80 | −$38.36 | −1.86% | +0.43% | 31 | 478.29 | 480.55 (533.94) |
| CL | 95.81 | $2,395.25 | −$87.25 | −3.52% | +0.74% | 19 | 92.35 | 90.45 (100.50) |
| AVGO | 400.33 | $2,401.98 | +$25.00 | +1.05% | +2.93% | 2 | 368.43 | 360.61 (400.68) |

Total unrealized −$95.76. Market value $14,092.09 (14.2%); cash 85.8%. Day: account +$103.58 (+0.10%) vs SPY +0.80% / QQQ +1.20% → **−0.70% excess**. No fills. Nothing at S2/S3. Closest: CL 3.6% above S2; KO 3.3% above its trail (90.50). AVGO rebounded +2.93% after the MATCH Act dip and set a new hwm. Day chg vs Alpaca `lastday_price`; days held = trading days.

### Midday snapshot (2026-12-23 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 236.86 | $2,368.63 | +$8.53 | +0.36% | 219.49 | 216.38 (240.42) | 54 |
| KO | 93.76 | $2,437.63 | −$26.20 | −1.06% | 88.13 | 90.50 (100.56) | 51 |
| CTAS | 225.76 | $2,483.36 | +$36.08 | +1.47% | 206.91 | 207.42 (230.47) | 44 |
| LIN | 504.81 | $2,019.22 | −$37.94 | −1.84% | 478.29 | 480.55 (533.94) | 44 |
| CL | 96.08 | $2,402.00 | −$80.50 | −3.24% | 92.35 | 90.45 (100.50) | 28 |
| AVGO | 395.45 | $2,372.67 | −$4.31 | −0.18% | 368.43 | 360.00 (400.00) | 2 |

Total unrealized −$104.34. Nothing at S2/S3. Closest: CL 4.0% above S2; KO 3.5% above its trail.

### Premarket snapshot (2026-12-23 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 239.00 | $2,390.00 | +$29.90 | +1.27% | 219.49 | 216.38 (240.42) | 54 |
| KO | 93.47 | $2,430.22 | −$33.61 | −1.36% | 88.13 | 90.50 (100.56) | 51 |
| CTAS | 224.22 | $2,466.42 | +$19.14 | +0.78% | 206.91 | 207.42 (230.47) | 44 |
| LIN | 502.54 | $2,010.16 | −$47.00 | −2.29% | 478.29 | 480.55 (533.94) | 44 |
| CL | 95.11 | $2,377.75 | −$104.75 | −4.22% | 92.35 | 90.45 (100.50) | 28 |
| AVGO | 388.00 | $2,328.00 | −$48.98 | −2.06% | 368.43 | 360.00 (400.00) | 2 |

Total unrealized −$185.30. Nothing at S2/S3. Closest: CL 3.0% above S2; KO 3.3% above its trail. Overnight-feed prints (≈ 08:50 UTC): AVGO 385.00 (−1.0% vs close), KO 93.43, LIN 502.67, MU 771.99, SMH 440.13, SPY 729.53 (+0.1%), QQQ 668.74 (−0.1%) — quiet; no MATCH Act follow-through. Marks are Alpaca's pre-open `current_price`; the open will re-price them.

### Midday snapshot (2026-12-22 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 237.03 | $2,370.30 | +$10.20 | +0.43% | 219.49 | 216.38 (240.42) | 53 |
| KO | 93.155 | $2,422.03 | −$41.80 | −1.70% | 88.13 | 90.50 (100.56) | 50 |
| CTAS | 224.61 | $2,470.71 | +$23.43 | +0.96% | 206.91 | 207.42 (230.47) | 43 |
| LIN | 501.58 | $2,006.32 | −$50.84 | −2.47% | 478.29 | 480.55 (533.94) | 43 |
| CL | 95.83 | $2,395.75 | −$86.75 | −3.49% | 92.35 | 90.45 (100.50) | 27 |
| AVGO | 383.64 | $2,301.84 | −$75.14 | −3.16% | 368.43 | 360.00 (400.00) | 1 |

Total unrealized −$220.90. Nothing at S2/S3. Closest to S2: AVGO 4.1% above (368.43), CL 3.6% above (92.35).

### Premarket snapshot (2026-12-22 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 240.15 | $2,401.50 | +$41.40 | +1.75% | 219.49 | 215.50 (239.44) | 53 |
| KO | 94.00 | $2,444.00 | −$19.83 | −0.81% | 88.13 | 90.50 (100.56) | 50 |
| CTAS | 226.00 | $2,486.00 | +$38.72 | +1.58% | 206.91 | 207.42 (230.47) | 43 |
| LIN | 502.56 | $2,010.24 | −$46.92 | −2.28% | 478.29 | 480.55 (533.94) | 43 |
| CL | 94.79 | $2,369.75 | −$112.75 | −4.54% | 92.35 | 90.45 (100.50) | 27 |
| AVGO | 384.50 | $2,307.00 | −$69.98 | −2.94% | 368.43 | 360.00 (400.00) | 1 |

Total unrealized −$169.36. Nothing at S2/S3. Closest: CL 2.6% above S2; AVGO 4.2% above S2 on the MATCH Act semis gap (overnight print 386.49). Marks are Alpaca's pre-open `current_price`; the open will re-price them.

### EOD snapshot (2026-12-22 close)

| Ticker | Close (Alpaca mark) | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 237.43 | $2,374.30 | +$14.20 | +0.60% | −0.45% | 36 | 219.49 | 216.38 (240.42) |
| KO | 93.09 | $2,420.34 | −$43.49 | −1.77% | +0.33% | 35 | 88.13 | 90.50 (100.56) |
| CTAS | 224.30 | $2,467.30 | +$20.02 | +0.82% | +0.56% | 30 | 206.91 | 207.42 (230.47) |
| LIN | 502.55 | $2,010.20 | −$46.96 | −2.28% | +0.41% | 30 | 478.29 | 480.55 (533.94) |
| CL | 95.11 | $2,377.75 | −$104.75 | −4.22% | +0.61% | 18 | 92.35 | 90.45 (100.50) |
| AVGO | 389.00 | $2,334.00 | −$42.98 | −1.81% | −2.70% | 1 | 368.43 | 360.00 (400.00) |

Total unrealized −$203.96. Market value $13,983.89 (14.1%); cash 85.9%. Day: account −$31.04 (−0.03%) vs SPY −0.40% / QQQ −1.30% → **+0.37% excess**. No fills. Nothing at S2/S3. Closest: CL 3.0% above S2; KO 2.9% above its trail (90.50). AVGO −2.70% on MATCH Act sector beta, 5.6% above S2. Day chg vs Alpaca `lastday_price`; days held = trading days.

### EOD snapshot (2026-12-21 close)

| Ticker | Close (Alpaca mark) | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 238.50 | $2,385.00 | +$24.90 | +1.06% | +2.29% | 35 | 219.49 | 215.50 (239.44) |
| KO | 92.79 | $2,412.54 | −$51.29 | −2.08% | −0.63% | 34 | 88.13 | 90.50 (100.56) |
| CTAS | 223.06 | $2,453.66 | +$6.38 | +0.26% | −0.64% | 29 | 206.91 | 207.42 (230.47) |
| LIN | 500.50 | $2,002.00 | −$55.16 | −2.68% | +1.29% | 29 | 478.29 | 480.55 (533.94) |
| CL | 94.53 | $2,363.25 | −$119.25 | −4.80% | −0.70% | 17 | 92.35 | 90.45 (100.50) |
| AVGO | 398.60 | $2,391.60 | +$14.62 | +0.62% | +0.62% vs fill (+1.93% vs Fri) | 0 | 368.43 | 360.00 (400.00) |

Total unrealized −$179.80. Market value $14,008.05 (14.1%); cash 85.9%. Day: account +$45.50 (+0.05%) vs SPY +0.58% / QQQ +0.03% → **−0.54% excess**. No fills after the AVGO entry. Nothing at S2/S3. Closest: CL 2.4% above S2; LIN 4.2% above its trail. Day chg vs Alpaca `lastday_price`; days held = trading days.

### Midday snapshot (2026-12-21 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 237.43 | $2,374.30 | +$14.20 | +0.60% | 219.49 | 215.50 (239.44) | 52 |
| KO | 92.695 | $2,410.07 | −$53.76 | −2.18% | 88.13 | 90.50 (100.56) | 49 |
| CTAS | 223.26 | $2,455.86 | +$8.58 | +0.35% | 206.91 | 207.42 (230.47) | 42 |
| LIN | 496.89 | $1,987.56 | −$69.60 | −3.38% | 478.29 | 480.55 (533.94) | 42 |
| CL | 94.22 | $2,355.50 | −$127.00 | −5.12% | 92.35 | 90.45 (100.50) | 26 |
| AVGO | 391.445 | $2,348.67 | −$28.31 | −1.19% | 368.43 | 359.10 (399.00) | 0 |

Total unrealized −$255.89. Nothing at S2/S3. Closest: CL 2.0% above S2; LIN 3.4% above its trail.

### Premarket snapshot (2026-12-21 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Mark | Value | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|---|
| DHR | 235.69 | $2,356.90 | −$3.20 | −0.14% | 219.49 | 214.61 (238.45) | 52 |
| KO | 93.11 | $2,420.86 | −$42.97 | −1.74% | 88.13 | 90.50 (100.56) | 49 |
| CTAS | 223.50 | $2,458.50 | +$11.22 | +0.46% | 206.91 | 207.42 (230.47) | 42 |
| LIN | 493.60 | $1,974.40 | −$82.76 | −4.02% | 478.29 | 480.55 (533.94) | 42 |
| CL | 95.20 | $2,380.00 | −$102.50 | −4.13% | 92.35 | 90.45 (100.50) | 26 |

Total unrealized −$220.21. Nothing at S2/S3. Closest: LIN 2.7% above its trail; CL 3.1% above S2. Marks are thin pre-open prints (CL unchanged from Fri close).

### EOD snapshot (2026-12-18 close)

| Ticker | Close (Alpaca mark) | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 233.17 | $2,331.70 | −$28.40 | −1.20% | −0.42% | 34 | 219.49 | 214.61 (238.45) |
| KO | 93.48 | $2,430.48 | −$33.35 | −1.35% | +0.74% | 33 | 88.13 | 90.50 (100.56) |
| CTAS | 224.49 | $2,469.39 | +$22.11 | +0.90% | −0.40% | 28 | 206.91 | 207.42 (230.47) |
| LIN | 495.64 | $1,982.56 | −$74.60 | −3.63% | +0.69% | 28 | 478.29 | 480.55 (533.94) |
| CL | 95.20 | $2,380.00 | −$102.50 | −4.13% | +1.01% | 16 | 92.35 | 90.45 (100.50) |

Total unrealized −$216.74. Market value $11,594.13 (11.7%); cash 88.3%. Day: account +$35.49 (+0.04%) vs SPY +1.15% / QQQ +1.54% → **−1.11% excess**. No fills. Nothing at S2/S3. SIP closes: DHR 233.17, KO 93.38, CTAS 224.49, LIN 494.15, CL 95.20. Closest: CL 3.1% above S2; LIN 3.1% above its trail. Day chg vs Alpaca `lastday_price`; days held = trading days.

### Midday snapshot (2026-12-18 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Price | Value | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 235.14 | $2,351.40 | −$8.70 | −0.37% | +0.42% | 219.49 | 214.61 (238.45) |
| KO | 93.85 | $2,440.10 | −$23.73 | −0.96% | +1.14% | 88.13 | 90.50 (100.56) |
| CTAS | 226.83 | $2,495.13 | +$47.85 | +1.96% | +0.64% | 206.91 | 207.42 (230.47) |
| LIN | 496.08 | $1,984.32 | −$72.84 | −3.54% | +0.78% | 478.29 | 480.55 (533.94) |
| CL | 95.37 | $2,384.25 | −$98.25 | −3.96% | +1.19% | 92.35 | 90.45 (100.50) |

Total unrealized −$155.67. All five green on the day. Nothing at S2/S3; no stop changes. Closest: LIN 3.2% above its trail; CL 3.3% above S2. Day chg vs Alpaca `lastday_price`.

### Premarket snapshot (2026-12-18 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Mark | Unrealized P&L | % from entry | S2 (−7%) | Trail stop (hwm) | Cal. days held |
|---|---|---|---|---|---|---|
| DHR | 234.16 | −$18.50 | −0.78% | 219.49 | 214.61 (238.45) | 49 |
| KO | 93.44 | −$34.39 | −1.40% | 88.13 | 90.50 (100.56) | 46 |
| CTAS | 226.05 | +$39.27 | +1.61% | 206.91 | 207.42 (230.47) | 39 |
| LIN | 493.61 | −$82.72 | −4.02% | 478.29 | 480.55 (533.94) | 39 |
| CL | 94.45 | −$121.25 | −4.88% | 92.35 | 90.45 (100.50) | 23 |

Total unrealized −$217.59. LMV $11,593.28 (11.7%). Nothing at S2/S3. Closest: CL 2.3% above S2; LIN 2.7% above its trail. Exit #5 band (±3%, 30+ cal days): DHR, KO, CTAS inside; LIN outside (unowned rule, user decision pending; not applied).

### EOD snapshot (2026-12-17 close)

| Ticker | Close (Alpaca mark) | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 234.16 | $2,341.60 | −$18.50 | −0.78% | +1.26% | 33 | 219.49 | 214.61 (238.45) |
| KO | 93.11 | $2,420.86 | −$42.97 | −1.74% | −0.03% | 32 | 88.13 | 90.50 (100.56) |
| CTAS | 225.16 | $2,476.76 | +$29.48 | +1.20% | +3.48% | 27 | 206.91 | 207.42 (230.47) |
| LIN | 495.56 | $1,982.24 | −$74.92 | −3.64% | +1.57% | 27 | 478.29 | 480.55 (533.94) |
| CL | 94.25 | $2,356.25 | −$126.25 | −5.09% | 0.00% | 15 | 92.35 | 90.45 (100.50) |

Total unrealized −$233.16. Market value $11,577.71 (11.7%); cash 88.3%. Day: account +$142.29 (+0.14%) vs SPY +3.30% / QQQ +4.46% → **−3.16% excess**. Held five +$142 (CTAS +$83, DHR +$29, LIN +$31; KO/CL flat). No fills. Nothing at S2/S3. SIP closes: DHR 234.16, KO 92.79, CTAS 225.39, LIN 492.35, CL 94.25 (LIN/KO marks differ from SIP; expect a small re-mark). **Watch: CL 2.1% above S2 (intraday low 0.6% above); LIN 3.1% above its trail.** Day chg vs Alpaca `lastday_price`; days held = trading days.

### Midday snapshot (2026-12-17 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Price | Value | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 231.78 | $2,317.80 | −$42.30 | −1.79% | +0.23% | 219.49 | 214.61 (238.45) |
| KO | 92.83 | $2,413.58 | −$50.25 | −2.04% | −0.33% | 88.13 | 90.50 (100.56) |
| CTAS | 223.57 | $2,459.27 | +$11.99 | +0.49% | +2.75% | 206.91 | 207.42 (230.47) |
| LIN | 491.165 | $1,964.66 | −$92.50 | −4.50% | +0.67% | 478.29 | 480.55 (533.94) |
| CL | 93.99 | $2,349.75 | −$132.75 | −5.35% | −0.28% | 92.35 | 90.45 (100.50) |

Total unrealized −$305.81. Nothing at S2/S3; no stop changes. **Watch: CL 1.8% above S2; LIN 2.2% above its trail. Defensive sleeve lagging a +2.9% SPY day (staples KO/CL red).** Day chg vs Alpaca `lastday_price`.

### EOD snapshot (2026-12-16 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 231.24 | $2,312.40 | −$47.70 | −2.02% | +4.19% | 32 | 219.49 | 214.61 (238.45) |
| KO | 93.14 | $2,421.64 | −$42.19 | −1.71% | −0.20% | 31 | 88.13 | 90.50 (100.56) |
| CTAS | 217.59 | $2,393.49 | −$53.79 | −2.20% | +0.49% | 26 | 206.91 | 207.42 (230.47) |
| LIN | 487.91 | $1,951.64 | −$105.52 | −5.13% | +0.01% | 26 | 478.29 | 480.55 (533.94) |
| CL | 94.25 | $2,356.25 | −$126.25 | −5.09% | −0.52% | 14 | 92.35 | 90.45 (100.50) |

Total unrealized −$375.45. Market value $11,435.42 (11.5%); cash 88.5%. Day: account −$19.68 (−0.02%) vs SPY +1.10% / QQQ +2.02% → **−1.12% excess**. Held five +$87.43 (DHR +$93.10); exits vs Tue close −$107.35 (NOC −$93.48 on its −4.2% slide into the trail, WMT −$13.87). Realized today −$168.87 (WMT −$148.78, NOC −$20.09). Nothing at S2/S3. **Watch: CTAS reports Thu 12/17 BMO; LIN 1.5% above its trail; CL 2.1% above S2.** Day chg vs Alpaca `lastday_price`; days held = trading days.

### Midday snapshot (2026-12-16 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Price | Value | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 228.71 | $2,287.10 | −$73.00 | −3.09% | +3.06% | 219.49 | 214.61 (238.45) |
| KO | 93.375 | $2,427.75 | −$36.08 | −1.46% | +0.05% | 88.13 | 90.50 (100.56) |
| NOC | 543.91 | $2,175.64 | +$15.40 | +0.71% | −2.60% | 502.26 | 536.42 (596.02) |
| CTAS | 217.93 | $2,397.23 | −$50.05 | −2.04% | +0.65% | 206.91 | 207.42 (230.47) |
| LIN | 492.31 | $1,969.24 | −$87.92 | −4.27% | +0.91% | 478.29 | 480.55 (533.94) |
| CL | 95.115 | $2,377.88 | −$104.63 | −4.21% | +0.40% | 92.35 | 90.45 (100.50) |

Total unrealized −$336.28 (6 names; WMT exited on its trail at the open, −$148.78 realized). Nothing at S2/S3. **Watch: NOC 1.4% above its trail; LIN 2.4% above its trail; CL 3.0% above S2. CTAS reports Thu 12/17 BMO.** Exit #5 band (±3%, 30+ cal. days, unowned): KO day 44 (−1.46%), CTAS day 37 (−2.04%), NOC day 42 (+0.71%) inside; DHR day 47 (−3.09%) just outside. Not applied (consistent strict reading, user decision pending). Day chg vs Alpaca `lastday_price`.

### Premarket snapshot (2026-12-16 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Pre-open | Value | Unrealized P&L | % from entry | vs Tue close (SIP) | Cal. days held | S2 (−7%) | Alpaca trail stop (hwm) | 50d (12/15 close, IEX) | RSI14 | 4EMA stack |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DHR | 221.93 | $2,219.30 | −$140.80 | −5.97% | 0.00% (221.93) | 47 | 219.49 | 214.61 (238.45) | 228.19 (−2.7%, below) | 42.6 | mixed |
| KO | 93.01 | $2,418.26 | −$45.57 | −1.85% | −0.34% (93.33) | 44 | 88.13 | 90.50 (100.56) | 94.40 (−1.1%, below) | 41.1 | mixed |
| NOC | 556.19 | $2,224.76 | +$64.52 | +2.99% | −0.40% (558.41) | 42 | 502.26 | 536.42 (596.02) | 541.55 (+3.1%) | 49.8 | ✅ |
| CTAS | 216.75 | $2,384.25 | −$63.03 | −2.58% | +0.10% (216.53) | 37 | 206.91 | 207.42 (230.47) | 219.25 (−1.2%, below) | 42.9 | mixed |
| LIN | 489.54 | $1,958.16 | −$99.00 | −4.81% | +0.34% (487.88) | 37 | 478.29 | 480.55 (533.94) | 510.61 (−4.4%, below) | 32.2 | mixed |
| WMT | 120.30 | $2,285.70 | −$136.03 | −5.62% | −0.05% (120.36) | 23 | 118.54 | 119.87 (133.19) | 123.02 (−2.2%, below) | 35.6 | mixed |
| CL | 94.40 | $2,360.00 | −$122.50 | −4.94% | −0.36% (94.74) | 21 | 92.35 | 90.45 (100.50) | 95.86 (−1.2%, below) | 40.0 | mixed |

Unrealized −$542.41 (pre-open). Technicals from Alpaca IEX daily bars through Tue 12/15. **Data correction:** LIN's 12/15 SIP close was **487.88 (−2.56%)**, not 497.30 (−0.68%) as the EOD logged; the EOD sleeve was overstated by ≈ $38 (account equity unaffected). Nothing at S2/S3. **Watch: WMT 0.4% above its 119.87 trail (likely fill if it opens weak); DHR 1.1% above S2; LIN 1.9% above its trail and 2.3% above S2, RSI 32.2; CL 2.2% above S2.** Six of seven holdings are now under their 50d (only NOC above). NOC trail still 0.7% under entry (dead zone). **CTAS reports Thu 12/17 BMO.** Exit #5 band (±3%, 30+ cal. days, unowned): KO day 44 (−1.85%), CTAS day 37 (−2.58%), NOC day 42 (+2.99%, on the edge); not applied.

### EOD snapshot (2026-12-15 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 221.93 | $2,219.30 | −$140.80 | −5.97% | −0.74% | 31 | 219.49 | 214.61 (238.45) |
| KO | 93.41 | $2,428.66 | −$35.17 | −1.43% | −0.02% | 30 | 88.13 | 90.50 (100.56) |
| NOC | 558.41 | $2,233.64 | +$73.40 | +3.40% | −2.80% | 28 | 502.26 | 536.42 (596.02) |
| CTAS | 216.75 | $2,384.25 | −$63.03 | −2.58% | −1.73% | 25 | 206.91 | 207.42 (230.47) |
| LIN | 497.30 | $1,989.20 | −$67.96 | −3.30% | −0.68% | 25 | 478.29 | 480.55 (533.94) |
| WMT | 120.50 | $2,289.50 | −$132.23 | −5.46% | −1.71% | 15 | 118.54 | 119.87 (133.19) |
| CL | 94.74 | $2,368.50 | −$114.00 | −4.59% | −1.20% | 13 | 92.35 | 90.45 (100.50) |

Total unrealized −$479.79. Market value $15,913.05 (16.0%); cash 84.0%. Day: account −$205.56 (−0.21%) vs SPY −1.27% / QQQ −0.85% → **+1.07% excess**; held sleeve ≈ −1.28% (0 green, 7 red) = 1.0× SPY's down move. No fills. Nothing at S2/S3. **Watch: WMT 0.5% above its trail; DHR 1.1% above S2; CL 2.6% above S2; LIN 3.5% above its trail. CTAS reports Thu 12/17 BMO.** NOC trail still 0.7% under entry (dead zone). Day chg vs Alpaca `lastday_price`; days held = trading days.

### Midday snapshot (2026-12-15 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Price | Value | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 222.18 | $2,221.80 | −$138.30 | −5.86% | −0.63% | 219.49 | 214.61 (238.45) |
| KO | 93.13 | $2,421.38 | −$42.45 | −1.72% | −0.32% | 88.13 | 90.50 (100.56) |
| NOC | 564.38 | $2,257.51 | +$97.27 | +4.50% | −1.76% | 502.26 | 536.42 (596.02) |
| CTAS | 216.18 | $2,377.98 | −$69.30 | −2.83% | −1.99% | 206.91 | 207.42 (230.47) |
| LIN | 492.59 | $1,970.36 | −$86.80 | −4.22% | −1.62% | 478.29 | 480.55 (533.94) |
| WMT | 121.02 | $2,299.42 | −$122.31 | −5.05% | −1.29% | 118.54 | 119.87 (133.19) |
| CL | 95.49 | $2,387.25 | −$95.25 | −3.84% | −0.42% | 92.35 | 90.45 (100.50) |

Total unrealized −$457.14 (7 names; all red on the day). Nothing at S2/S3. Watch: DHR 1.2% above S2; WMT 1.0% above its trail; LIN 2.5% above its trail; **CTAS reports Thu 12/17 BMO**. Exit #5 band (±3%, 30+ cal. days, unowned): KO day 44 (−1.72%), CTAS day 37 (−2.83%); not applied (consistent strict reading, user decision pending). Day chg vs Alpaca `lastday_price`.

### Premarket snapshot (2026-12-15 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Pre-open | Value | Unrealized P&L | % from entry | vs Mon close | Cal. days held | S2 (−7%) | Alpaca trail stop (hwm) | 50d (12/14 close, IEX) | RSI14 | 4EMA stack |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DHR | 223.59 | $2,235.90 | −$124.20 | −5.26% | 0.00% | 46 | 219.49 | 214.61 (238.45) | 228.18 (−2.0%, below) | 44.5 | mixed |
| KO | 93.51 | $2,431.26 | −$32.57 | −1.32% | +0.09% | 43 | 88.13 | 90.50 (100.56) | 93.84 (−0.4%, below) | 42.3 | mixed |
| NOC | 574.01 | $2,296.04 | +$135.80 | +6.29% | −0.08% | 41 | 502.26 | 536.42 (596.02) | 538.08 (+6.8%) | 60.8 | ✅ |
| CTAS | 220.78 | $2,428.58 | −$18.70 | −0.76% | +0.10% | 36 | 206.91 | 207.42 (230.47) | 218.53 (+1.0%) | 48.6 | mixed |
| LIN | 503.24 | $2,012.96 | −$44.20 | −2.15% | +0.51% | 36 | 478.29 | 480.55 (533.94) | 509.19 (−1.7%, below) | 39.4 | mixed |
| WMT | 122.87 | $2,334.53 | −$87.20 | −3.60% | +0.22% | 22 | 118.54 | 119.87 (133.19) | 122.48 (+0.1%) | 41.3 | mixed |
| CL | 96.17 | $2,404.25 | −$78.25 | −3.15% | +0.29% | 20 | 92.35 | 90.45 (100.50) | 95.58 (+0.3%) | 43.7 | mixed |

Unrealized −$249.32 (pre-open). Technicals from Alpaca IEX daily bars through Mon 12/14. "vs Mon close" uses Alpaca `lastday_price` (SIP). Nothing at S2/S3. DHR 1.9% above S2; WMT 2.5% above its trail; LIN RSI 39.4 (sub-40) and under its 50d. NOC trail still 0.7% under entry (dead zone). **CTAS reports Thu 12/17 BMO.** Exit #5 band (±3%, 30+ cal. days, unowned): KO day 43, CTAS day 36, LIN day 36; not applied.

### EOD snapshot (2026-12-14 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 223.59 | $2,235.90 | −$124.20 | −5.26% | +0.55% | 30 | 219.49 | 214.61 (238.45) |
| KO | 93.50 | $2,431.00 | −$32.83 | −1.33% | −0.72% | 29 | 88.13 | 90.50 (100.56) |
| NOC | 574.49 | $2,297.96 | +$137.72 | +6.38% | +1.06% | 27 | 502.26 | 536.42 (596.02) |
| CTAS | 220.78 | $2,428.58 | −$18.70 | −0.76% | −1.04% | 24 | 206.91 | 207.42 (230.47) |
| LIN | 503.24 | $2,012.96 | −$44.20 | −2.15% | −0.26% | 24 | 478.29 | 480.55 (533.94) |
| WMT | 122.79 | $2,333.01 | −$88.72 | −3.66% | −1.11% | 14 | 118.54 | 119.87 (133.19) |
| CL | 95.89 | $2,397.25 | −$85.25 | −3.43% | −0.79% | 12 | 92.35 | 90.45 (100.50) |

Total unrealized −$256.18. Market value $16,136.66 (16.2%); cash 83.8%. Day: account −$80.74 (−0.08%) vs SPY −1.13% / QQQ −1.32% → **+1.05% excess**; held sleeve ≈ −0.35% (2 green, 5 red), ≈ 0.3× SPY's down move. Closed: TGT 13 @ 162.50 (−$31.02, trail). Nothing at S2/S3. Watch: DHR 1.9% above S2; WMT 2.4% above its trail; **CTAS reports Thu 12/17 BMO**. Exit #5: KO calendar day 42 (−1.33%), CTAS day 35 (−0.76%), LIN day 35 (−2.15%) inside the band; not applied, user decision pending. Days held = trading days. Day chg vs Alpaca `lastday_price`.

### Midday snapshot (2026-12-14 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Price | Value | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 223.82 | $2,238.20 | −$121.90 | −5.17% | +0.65% | 219.49 | 214.61 (238.45) |
| KO | 93.06 | $2,419.43 | −$44.40 | −1.80% | −1.19% | 88.13 | 90.50 (100.56) |
| NOC | 571.59 | $2,286.34 | +$126.10 | +5.84% | +0.54% | 502.26 | 536.42 (596.02) |
| CTAS | 221.05 | $2,431.55 | −$15.73 | −0.64% | −0.91% | 206.91 | 207.42 (230.47) |
| LIN | 505.50 | $2,022.00 | −$35.16 | −1.71% | +0.19% | 478.29 | 480.55 (533.94) |
| WMT | 122.25 | $2,322.75 | −$98.98 | −4.09% | −1.55% | 118.54 | 119.87 (133.19) |
| CL | 96.29 | $2,407.25 | −$75.25 | −3.03% | −0.37% | 92.35 | 90.45 (100.50) |

Total unrealized −$265.32 (7 names). TGT closed on its trail at 162.50 (−$31.02 realized). Nothing at S2/S3. Watch: DHR 1.9% above S2; WMT −4.09%, 3.1% above S2 and 2.0% above its trail; KO/WMT/CL (staples) all red today. Day chg vs Alpaca `lastday_price`.

### Premarket snapshot (2026-12-14 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Pre-open | Value | Unrealized P&L | % from entry | vs Fri close | Cal. days held | S2 (−7%) | Alpaca trail stop (hwm) | 50d (12/11 close) | RSI14 | 4EMA stack |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DHR | 223.07 | $2,230.70 | −$129.40 | −5.48% | +0.31% | 45 | 219.49 | 214.61 (238.45) | 227.98 (−2.6%, below) | 42.3 | mixed |
| KO | 94.59 | $2,459.34 | −$4.49 | −0.18% | +0.44% | 42 | 88.13 | 90.50 (100.56) | 93.68 (+0.5%) | 45.0 | mixed |
| NOC | 568.49 | $2,273.96 | +$113.72 | +5.26% | 0.00% | 40 | 502.26 | 536.42 (596.02) | 536.10 (+6.1%) | 57.8 | ✅ |
| CTAS | 223.09 | $2,453.99 | +$6.71 | +0.27% | 0.00% | 35 | 206.91 | 207.42 (230.47) | 217.97 (+2.3%) | 52.2 | mixed |
| LIN | 503.68 | $2,014.72 | −$42.44 | −2.06% | −0.17% | 35 | 478.29 | 480.55 (533.94) | 508.73 (−0.8%, below) | 41.8 | mixed |
| WMT | 124.26 | $2,360.85 | −$60.89 | −2.51% | +0.07% | 21 | 118.54 | 119.87 (133.19) | 122.11 (+1.7%) | 45.4 | mixed |
| TGT | 166.95 | $2,170.35 | +$26.81 | +1.25% | +1.61% | 21 | 153.35 | 162.77 (180.86) | 160.50 (+2.4%) | 45.6 | mixed |
| CL | 96.65 | $2,416.25 | −$66.25 | −2.67% | 0.00% | 19 | 92.35 | 90.45 (100.50) | 95.34 (+1.4%) | 46.0 | mixed |

Unrealized −$156.23 (pre-open). Technicals from Alpaca IEX daily bars through Fri 12/11. Nothing at S2/S3. Dead zone: NOC trail 0.7% under entry; TGT trail 1.3% under entry.

### EOD snapshot (2026-12-11 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 222.37 | $2,223.70 | −$136.40 | −5.78% | +0.10% | 29 | 219.49 | 214.61 (238.45) |
| KO | 94.20 | $2,449.20 | −$14.63 | −0.59% | −1.03% | 28 | 88.13 | 90.50 (100.56) |
| NOC | 568.49 | $2,273.96 | +$113.72 | +5.26% | −0.96% | 26 | 502.26 | 536.42 (596.02) |
| CTAS | 223.09 | $2,453.99 | +$6.71 | +0.27% | +1.27% | 23 | 206.91 | 207.42 (230.47) |
| LIN | 505.07 | $2,020.28 | −$36.88 | −1.79% | −0.57% | 23 | 478.29 | 480.55 (533.94) |
| WMT | 124.35 | $2,362.65 | −$59.08 | −2.44% | −0.22% | 13 | 118.54 | 119.87 (133.19) |
| TGT | 164.30 | $2,135.90 | −$7.64 | −0.36% | −0.42% | 13 | 153.35 | 162.77 (180.86) |
| CL | 98.67 | $2,466.75 | −$15.75 | −0.63% | +0.50% | 11 | 92.35 | 90.45 (100.50) |

Total unrealized −$149.95. Market value $18,386.43 (18.5%); cash 81.5%. Day: account −$28.00 (−0.03%) vs SPY +0.27% / QQQ +1.26% → **−0.30% excess**; sleeve ≈ −0.15% (3 green, 5 red) on a tech-led bounce. Week (Mon–Fri) −0.51% vs SPY −3.13% → **+2.62% excess**. Nothing at S2/S3. **⚠️ DHR 1.3% above S2 (219.49)**: Mon midday cuts it if it's at or below that line. **⚠️ TGT 0.9% above its trail (162.77)**: a weak Monday open likely fills it (≈ −1.3% / −$27), freeing a C2 slot. Dead zone: NOC trail 536.42 0.7% under entry; TGT trail 1.3% under entry. Exit #5: KO calendar day 39 (−0.59%, inside band); DHR out of band. Not applied, user decision pending. All 8 trails live. Days held = trading days. Day chg vs Alpaca `lastday_price`.

### Midday snapshot (2026-12-11 17:32 UTC, 12:32 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 222.97 | −$130.45 | −5.53% | +0.37% | 219.49 | 214.61 (238.45) |
| KO | 94.50 | −$6.70 | −0.27% | −0.71% | 88.13 | 90.50 (100.56) |
| NOC | 569.47 | +$117.64 | +5.45% | −0.78% | 502.26 | 536.42 (596.02) |
| CTAS | 223.92 | +$15.84 | +0.65% | +1.64% | 206.91 | 207.42 (230.47) |
| LIN | 510.06 | −$16.92 | −0.82% | +0.41% | 478.29 | 480.55 (533.94) |
| WMT | 125.23 | −$42.36 | −1.75% | +0.49% | 118.54 | 119.87 (133.19) |
| TGT | 166.33 | +$18.75 | +0.87% | +0.81% | 153.35 | 162.77 (180.86) |
| CL | 98.02 | −$32.00 | −1.29% | −0.16% | 92.35 | 90.45 (100.50) |

Total unrealized −$76.20. Nothing at S2 (−7%) or S3 (+15%); best NOC +5.45%, worst DHR −5.53% (222.97, $3.48 / 1.6% above S2 219.49 — bounced +0.37% on the day, S2 not hit). All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged). Tape: SPY +0.81% (703.47 → 709.14 IEX), QQQ +1.68%; account +0.05% → ≈ −0.76% excess intraday (cash drag on an up day). TGT 166.33 (+0.81% day) now 2.2% above its 162.77 trail despite the GS Sell. Exit #5: KO calendar day 39, −0.27% (inside band) — not applied, same strict reading, user decision still pending; DHR out of band.

### Premarket snapshot (2026-12-11 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | Chg vs 12/10 close | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 222.55 | −$134.60 | −5.70% | +0.18% | 219.49 | 214.61 (238.45) |
| KO | 95.22 | +$11.89 | +0.48% | +0.04% | 88.13 | 90.50 (100.56) |
| NOC | 568.51 | +$113.80 | +5.27% | −0.95% | 502.26 | 536.42 (596.02) |
| CTAS | 220.30 | −$23.98 | −0.98% | 0.00% | 206.91 | 207.42 (230.47) |
| LIN | 507.98 | −$25.24 | −1.23% | 0.00% | 478.29 | 480.55 (533.94) |
| WMT | 124.50 | −$56.23 | −2.32% | −0.10% | 118.54 | 119.87 (133.19) |
| TGT | 164.38 | −$6.60 | −0.31% | −0.37% | 153.35 | 162.77 (180.86) |
| CL | 98.45 | −$21.25 | −0.86% | +0.27% | 92.35 | 90.45 (100.50) |

Total unrealized −$142.21. Nothing at S2/S3. Thin pre-open marks (CTAS, LIN unchanged from the close). **Watch at open/midday:** (1) **TGT** — Goldman Sachs cut to Sell, PT $138, on 2027 headwinds (Alpaca news 03:01 UTC); mark 1.0% above the 162.77 trail, which sits 1.3% under entry (dead zone). A trail fill would open a C2 slot (see research_log queue). (2) **DHR** 1.4% above S2 (219.49); 12/10 close 222.22 was 2.4% *under* its 50d (227.77) with no Alpaca/web news found for the −3.6% day. Midday owns S2. Exit #5: KO calendar day 39 (+0.48%, inside band) not applied, user decision pending.

### EOD snapshot (2026-12-10 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 222.15 | $2,221.50 | −$138.60 | −5.87% | −3.69% | 28 | 219.49 | 214.61 (238.45) |
| KO | 95.09 | $2,472.30 | +$8.47 | +0.34% | −1.03% | 27 | 88.13 | 90.50 (100.56) |
| NOC | 573.97 | $2,295.88 | +$135.64 | +6.28% | +0.32% | 25 | 502.26 | 536.42 (596.02) |
| CTAS | 220.30 | $2,423.30 | −$23.98 | −0.98% | −1.66% | 22 | 206.91 | 207.42 (230.47) |
| LIN | 507.98 | $2,031.92 | −$25.24 | −1.23% | −2.30% | 22 | 478.29 | 480.55 (533.94) |
| WMT | 124.51 | $2,365.76 | −$55.97 | −2.31% | −1.35% | 12 | 118.54 | 119.87 (133.19) |
| TGT | 165.17 | $2,147.21 | +$3.67 | +0.17% | −3.84% | 12 | 153.35 | 162.77 (180.86) |
| CL | 98.18 | $2,454.50 | −$28.00 | −1.13% | −1.30% | 10 | 92.35 | 90.45 (100.50) |

Total unrealized −$124.00. Market value $18,412.38 (18.5%); cash 81.5%. Day: account −$342.72 (−0.34%) vs SPY −2.92% / QQQ −3.27% → **+2.57% excess**; sleeve −1.83% (≈ 0.6 beta to SPY; 1 green, 7 red). Week (Mon–Thu) −0.49% vs SPY −3.39% → +2.90%. Nothing at S2/S3. **⚠️ DHR 1.2% above S2 (219.49)**: Fri midday cuts it if it's at or below that line. Dead zone: NOC trail 536.42 0.7% under entry; TGT trail 162.77 1.3% under entry (mark 1.5% above trail). Exit #5: KO calendar day 38 (+0.34%, inside band); DHR out of band. Not applied, user decision pending. All 8 trails live. Days held = trading days. Day chg vs Alpaca `lastday_price`.

### Midday snapshot (2026-12-10 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 224.48 | −$115.30 | −4.88% | −2.67% | 219.49 | 214.61 (238.45) |
| KO | 94.21 | −$14.37 | −0.58% | −1.95% | 88.13 | 90.50 (100.56) |
| NOC | 572.19 | +$128.52 | +5.95% | +0.01% | 502.26 | 536.42 (596.02) |
| CTAS | 221.83 | −$7.15 | −0.29% | −0.98% | 206.91 | 207.42 (230.47) |
| LIN | 510.49 | −$15.20 | −0.74% | −1.82% | 478.29 | 480.55 (533.94) |
| WMT | 124.15 | −$62.88 | −2.60% | −1.64% | 118.54 | 119.87 (133.19) |
| TGT | 165.69 | +$10.43 | +0.49% | −3.54% | 153.35 | 162.77 (180.86) |
| CL | 97.43 | −$46.75 | −1.88% | −2.05% | 92.35 | 90.45 (100.50) |

Total unrealized −$122.70. Nothing at S2 (−7%) or S3 (+15%); best NOC +5.95%, worst DHR −4.88% (2.2% above S2). All 8 GTC 10% trails live. Post-CPI tape: SPY −2.15%, QQQ −2.23%; account −0.34% → ≈ +1.81% excess (exposure, not selection: 7 of 8 names red, sleeve ≈ −1.8%). **Watch:** DHR closest to S2 (219.49, $4.99 away); TGT trail 162.77 is 1.8% below the mark and 1.3% under entry (dead zone). Exit #5: KO calendar day 38 (−0.58%, inside band) not applied; DHR out of band.

### Premarket snapshot (2026-12-10 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | Chg vs 12/9 close | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 228.00 | −$80.10 | −3.39% | −1.15% | 219.49 | 214.61 (238.45) |
| KO | 96.05 | +$33.47 | +1.36% | +0.03% | 88.13 | 90.50 (100.56) |
| NOC | 572.13 | +$128.28 | +5.94% | 0.00% | 502.26 | 536.42 (596.02) |
| CTAS | 224.02 | +$16.94 | +0.69% | 0.00% | 206.91 | 207.42 (230.47) |
| LIN | 517.18 | +$11.56 | +0.56% | −0.79% | 478.29 | 480.55 (533.94) |
| WMT | 125.58 | −$35.71 | −1.47% | −0.41% | 118.54 | 119.87 (133.19) |
| TGT | 166.57 | +$21.87 | +1.02% | −3.03% | 153.35 | 162.77 (180.86) |
| CL | 99.18 | −$3.00 | −0.12% | +0.04% | 92.35 | 90.45 (100.50) |

Total unrealized +$93.31. Nothing at S2/S3. Thin pre-open marks (NOC, CTAS unchanged from the close; IEX last prints 12/9 were TGT 171.81, DHR 230.57). No thesis-relevant Alpaca news since EOD (CL dividend; WMT/Base Power tax-equity investment; KO board/EVP appointments). **Watch at open/midday:** TGT pre-open −3.0% with no news, trail 162.77 only 2.3% below and 1.3% under entry (dead zone); CPI at 08:30 ET is the gap-risk event. DHR −3.39% pre-open is past the −3% Exit #5 edge (day 41), but that's a thin mark, so midday should judge it on live prices.

### EOD snapshot (2026-12-09 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 230.65 | $2,306.50 | −$53.60 | −2.27% | −2.11% | 27 | 219.49 | 214.61 (238.45) |
| KO | 96.02 | $2,496.43 | +$32.60 | +1.32% | −1.07% | 26 | 88.13 | 90.50 (100.56) |
| NOC | 572.13 | $2,288.52 | +$128.28 | +5.94% | −0.30% | 24 | 502.26 | 536.42 (596.02) |
| CTAS | 224.02 | $2,464.22 | +$16.94 | +0.69% | +1.02% | 21 | 206.91 | 207.42 (230.47) |
| LIN | 521.29 | $2,085.16 | +$28.00 | +1.36% | +0.75% | 21 | 478.29 | 480.55 (533.94) |
| WMT | 126.10 | $2,395.90 | −$25.83 | −1.07% | −0.17% | 11 | 118.54 | 119.87 (133.19) |
| TGT | 171.77 | $2,233.01 | +$89.47 | +4.17% | −1.10% | 11 | 153.35 | 162.77 (180.86) |
| CL | 99.14 | $2,478.49 | −$4.01 | −0.16% | +0.09% | 9 | 92.35 | 90.45 (100.50) |

Total unrealized +$211.85. Market value $18,748.23 (18.7%); cash 81.3%. Day: account −$69.50 (−0.07%) vs SPY +0.01% / QQQ +0.57% → **−0.08% excess**; sleeve ≈ −0.37% (3 green, 5 red). DHR alone −$49.7; staples/defensives (KO, TGT) lagged as QQQ outran SPY on FOMC day. Week (Mon–Wed) −0.15% vs SPY −0.49% → +0.34%. Nothing at S2/S3. Exit #5: KO calendar day 37 (+1.32%), DHR calendar day 40 (−2.27%), both inside band (not applied, user decision pending). Dead zone: NOC trail 536.42 0.7% under entry; TGT trail 162.77 1.3% under entry. All 8 trails live. Days held = trading days. Day chg vs Alpaca `lastday_price` (re-marked: TGT 173.68 vs 172.74 logged 12/8).

### Midday snapshot (2026-12-09 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 231.35 | −$46.60 | −1.97% | −1.81% | 219.49 | 214.61 (238.45) |
| KO | 95.76 | +$25.93 | +1.05% | −1.33% | 88.13 | 90.50 (100.56) |
| NOC | 570.53 | +$121.86 | +5.64% | −0.58% | 502.26 | 536.42 (596.02) |
| CTAS | 223.23 | +$8.20 | +0.34% | +0.66% | 206.91 | 207.42 (230.47) |
| LIN | 520.17 | +$23.52 | +1.14% | +0.53% | 478.29 | 480.55 (533.94) |
| WMT | 125.32 | −$40.65 | −1.68% | −0.78% | 118.54 | 119.87 (133.19) |
| TGT | 172.31 | +$96.49 | +4.50% | −0.79% | 153.35 | 162.77 (180.86) |
| CL | 99.00 | −$7.50 | −0.30% | −0.05% | 92.35 | 90.45 (100.50) |

Total unrealized +$181.25. Nothing at S2 (−7%) or S3 (+15%); best NOC +5.64%, worst DHR −1.97% (5.1% above S2). All 8 GTC 10% trails live. Pre-FOMC tape: SPY −0.23%, QQQ +0.07%; book −0.10% → ≈ +0.13% excess. **Exit #5:** KO calendar day 37 (+1.05%) and DHR calendar day 40 (−1.97%) both inside the ±3% band, not applied — user decision still pending. Dead-zone watch unchanged: NOC trail 536.42 (0.7% under entry), TGT trail 162.77 (1.3% under entry).

### Premarket snapshot (2026-12-09 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | Chg vs 12/8 close | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 235.62 | −$3.90 | −0.17% | 0.00% | 219.49 | 214.61 (238.45) |
| KO | 97.42 | +$69.09 | +2.80% | +0.41% | 88.13 | 90.50 (100.56) |
| NOC | 573.85 | +$135.16 | +6.26% | 0.00% | 502.26 | 536.42 (596.02) |
| CTAS | 221.75 | −$8.03 | −0.33% | 0.00% | 206.91 | 207.42 (230.47) |
| LIN | 517.64 | +$13.40 | +0.65% | +0.36% | 478.29 | 480.55 (533.94) |
| WMT | 126.60 | −$16.33 | −0.67% | +0.09% | 118.54 | 119.87 (133.19) |
| TGT | 173.75 | +$115.21 | +5.37% | +0.58% | 153.35 | 162.77 (180.86) |
| CL | 99.04 | −$6.50 | −0.26% | −0.01% | 92.35 | 90.45 (100.50) |

Total unrealized +$298.10. Nothing at S2/S3. Thin pre-open marks (four names unchanged from the close). No thesis-relevant Alpaca news since EOD (NOC $134.2M Navy contract, DHR quarterly dividend, KO/WMT PR items). Dead-zone watch unchanged: NOC trail 536.42 (0.7% under entry), TGT trail 162.77 (1.3% under entry).

### EOD snapshot (2026-12-08 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 235.62 | $2,356.20 | −$3.90 | −0.17% | +0.99% | 26 | 219.49 | 214.61 (238.45) |
| KO | 97.02 | $2,522.52 | +$58.69 | +2.38% | +0.71% | 25 | 88.13 | 90.50 (100.56) |
| NOC | 573.85 | $2,295.40 | +$135.16 | +6.26% | −0.22% | 23 | 502.26 | 536.42 (596.02) |
| CTAS | 221.75 | $2,439.25 | −$8.03 | −0.33% | +0.73% | 20 | 206.91 | 207.42 (230.47) |
| LIN | 515.77 | $2,063.08 | +$5.92 | +0.29% | −1.22% | 20 | 478.29 | 480.55 (533.94) |
| WMT | 126.48 | $2,403.12 | −$18.61 | −0.77% | +0.60% | 10 | 118.54 | 119.87 (133.19) |
| TGT | 172.74 | $2,245.68 | +$102.14 | +4.77% | −3.33% | 10 | 153.35 | 162.77 (180.86) |
| CL | 99.05 | $2,476.25 | −$6.25 | −0.25% | +0.37% | 8 | 92.35 | 90.45 (100.50) |

Total unrealized +$265.12. Market value $18,801.50 (18.8%); cash 81.2%. Day: account −$25.91 (−0.03%) vs SPY +0.48% / QQQ +0.90% → **−0.51% excess**; sleeve ≈ −0.14% (6 green, 2 red). TGT alone −$77.5 (no Alpaca news); ex-TGT ≈ +0.31%. Week (Mon–Tue) −0.10% vs SPY −0.49% → +0.39%. Nothing at S2/S3. Exit #5: KO calendar day 36, DHR calendar day 39, both inside band (not applied, user decision pending). Dead zone: TGT gave back about half its peak gain (hwm +9.7% → +4.77%); trail 162.77 still 1.3% under entry. NOC trail 536.42 0.7% under entry. All 8 trails live. Days held = trading days.

### Midday snapshot (2026-12-08 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 234.26 | −$17.50 | −0.74% | +0.41% | 219.49 | 214.61 (238.45) |
| KO | 96.19 | +$37.11 | +1.51% | −0.16% | 88.13 | 90.50 (100.56) |
| NOC | 573.07 | +$132.04 | +6.11% | −0.35% | 502.26 | 536.42 (596.02) |
| CTAS | 220.30 | −$24.04 | −0.98% | +0.07% | 206.91 | 207.42 (230.47) |
| LIN | 516.87 | +$10.30 | +0.50% | −1.01% | 478.29 | 480.55 (533.94) |
| WMT | 126.03 | −$27.16 | −1.12% | +0.25% | 118.54 | 119.87 (133.19) |
| TGT | 177.07 | +$158.37 | +7.39% | −0.91% | 153.35 | 162.77 (180.86) |
| CL | 98.56 | −$18.50 | −0.74% | −0.13% | 92.35 | 90.45 (100.50) |

Total unrealized +$270.62. Nothing at S2 (−7%) or S3 (+15%); best TGT +7.39%, worst WMT −1.12%. All 8 GTC 10% trails live. Tape up (SPY +0.23%, QQQ +0.67%) while the book is −0.04% → ≈ −0.27% excess. **Exit #5:** KO calendar day 36 (+1.51%) and DHR calendar day 39 (−0.74%) both inside the ±3% band, not applied — user decision still pending. Dead-zone watch unchanged: NOC trail 536.42 (0.7% under entry), TGT trail 162.77 (1.3% under entry).

### Premarket snapshot (2026-12-08 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | Chg vs 12/7 close | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 233.59 | −$24.20 | −1.03% | +0.12% | 219.49 | 214.61 (238.45) |
| KO | 96.05 | +$33.47 | +1.36% | −0.30% | 88.13 | 90.50 (100.56) |
| NOC | 575.50 | +$141.76 | +6.56% | +0.07% | 502.26 | 536.42 (596.02) |
| CTAS | 220.14 | −$25.74 | −1.05% | 0.00% | 206.91 | 207.42 (230.47) |
| LIN | 520.44 | +$24.60 | +1.20% | −0.33% | 478.29 | 480.55 (533.94) |
| WMT | 125.23 | −$42.36 | −1.75% | −0.39% | 118.54 | 119.87 (133.19) |
| TGT | 178.70 | +$179.56 | +8.38% | 0.00% | 153.35 | 162.77 (180.86) |
| CL | 97.15 | −$53.75 | −2.17% | −1.56% | 92.35 | 90.45 (100.50) |

Total unrealized +$233.34. Nothing at S2/S3. Worst CL −2.17% (pre-open mark, no news; 4.9% above S2). Dead-zone watch unchanged: NOC trail 536.42 (0.7% under entry), TGT trail 162.77 (1.3% under entry).

### EOD snapshot (2026-12-07 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 233.30 | $2,333.00 | −$27.10 | −1.15% | +0.30% | 25 | 219.49 | 214.61 (238.45) |
| KO | 96.34 | $2,504.84 | +$41.01 | +1.66% | +0.65% | 24 | 88.13 | 90.50 (100.56) |
| NOC | 575.09 | $2,300.36 | +$140.12 | +6.49% | −2.00% | 22 | 502.26 | 536.42 (596.02) |
| CTAS | 220.14 | $2,421.54 | −$25.74 | −1.05% | −1.01% | 19 | 206.91 | 207.42 (230.47) |
| LIN | 522.38 | $2,089.52 | +$32.36 | +1.57% | −1.24% | 19 | 478.29 | 480.55 (533.94) |
| WMT | 125.94 | $2,392.86 | −$28.87 | −1.19% | −0.65% | 9 | 118.54 | 119.87 (133.19) |
| TGT | 178.70 | $2,323.10 | +$179.56 | +8.38% | +1.05% | 9 | 153.35 | 162.77 (180.86) |
| CL | 98.69 | $2,467.25 | −$15.25 | −0.61% | −0.39% | 7 | 92.35 | 90.45 (100.50) |

Total unrealized +$296.09. Market value $18,832.47 (18.8%); cash 81.2%. Day: account −$75.67 (−0.08%) vs SPY −0.97% / QQQ −1.59% → **+0.89% excess**; sleeve ≈ −0.40% (3 green, 5 red). Week (Mon only) −0.07% vs SPY −0.97%. Nothing at S2/S3. Exit #5: KO calendar day 35, DHR calendar day 38, both inside band (not applied, user decision pending). Dead zone: NOC gave back 2.0% to +6.49%; its trail 536.42 still sits 0.7% under entry (TGT trail 162.77, 1.3% under entry). All 8 trails live. Days held = trading days.

### Midday snapshot (2026-12-07 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 233.03 | −$29.80 | −1.26% | +0.18% | 219.49 | 214.61 (238.45) |
| KO | 96.34 | +$41.01 | +1.66% | +0.65% | 88.13 | 90.50 (100.56) |
| NOC | 580.55 | +$161.94 | +7.50% | −1.07% | 502.26 | 536.42 (596.02) |
| CTAS | 220.79 | −$18.65 | −0.76% | −0.72% | 206.91 | 207.42 (230.47) |
| LIN | 522.05 | +$31.04 | +1.51% | −1.30% | 478.29 | 480.55 (533.94) |
| WMT | 126.49 | −$18.52 | −0.77% | −0.22% | 118.54 | 119.87 (133.19) |
| TGT | 178.13 | +$172.15 | +8.03% | +0.73% | 153.35 | 162.77 (180.86) |
| CL | 98.86 | −$11.00 | −0.44% | −0.22% | 92.35 | 90.45 (100.50) |

Total unrealized +$328.17. Nothing at S2 (−7%) or S3 (+15%); best TGT +8.03%, worst DHR −1.26%. All 8 GTC 10% trails live. Tape risk-off again (SPY −1.13%, QQQ −1.84%) while the book is −0.04%. **Exit #5:** KO calendar day 35 (+1.66%) and DHR calendar day 38 (−1.26%) both inside the ±3% band, not applied — user decision still pending. Dead-zone watch unchanged: NOC trail 536.42 (0.7% under entry), TGT trail 162.77 (1.3% under entry).

### Premarket snapshot (2026-12-07 11:07 UTC, 06:07 ET, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | Chg vs 12/4 lastday | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 232.60 | −$34.10 | −1.44% | 0.00% | 219.49 | 214.61 (238.45) |
| KO | 96.43 | +$43.35 | +1.76% | +0.74% | 88.13 | 90.50 (100.56) |
| NOC | 584.05 | +$175.96 | +8.14% | −0.47% | 502.26 | 536.42 (596.02) |
| CTAS | 223.46 | +$10.78 | +0.44% | +0.49% | 206.91 | 207.42 (230.47) |
| LIN | 528.52 | +$56.92 | +2.77% | −0.08% | 478.29 | 480.55 (533.94) |
| WMT | 127.70 | +$4.57 | +0.19% | +0.74% | 118.54 | 119.87 (133.19) |
| TGT | 176.20 | +$147.06 | +6.86% | −0.36% | 153.35 | 162.77 (180.86) |
| CL | 99.56 | +$6.50 | +0.26% | +0.48% | 92.35 | 90.45 (100.50) |

Total unrealized +$411.06. Nothing at S2/S3. Dead-zone watch (W49 learning): NOC trail 536.42 sits 0.7% under entry after a +10.4% hwm run; TGT trail 162.77 sits 1.3% under entry after +9.7%. A 7% trail would lock ≈ +$57 (NOC, 554.30) vs ≈ −$15 now — RULES lever is the user's.

### EOD snapshot (2026-12-04 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 232.38 | $2,323.80 | −$36.30 | −1.54% | +1.75% | 24 | 219.49 | 214.61 (238.45) |
| KO | 95.64 | $2,486.64 | +$22.81 | +0.93% | +0.83% | 23 | 88.13 | 90.50 (100.56) |
| NOC | 586.80 | $2,347.20 | +$186.96 | +8.66% | +0.20% | 21 | 502.26 | 536.42 (596.02) |
| CTAS | 222.38 | $2,446.18 | −$1.10 | −0.04% | +1.83% | 18 | 206.91 | 207.42 (230.47) |
| LIN | 528.92 | $2,115.68 | +$58.52 | +2.85% | +0.15% | 18 | 478.29 | 480.55 (533.94) |
| WMT | 126.58 | $2,405.02 | −$16.71 | −0.69% | +0.43% | 8 | 118.54 | 119.87 (133.19) |
| TGT | 176.84 | $2,298.92 | +$155.38 | +7.25% | +0.51% | 8 | 153.35 | 162.77 (180.86) |
| CL | 99.08 | $2,477.00 | −$5.50 | −0.22% | +0.63% | 6 | 92.35 | 90.45 (100.50) |

Total unrealized +$364.06. Market value $18,900.44 (18.9%); cash 81.1%. Day: account +$149.56 (+0.15%) vs SPY −1.47% / QQQ −2.61% → **+1.62% excess**; all 8 names green (sleeve ≈ +0.80%) on a risk-off NFP tape. Week −0.09% vs SPY −0.10% (+0.01% excess). Nothing at S2/S3. Exit #5: KO calendar day 32 inside band, DHR calendar day 35 inside band today (not applied, user decision pending). All 8 trails live. Days held = trading days. Day chg vs Alpaca `lastday_price` (re-marked: CTAS 218.39, TGT 175.95, KO 94.85, DHR 228.38).

### Midday snapshot (2026-12-04 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 230.25 | −57.60 | −2.44% | +0.82% | 219.49 | 214.61 (238.45) |
| KO | 95.38 | +16.05 | +0.65% | +0.56% | 88.13 | 90.50 (100.56) |
| NOC | 585.57 | +182.02 | +8.43% | −0.01% | 502.26 | 536.42 (596.02) |
| CTAS | 223.92 | +15.84 | +0.65% | +2.53% | 206.91 | 207.42 (230.47) |
| LIN | 529.16 | +59.48 | +2.89% | +0.19% | 478.29 | 480.55 (533.94) |
| WMT | 127.01 | −8.54 | −0.35% | +0.77% | 118.54 | 119.87 (133.19) |
| TGT | 177.92 | +169.36 | +7.90% | +1.12% | 153.35 | 162.77 (180.86) |
| CL | 98.98 | −8.13 | −0.33% | +0.52% | 92.35 | 90.45 (100.50) |

Total unrealized +$368.48. Nothing at S2 (−7%) or S3 (+15%); best TGT +7.90%, worst DHR −2.44%. All 8 GTC 10% trails live. Tape risk-off post-NFP (SPY −1.22%, QQQ −2.34%) while the defensive book is green: 7 of 8 up. **Exit #5:** KO calendar day 32, +0.65% (inside band), not applied — user decision still pending. DHR −2.44% inside band but not continuously (−5.9% on 11/20).

### Premarket snapshot (2026-12-04 11:07 UTC, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 229.81 | −62.00 | −2.63% | 219.49 | 214.61 (238.45) |
| KO | 95.70 | +24.37 | +0.99% | 88.13 | 90.50 (100.56) |
| NOC | 588.50 | +193.76 | +8.97% | 502.26 | 529.20 (588.00) |
| CTAS | 219.50 | −32.78 | −1.34% | 206.91 | 207.42 (230.47) |
| LIN | 530.50 | +64.84 | +3.15% | 478.29 | 480.55 (533.94) |
| WMT | 127.96 | +9.51 | +0.39% | 118.54 | 119.87 (133.19) |
| TGT | 176.91 | +156.29 | +7.29% | 153.35 | 160.57 (178.41) |
| CL | 99.20 | −2.50 | −0.10% | 92.35 | 90.45 (100.50) |

Total unrealized +$351.49. Nothing at S2/S3. All 8 GTC 10% trails live (stops/hwm unchanged since EOD). D3 today (NFP). **CTAS:** Q2 FY27 earnings Thu 12/17 (date announced 12/3 after the close); FTC suit still pending. **Exit #5:** KO calendar day 32, +0.99% (inside band), user decision still pending. DHR −2.63%, now inside the ±3% band (calendar day 35, but was −5.9% on 11/20, so not continuously flat).

### EOD snapshot (2026-12-03 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 228.38 | $2,283.80 | −$76.30 | −3.23% | −0.13% | 23 | 219.49 | 214.61 (238.45) |
| KO | 94.99 | $2,469.74 | +$5.91 | +0.24% | +0.43% | 22 | 88.13 | 90.50 (100.56) |
| NOC | 585.63 | $2,342.52 | +$182.28 | +8.44% | +3.54% | 20 | 502.26 | 529.20 (588.00) |
| CTAS | 219.50 | $2,414.50 | −$32.78 | −1.34% | −1.86% | 17 | 206.91 | 207.42 (230.47) |
| LIN | 528.14 | $2,112.56 | +$55.40 | +2.69% | +0.95% | 17 | 478.29 | 480.55 (533.94) |
| WMT | 126.00 | $2,394.00 | −$27.73 | −1.15% | −0.51% | 7 | 118.54 | 119.87 (133.19) |
| TGT | 176.53 | $2,294.89 | +$151.35 | +7.06% | +0.15% | 7 | 153.35 | 160.57 (178.41) |
| CL | 98.46 | $2,461.50 | −$21.00 | −0.85% | −0.12% | 5 | 92.35 | 90.45 (100.50) |

Total unrealized +$237.13. Market value $18,773.51 (18.8%); cash 81.2%. Day: account +$50.36 (+0.05%) vs SPY +0.03% / QQQ +0.88% → **+0.03% excess** (book +0.27% on the sleeve; NOC alone +$80). Nothing at S2/S3. Exit #5: KO calendar day 31 inside band (not applied, user decision pending; midday's "day 32" was a miscount, 11/2 → 12/3 is 31 days); DHR −3.23%, just outside band (228.93). All 8 trails live. Days held = trading days. Day chg vs Alpaca `lastday_price` (re-marked: KO 94.58, CTAS 223.65).

### Midday snapshot (2026-12-03 17:43 UTC, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 227.77 | −82.45 | −3.49% | 219.49 | 214.61 (238.45) |
| KO | 94.49 | −7.22 | −0.29% | 88.13 | 90.50 (100.56) |
| NOC | 584.07 | +176.02 | +8.15% | 502.26 | 526.17 (584.63) |
| CTAS | 216.57 | −65.07 | −2.66% | 206.91 | 207.42 (230.47) |
| LIN | 527.83 | +54.14 | +2.63% | 478.29 | 480.55 (533.94) |
| WMT | 125.58 | −35.78 | −1.48% | 118.54 | 119.87 (133.19) |
| TGT | 176.56 | +151.74 | +7.08% | 153.35 | 160.57 (178.41) |
| CL | 97.87 | −35.75 | −1.44% | 92.35 | 90.45 (100.50) |

Total unrealized +$155.66. Nothing at S2 (−7%) or S3 (+15%). All 8 GTC 10% trails live. **CTAS:** held after the FTC-suit thesis review (exit #4 not met). **Exit #5:** KO calendar day 32, −0.29% (inside band), not applied; user decision still pending. DHR −3.49%, outside band.

### Premarket snapshot (2026-12-03 11:08 UTC, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 228.68 | −73.30 | −3.11% | 219.49 | 214.61 (238.45) |
| KO | 94.35 | −10.73 | −0.44% | 88.13 | 90.50 (100.56) |
| NOC | 565.61 | +102.20 | +4.73% | 502.26 | 510.64 (567.38) |
| CTAS | 222.49 | +0.11 | +0.00% | 206.91 | 207.42 (230.47) |
| LIN | 520.00 | +22.84 | +1.11% | 478.29 | 480.55 (533.94) |
| WMT | 125.75 | −32.46 | −1.34% | 118.54 | 119.87 (133.19) |
| TGT | 176.50 | +150.96 | +7.04% | 153.35 | 159.06 (176.73) |
| CL | 98.36 | −23.50 | −0.95% | 92.35 | 90.45 (100.50) |

Total unrealized +$167.12. Nothing at S2/S3. All 8 GTC 10% trails live (stops/hwm unchanged since EOD). **CTAS:** FTC/states/Canada suits to block UniFirst filed 12/2 after the close; pre-open mark 222.49 (−0.5% vs 223.65 lastday) — thesis review for midday. **Exit #5:** KO calendar day 31, −0.44% (inside band), user decision still pending (no reply on issues #44–#46). DHR −3.11%, $0.25 outside band; back above its 50d (+0.8%).

### EOD snapshot (2026-12-02 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 228.68 | $2,286.80 | −$73.30 | −3.11% | +1.73% | 22 | 219.49 | 214.61 (238.45) |
| KO | 94.72 | $2,462.82 | −$1.01 | −0.04% | +0.79% | 21 | 88.13 | 90.50 (100.56) |
| NOC | 565.61 | $2,262.44 | +$102.20 | +4.73% | +1.92% | 19 | 502.26 | 510.64 (567.38) |
| CTAS | 224.65 | $2,471.15 | +$23.87 | +0.98% | +0.22% | 16 | 206.91 | 207.42 (230.47) |
| LIN | 523.16 | $2,092.64 | +$35.48 | +1.73% | −0.11% | 16 | 478.29 | 480.55 (533.94) |
| WMT | 126.69 | $2,407.11 | −$14.62 | −0.60% | −0.52% | 6 | 118.54 | 119.87 (133.19) |
| TGT | 176.26 | $2,291.38 | +$147.84 | +6.90% | +2.91% | 6 | 153.35 | 159.06 (176.73) |
| CL | 98.58 | $2,464.50 | −$18.00 | −0.72% | +1.50% | 4 | 92.35 | 90.45 (100.50) |

Total unrealized +$202.46. Market value $18,738.84 (18.8%); cash 81.2%. Day: account +$192.72 (+0.19%) vs SPY −0.04% / QQQ −0.59% → **+0.24% excess** (≈ +0.19 pts selection on the 18.8% sleeve, ≈ +0.03 pts cash avoiding SPY's dip). Nothing at S2/S3. Exit #5: KO day 30 inside band (not applied, user decision pending); DHR −3.11%, just outside band (228.93). All 8 trails live. Days held = trading days. Day chg vs Alpaca `lastday_price`.

### Midday snapshot (2026-12-02 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 228.91 | −71.00 | −3.01% | +1.83% | 219.49 | 214.61 (238.45) |
| KO | 95.51 | +19.43 | +0.79% | +1.63% | 88.13 | 90.50 (100.56) |
| NOC | 566.93 | +107.48 | +4.98% | +2.16% | 502.26 | 510.46 (567.18) |
| CTAS | 226.47 | +43.89 | +1.79% | +1.04% | 206.91 | 207.42 (230.47) |
| LIN | 521.83 | +30.16 | +1.47% | −0.37% | 478.29 | 480.55 (533.94) |
| WMT | 128.25 | +15.02 | +0.62% | +0.71% | 118.54 | 119.87 (133.19) |
| TGT | 173.08 | +106.50 | +4.97% | +1.05% | 153.35 | 159.06 (176.73) |
| CL | 98.30 | −25.00 | −1.01% | +1.21% | 92.35 | 90.45 (100.50) |

Total unrealized +$226.47. Nothing at S2 (≤ −7%) or S3 (≥ +15%). All 8 GTC 10% trails live, qty = position. Day chg vs Alpaca `lastday_price`. **Exit #5:** KO calendar day 30 at +0.79% (inside band 91.92–97.61) → not applied (strict reading; hwm +6.1%; no owning routine), user decision requested. DHR day 33 at −3.01%, $0.02 below the band edge 228.93 → not triggered.

### Premarket snapshot (2026-12-02 11:08 UTC, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 225.80 | −102.10 | −4.33% | 219.49 | 214.61 (238.45) |
| KO | 95.14 | +9.81 | +0.40% | 88.13 | 90.50 (100.56) |
| NOC | 554.95 | +59.56 | +2.76% | 502.26 | 508.67 (565.19) |
| CTAS | 224.15 | +18.37 | +0.75% | 206.91 | 207.42 (230.47) |
| LIN | 527.29 | +52.00 | +2.53% | 478.29 | 480.55 (533.94) |
| WMT | 128.95 | +28.32 | +1.17% | 118.54 | 119.87 (133.19) |
| TGT | 169.50 | +59.96 | +2.80% | 153.35 | 159.06 (176.73) |
| CL | 97.50 | −45.00 | −1.81% | 92.35 | 90.45 (100.50) |

Total unrealized +80.92. Nothing at S2/S3. All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged since EOD). **Exit #5 watch:** KO calendar day 30 today, +0.40% pre-open (inside band 91.92–97.61), so exit #5 is due for midday to rule on (hwm 100.56 = +6.1% means it was not continuously flat). DHR calendar day 33, −4.33% (outside band 228.93–243.09); S2 219.49 is 2.8% below.

### EOD snapshot (2026-12-01 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 224.79 | $2,247.90 | −$112.20 | −4.75% | −1.83% | 21 | 219.49 | 214.61 (238.45) |
| KO | 94.16 | $2,448.16 | −$15.67 | −0.64% | −1.86% | 20 | 88.13 | 90.50 (100.56) |
| NOC | 554.95 | $2,219.80 | +$59.56 | +2.76% | −0.65% | 18 | 502.26 | 508.67 (565.19) |
| CTAS | 224.15 | $2,465.65 | +$18.37 | +0.75% | −0.73% | 15 | 206.91 | 207.42 (230.47) |
| LIN | 523.63 | $2,094.52 | +$37.36 | +1.82% | −1.27% | 15 | 478.29 | 480.55 (533.94) |
| WMT | 127.48 | $2,422.17 | +$0.44 | +0.02% | −1.96% | 5 | 118.54 | 119.87 (133.19) |
| TGT | 171.28 | $2,226.64 | +$83.10 | +3.88% | +0.17% | 5 | 153.35 | 159.06 (176.73) |
| CL | 97.12 | $2,428.00 | −$54.50 | −2.20% | −1.60% | 3 | 92.35 | 90.45 (100.50) |

Total unrealized +$16.46. Market value $18,552.84 (18.6%); cash 81.4%. Day: account −$231.86 (−0.23%) vs SPY +0.96% / QQQ +1.84% → **−1.19% excess**. 7 of 8 red (TGT +0.17%). Nothing at S2/S3. Exit #5: DHR −4.75% (out of band); **KO calendar day 30 is Wed 12/2, at −0.64% (inside band 91.92–97.61)**, so midday should apply exit #5 if it's still inside. All 8 trails live. Day chg is vs Alpaca `lastday_price` (re-marked: KO 95.94, CTAS 225.80, LIN 530.34, WMT 130.03).

### Midday snapshot (2026-12-01 17:43 UTC, 12:43 ET, Alpaca marks)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 228.51 | −75.00 | −3.18% | 219.49 | 214.61 (238.45) |
| KO | 94.52 | −6.44 | −0.26% | 88.13 | 90.50 (100.56) |
| NOC | 556.90 | +67.36 | +3.12% | 502.26 | 508.67 (565.19) |
| CTAS | 225.26 | +30.58 | +1.25% | 206.91 | 207.42 (230.47) |
| LIN | 523.81 | +38.06 | +1.85% | 478.29 | 480.55 (533.94) |
| WMT | 127.11 | −6.74 | −0.28% | 118.54 | 119.87 (133.19) |
| TGT | 171.24 | +82.52 | +3.85% | 153.35 | 159.06 (176.73) |
| CL | 97.20 | −52.50 | −2.11% | 92.35 | 90.45 (100.50) |

Total unrealized +77.84. Nothing at S2 (−7%) or S3 (+15%); no orders placed. All 8 GTC 10% trails live (status `new`, qty = position); NOC hwm moved 562.89→565.19. **Exit #5 watch:** DHR calendar day 32, −3.18% (outside band 228.93–243.09); KO calendar day 29, −0.26% (inside band 91.92–97.61) → day 30 is Wed 12/2.

### Premarket snapshot (2026-12-01 11:08 UTC, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 228.65 | −73.60 | −3.12% | 219.49 | 214.61 (238.45) |
| KO | 94.94 | +4.60 | +0.19% | 88.13 | 90.50 (100.56) |
| NOC | 558.59 | +74.12 | +3.43% | 502.26 | 506.60 (562.89) |
| CTAS | 224.72 | +24.64 | +1.01% | 206.91 | 207.42 (230.47) |
| LIN | 529.02 | +58.92 | +2.86% | 478.29 | 480.55 (533.94) |
| WMT | 128.88 | +26.99 | +1.11% | 118.54 | 119.87 (133.19) |
| TGT | 170.55 | +73.61 | +3.43% | 153.35 | 159.06 (176.73) |
| CL | 98.70 | −15.00 | −0.60% | 92.35 | 90.45 (100.50) |

Total unrealized +174.28. Nothing at S2/S3. All 8 GTC 10% trails live (status `new`, qty = position, stops/hwm unchanged since EOD). **Exit #5 watch:** DHR calendar day 32, −3.12% pre-open (band 228.93–243.09; $0.28 outside); KO calendar day 29, +0.19% (inside band 91.92–97.61) → day 30 is Wed 12/2.

### EOD snapshot (2026-11-30 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 228.98 | $2,289.80 | −$70.30 | −2.98% | +0.04% | 20 | 219.49 | 214.61 (238.45) |
| KO | 96.21 | $2,501.46 | +$37.63 | +1.53% | −1.22% | 19 | 88.13 | 90.50 (100.56) |
| NOC | 558.59 | $2,234.36 | +$74.12 | +3.43% | −0.51% | 17 | 502.26 | 506.60 (562.89) |
| CTAS | 224.01 | $2,464.11 | +$16.83 | +0.69% | −2.00% | 14 | 206.91 | 207.42 (230.47) |
| LIN | 528.03 | $2,112.12 | +$54.96 | +2.67% | −0.86% | 14 | 478.29 | 480.55 (533.94) |
| WMT | 129.72 | $2,464.77 | +$43.04 | +1.78% | −2.56% | 4 | 118.54 | 119.87 (133.19) |
| TGT | 170.99 | $2,222.87 | +$79.33 | +3.70% | −0.57% | 4 | 153.35 | 159.06 (176.73) |
| CL | 98.70 | $2,467.50 | −$15.00 | −0.60% | −1.06% | 2 | 92.35 | 90.45 (100.50) |

Total unrealized +$220.61. Market value $18,756.99 (18.8%); cash 81.2%. Day: account −$214.09 (−0.21%) vs SPY +0.45% / QQQ +1.11% → **−0.66% excess**. 7 of 8 red (DHR flat). Nothing at S2/S3. Exit #5: DHR −2.98% on calendar day 31 (inside the band at the close but not continuously; strict reading not triggered, no routine owns it); KO calendar day 30 is Wed 12/2 (+1.53%, inside the band). All 8 trails live.

### Midday snapshot (2026-11-30 17:42 UTC)

| Ticker | Price | Unrealized P&L | % from entry | Day chg | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 228.03 | −$79.80 | −3.38% | −0.38% | 219.49 | 214.61 (238.45) |
| KO | 96.01 | +$32.30 | +1.31% | −1.43% | 88.13 | 90.50 (100.56) |
| NOC | 556.07 | +$64.04 | +2.96% | −0.96% | 502.26 | 506.60 (562.89) |
| CTAS | 226.91 | +$48.73 | +1.99% | −0.73% | 206.91 | 207.42 (230.47) |
| LIN | 530.29 | +$64.00 | +3.11% | −0.44% | 478.29 | 480.55 (533.94) |
| WMT | 129.18 | +$32.69 | +1.35% | −2.97% | 118.54 | 119.87 (133.19) |
| TGT | 171.22 | +$82.32 | +3.84% | −0.44% | 153.35 | 159.06 (176.73) |
| CL | 98.55 | −$18.75 | −0.76% | −1.21% | 92.35 | 90.45 (100.50) |

Total unrealized +$225.83. Nothing at S2 (−7%) or S3 (+15%); no orders placed. **Exit #5 check:** DHR day 31, −3.38% → outside the ±3% band, not triggered (and it has not been inside the band continuously: it was −4.38% on 11/24). KO is inside the band at day 28; re-check Wed 12/2.

### Premarket snapshot (2026-11-30 11:08 UTC, Alpaca pre-open marks)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 228.89 | −$71.20 | −3.02% | 219.49 | 214.61 (238.45) |
| KO | 97.00 | +$58.17 | +2.36% | 88.13 | 90.50 (100.56) |
| NOC | 560.00 | +$79.76 | +3.69% | 502.26 | 506.60 (562.89) |
| CTAS | 229.57 | +$77.99 | +3.19% | 206.91 | 207.42 (230.47) |
| LIN | 531.91 | +$70.48 | +3.43% | 478.29 | 479.50 (532.78) |
| WMT | 132.96 | +$104.51 | +4.32% | 118.54 | 119.87 (133.19) |
| TGT | 171.78 | +$89.60 | +4.18% | 153.35 | 159.06 (176.73) |
| CL | 99.16 | −$3.50 | −0.14% | 92.35 | 90.45 (100.50) |

Total unrealized +$405.81. Nothing at S2/S3. **Exit #5 watch (flat ±3% for 30+ days):** DHR is at day 31 (calendar) and −3.02%, $0.04 outside the band at the pre-open mark; KO reaches 30 days Wed 12/2 and is inside the band (+2.36%) right now. No routine prompt owns exit #5 yet (weekly W48 proposal 1).

### EOD snapshot (2026-11-27 close — half day, 13:00 ET)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 228.89 | $2,288.90 | −$71.20 | −3.02% | +$15.40 | 19 | 219.49 | 214.61 (238.45) |
| KO | 97.79 | $2,542.54 | +$78.71 | +3.19% | +$5.20 | 18 | 88.13 | 90.50 (100.56) |
| NOC | 561.47 | $2,245.88 | +$85.64 | +3.96% | +$22.72 | 16 | 502.26 | 506.60 (562.89) |
| CTAS | 229.01 | $2,519.11 | +$71.83 | +2.94% | +$14.96 | 13 | 206.91 | 207.42 (230.47) |
| LIN | 531.98 | $2,127.92 | +$70.76 | +3.44% | +$29.48 | 13 | 478.29 | 479.50 (532.78) |
| WMT | 133.39 | $2,534.41 | +$112.68 | +4.65% | +$27.55 | 3 | 118.54 | 119.87 (133.19) |
| TGT | 171.97 | $2,235.61 | +$92.07 | +4.30% | −$3.25 | 3 | 153.35 | 159.06 (176.73) |
| CL | 99.76 | $2,494.00 | +$11.50 | +0.46% | +$2.50 | 1 | 92.35 | 90.45 (100.50) |

Total unrealized +$451.99. Market value $18,988.37 (19.0%); cash 81.0%. Day: account +$114.56 (+0.11%) vs SPY +1.69% (716.735 → 728.86 IEX) / QQQ +2.66% → **−1.58% excess**. Attribution: ≈ −1.37 pts from 81% cash, ≈ −0.20 pts from selection (book +0.61% vs SPY +1.69%). Week: account +0.66% vs SPY +5.53% (−4.87% excess, mostly exposure: ~81–84% cash all week). Nothing at S2 (≤ −7%) or S3 (≥ +15%; best WMT +4.65%). Days held = trading days since entry. All 8 trails live (status `new`).

### Midday snapshot (2026-11-27 17:42 UTC, 12:42 ET, Alpaca marks — half day)

| Ticker | Price | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 228.72 | −$72.90 | −3.09% | 219.49 | 214.61 (238.45) |
| KO | 97.765 | +$78.06 | +3.17% | 88.13 | 90.50 (100.56) |
| NOC | 558.49 | +$73.72 | +3.41% | 502.26 | 506.60 (562.89) |
| CTAS | 228.26 | +$63.58 | +2.60% | 206.91 | 207.42 (230.47) |
| LIN | 531.87 | +$70.32 | +3.42% | 478.29 | 478.73 (531.92) |
| WMT | 132.88 | +$102.99 | +4.25% | 118.54 | 119.87 (133.19) |
| TGT | 172.27 | +$95.97 | +4.48% | 153.35 | 159.06 (176.73) |
| CL | 100.085 | +$19.63 | +0.79% | 92.35 | 90.45 (100.50) |

Total unrealized +$431.38. Nothing at S2 (≤ −7%) or S3 (≥ +15%); no orders placed. All 8 trails live, qty = position (S1/S4 ✅).

### EOD snapshot (2026-11-26 — Thanksgiving, no session)

Market closed all day; positions, stops and hwm are unchanged from the 11/25 close snapshot below. Alpaca re-marked 4 names (KO 97.59, CTAS 227.65, TGT 172.22, WMT 131.94) for unrealized +$337.43 total vs +$342.76 logged at 11/25 EOD. Days held do not advance. Nothing at S2/S3; DHR still 3.6% above S2 (219.49). Fri 11/27 is a 13:00 ET early close.

### EOD snapshot (2026-11-25 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 227.35 | $2,273.50 | −$86.60 | −3.67% | −$17.40 | 18 | 219.49 | 214.61 (238.45) |
| KO | 97.71 | $2,540.46 | +$76.63 | +3.11% | +$2.34 | 17 | 88.13 | 90.50 (100.56) |
| NOC | 555.79 | $2,223.16 | +$62.92 | +2.91% | +$19.80 | 15 | 502.26 | 502.95 (558.83) |
| CTAS | 227.87 | $2,506.54 | +$59.26 | +2.42% | +$23.18 | 12 | 206.91 | 207.42 (230.47) |
| LIN | 524.61 | $2,098.44 | +$41.28 | +2.01% | +$31.12 | 12 | 478.29 | 477.32 (530.35) |
| WMT | 131.91 | $2,506.29 | +$84.56 | +3.49% | −$7.60 | 2 | 118.54 | 119.87 (133.19) |
| TGT | 172.25 | $2,239.25 | +$95.71 | +4.47% | −$49.53 | 2 | 153.35 | 159.06 (176.73) |
| CL | 99.66 | $2,491.50 | +$9.00 | +0.36% | +$9.00 (since fill) | 0 | 92.35 | 90.45 (100.50) |

Total unrealized +$342.76. Market value $18,879.14 (18.9%); cash 81.1%. Day: account +$10.91 (+0.01%) vs SPY −0.30% (718.91 → 716.735 IEX) / QQQ −0.66% → **+0.31% excess**. Attribution: ≈ +0.24 pts from 81% cash, ≈ +0.07 pts from selection (book ≈ +0.06% vs SPY −0.30%). 5 of 8 green; TGT and WMT (retail) gave back, DHR slipped. Nothing at S2 (≤ −7%) or S3 (≥ +15%; TGT needs ≥ 189.62). DHR 3.6% above S2. Days held = trading days since entry. All 8 trails live (status `new`).

### Midday snapshot (2026-11-25 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Intraday $ | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 228.73 | −$72.80 | −3.08% | −$3.60 | 219.49 | 214.61 (238.45) |
| KO | 98.655 | +$101.20 | +4.11% | +$26.91 | 88.13 | 90.50 (100.56) |
| NOC | 555.28 | +$60.88 | +2.82% | +$17.76 | 502.26 | 502.95 (558.83) |
| CTAS | 228.365 | +$64.74 | +2.65% | +$28.66 | 206.91 | 207.42 (230.47) |
| LIN | 523.61 | +$37.28 | +1.81% | +$27.12 | 478.29 | 477.32 (530.35) |
| WMT | 132.17 | +$89.50 | +3.70% | −$2.66 | 118.54 | 119.87 (133.19) |
| TGT | 172.96 | +$104.94 | +4.90% | −$40.30 | 153.35 | 159.06 (176.73) |
| CL | 100.415 | +$27.88 | +1.12% | +$27.88 (since fill) | 92.35 | 90.45 (100.50) |

Total unrealized +$413.61. Day +$81.76 (+0.08%) vs SPY −1.14% (718.91 → 710.71 IEX) / QQQ −2.19% → ≈ +1.22% excess; SPY gapped down on the 08:30 GDP/PCE print. Nothing at S2 (≤ −7%) or S3 (≥ +15%; TGT needs ≥ 189.62); no orders placed or cancelled. DHR 4.2% above S2. All 8 GTC 10% trails live, qty = position (S1/S4 ✅).

### EOD snapshot (2026-11-24 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 229.09 | $2,290.90 | −$69.20 | −2.93% | +$34.30 | 17 | 219.49 | 214.61 (238.45) |
| KO | 97.65 | $2,538.79 | +$74.96 | +3.04% | +$45.91 | 16 | 88.13 | 90.50 (100.56) |
| NOC | 550.84 | $2,203.36 | +$43.12 | +2.00% | +$34.80 | 14 | 502.26 | 502.95 (558.83) |
| CTAS | 225.76 | $2,483.36 | +$36.08 | +1.47% | +$22.88 | 11 | 206.91 | 207.42 (230.47) |
| LIN | 516.83 | $2,067.32 | +$10.16 | +0.49% | −$0.68 | 11 | 478.29 | 477.32 (530.35) |
| WMT | 132.10 | $2,509.90 | +$88.17 | +3.64% | +$47.88 | 1 | 118.54 | 119.18 (132.42) |
| TGT | 175.71 | $2,284.23 | +$140.69 | +6.56% | +$97.76 | 1 | 153.35 | 159.06 (176.73) |

Total unrealized +$323.98. Market value $16,377.86 (16.4%); cash 83.6%. Day: account +$282.85 (+0.28%) vs SPY −0.51% (722.56 → 718.91 IEX) / QQQ −2.01% → **+0.79% excess**. Book ≈ +1.7% on ~$16.1k exposure while SPY fell: 6 of 7 names green, LIN flat. Nothing at S2 (≤ −7%) or S3 (≥ +15%; TGT needs ≥ 189.62). DHR 4.4% above S2. NOC trail now sits above its S2 line (502.95 > 502.26). Days held = trading days since entry. All 7 trails live (status `new`).

### Midday snapshot (2026-11-24 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Intraday $ | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 228.96 | −$70.55 | −2.99% | +$32.95 | 219.49 | 214.61 (238.45) |
| KO | 98.07 | +$85.86 | +3.48% | +$56.81 | 88.13 | 90.50 (100.56) |
| NOC | 557.82 | +$71.03 | +3.29% | +$62.71 | 502.26 | 502.95 (558.83) |
| CTAS | 227.17 | +$51.59 | +2.11% | +$38.39 | 206.91 | 207.42 (230.47) |
| LIN | 518.81 | +$18.08 | +0.88% | +$7.24 | 478.29 | 477.32 (530.35) |
| WMT | 132.12 | +$88.55 | +3.66% | +$48.26 | 118.54 | 119.18 (132.42) |
| TGT | 176.69 | +$153.43 | +7.16% | +$110.50 | 153.35 | 159.06 (176.73) |

Total unrealized +$397.99. Day +$356.86 (+0.36%) vs SPY −0.40% (722.56 → 719.68 IEX) → ≈ +0.76% excess; all 7 names green intraday while SPY dipped (defensive book outperformed). Nothing at S2 (≤ −7%) or S3 (≥ +15%); no orders placed or cancelled. TGT strongest at +7.16% (S3 needs ≥ 189.62). DHR recovered to −2.99%, 4.3% above S2. NOC, WMT and TGT trails ratcheted with new highs. All 7 GTC 10% trails live, qty = position (S1/S4 ✅).

### Premarket snapshot (2026-11-24 11:09 UTC, Alpaca pre-open marks)

| Ticker | Pre-open | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) | 50d (IEX, thru 11/23) | 4EMA stack |
|---|---|---|---|---|---|---|---|
| DHR | 225.66 | −$103.50 | −4.38% | 219.49 | 214.61 (238.45) | 225.25 (+0.1%) | ❌ |
| KO | 96.82 | +$53.49 | +2.17% | 88.13 | 90.50 (100.56) | 91.94 | ✅ |
| NOC | 542.14 | +$8.32 | +0.39% | 502.26 | 502.20 (558.00) | 523.55 | ❌ (flat, 8≈12) |
| CTAS | 225.00 | +$27.72 | +1.13% | 206.91 | 207.42 (230.47) | 211.52 | ❌ (8 < 12 by 0.08) |
| LIN | 518.72 | +$17.72 | +0.86% | 478.29 | 477.32 (530.35) | 495.72 | ❌ (8 < 12 by 0.51) |
| WMT | 130.62 | +$60.05 | +2.48% | 118.54 | 116.94 (129.93) | 117.06 | ✅ |
| TGT | 168.20 | +$43.06 | +2.01% | 153.35 | 152.90 (169.89) | 157.01 | ✅ |

Total unrealized +$106.86. Nothing at S2/S3. DHR is sitting right on its 50d with the stack inverted and is still the S2 watch item (2.8% above). News: KO named BMS CFO David Elkins as incoming CFO effective 4/2/27 (planned succession, not thesis-relevant); NOC $290.6M NASA instrument contract; WMT insider Form 4 sale. Futures were red at 06:00 ET (ES −0.75%, NQ −1.6%) after Monday's rebound; a gap-down open is possible.

### EOD snapshot (2026-11-23 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 226.10 | $2,261.00 | −$99.10 | −4.20% | +$57.40 | 16 | 219.49 | 214.61 (238.45) |
| KO | 96.03 | $2,496.78 | +$32.95 | +1.34% | −$24.96 | 15 | 88.13 | 90.50 (100.56) |
| NOC | 542.55 | $2,170.20 | +$9.96 | +0.46% | +$32.96 | 13 | 502.26 | 502.20 (558.00) |
| CTAS | 223.68 | $2,460.48 | +$13.20 | +0.54% | +$40.37 | 10 | 206.91 | 207.42 (230.47) |
| LIN | 517.00 | $2,068.00 | +$10.84 | +0.53% | +$56.68 | 10 | 478.29 | 477.32 (530.35) |
| WMT | 129.22 | $2,455.17 | +$33.44 | +1.38% | +$33.44 | 0 | 118.54 | 116.94 (129.93) |
| TGT | 168.38 | $2,188.98 | +$45.44 | +2.12% | +$45.44 | 0 | 153.35 | 152.90 (169.89) |

Total unrealized +$46.73 (book flipped green). Market value $16,100.61 (16.1%); cash 83.9%. Day: account +$241.33 (+0.24%) vs SPY +4.62% (690.68 → 722.56 IEX) / QQQ +6.80% (609.75 → 651.18) → **−4.37% excess**. Book ≈ +1.5% on ~$16k exposure, ~3 pts behind SPY: low-beta staples/industrials lagged a high-beta rebound; KO the only red name (−$25). Two-day round trip (Thu close → Mon close): account +0.14% vs SPY +0.94%. Nothing at S2/S3. DHR +$57 to 226.10, 3.0% above S2. Days held = trading days since entry. All 7 trails live (status `new`).

### Midday snapshot (2026-11-23 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Intraday $ | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 226.30 | −$97.10 | −4.11% | +$59.40 | 219.49 | 214.61 (238.45) |
| KO | 95.63 | +$22.42 | +0.91% | −$35.49 | 88.13 | 90.50 (100.56) |
| NOC | 540.16 | +$0.40 | +0.02% | +$23.40 | 502.26 | 502.20 (558.00) |
| CTAS | 222.19 | −$3.19 | −0.13% | +$23.98 | 206.91 | 207.42 (230.47) |
| LIN | 513.43 | −$3.44 | −0.17% | +$42.40 | 478.29 | 477.32 (530.35) |
| WMT | 128.60 | +$21.67 | +0.90% | +$21.67 | 118.54 | 116.01 (128.90) |
| TGT | 168.22 | +$43.32 | +2.02% | +$43.32 | 153.35 | 151.61 (168.45) |

Total unrealized −$15.88. Day +$178.68 (+0.18%) vs SPY +4.46% (690.68 → 721.50 IEX) → ≈ −4.28% excess: the Fri selloff reversed hard and the 84% cash sat it out (the mirror of last week's +7.63%). Nothing at S2 (≤ −7%) or S3 (≥ +15%); no orders placed or cancelled. DHR bounced +$59 intraday to −4.11%, 3.1% above S2. KO is the only red name intraday (−$35, defensive rotation out). WMT/TGT trails ratcheted up with new highs (hwm 128.90 / 168.45). All 7 GTC 10% trails live (S1/S4 ✅).

### Premarket snapshot (2026-11-23 11:08 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 223.15 | −$128.60 | −5.45% | 219.49 | 214.61 (238.45) |
| KO | 96.75 | +$51.67 | +2.10% | 88.13 | 90.50 (100.56) |
| NOC | 538.26 | −$7.20 | −0.33% | 502.26 | 502.20 (558.00) |
| CTAS | 220.59 | −$20.79 | −0.85% | 206.91 | 207.42 (230.47) |
| LIN | 508.17 | −$24.48 | −1.19% | 478.29 | 477.32 (530.35) |

Total unrealized −$129.40. Nothing at S2/S3. **DHR** (−5.45%) is 1.7% above S2 and now under its 50d (224.80); Mon midday cuts it if ≤ 219.49. KO (+2.10%) strongest. All 5 trails live (S1/S4 ✅). News: nothing thesis-changing (DHR–Microsoft partnership 11/20; KO bottler Sprite-can recall). CTAS FTC/UniFirst HSR timing agreement runs to Dec 11.

### EOD snapshot (2026-11-20 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 220.36 | $2,203.60 | −$156.50 | −6.63% | −$72.00 | 15 | 219.49 | 214.61 (238.45) |
| KO | 97.00 | $2,522.00 | +$58.17 | +2.36% | +$23.66 | 14 | 88.13 | 90.50 (100.56) |
| NOC | 534.31 | $2,137.24 | −$23.00 | −1.06% | −$32.00 | 12 | 502.26 | 502.20 (558.00) |
| CTAS | 219.53 | $2,414.78 | −$32.50 | −1.33% | +$6.66 | 9 | 206.91 | 207.42 (230.47) |
| LIN | 501.72 | $2,006.89 | −$50.27 | −2.44% | −$33.95 | 9 | 478.29 | 477.32 (530.35) |

Total unrealized −$204.10. Market value $11,284.52 (11.3%); cash 88.7%. Day: account −$107.62 (−0.11%) vs SPY −3.51% (715.84 → 690.68 IEX, low 686.75) / QQQ −5.48% (645.10 → 609.75) → **+3.40% excess**. Book ≈ −$108 on ~$11.4k ≈ −0.95%, ~2.6 pts better than SPY (KO/CTAS green). No orders placed, filled or cancelled today. **DHR is the Monday item:** it slid from 222.14 at midday to 220.36 (IEX close 220.69, low 219.95), 0.4% above S2 219.49; its trail (214.61) won't catch an S2 breach, so Mon midday must cut it if ≤ −7% then. Nothing at S3. Week (Fri 11/13 → Fri 11/20): −0.80% vs SPY −8.43% (+7.63% excess); realized −$296.56 (ELV, MRK, MMM). Open routine placed no orders again (TJX/WMT queued); TJX closed +0.15%, WMT +1.59%. Days held = trading days since entry. All 5 trails live (status `new`); no hwm moved.

### Midday snapshot (2026-11-20 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Intraday $ | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 222.14 | −$138.70 | −5.88% | −$54.20 | 219.49 | 214.61 (238.45) |
| KO | 97.49 | +$70.78 | +2.87% | +$36.27 | 88.13 | 90.50 (100.56) |
| NOC | 539.80 | −$1.04 | −0.05% | −$10.04 | 502.26 | 502.20 (558.00) |
| CTAS | 224.32 | +$20.19 | +0.83% | +$59.35 | 206.91 | 207.42 (230.47) |
| LIN | 508.73 | −$22.26 | −1.08% | −$5.94 | 478.29 | 477.32 (530.35) |

Total unrealized −$71.04. Day +$25.44 (+0.03%) vs SPY −2.18% (715.84 → 700.25 IEX; day range 699.33–718.26) → ≈ +2.21% excess, mostly the 88.5% cash. Nothing at S2 (≤ −7%) or S3 (≥ +15%); no orders placed or cancelled. **DHR is the watch item**: −5.88%, trading at its day low (222.11; prior close 227.62), 1.2% above S2 219.49. Its 10% trail (214.61) sits *below* the S2 line, so a slide through 219.49 this afternoon is not caught automatically; the next midday (Mon 11/23) cuts it if it is ≤ −7% then. News: DHR announced a Microsoft lab-automation partnership 13:01 UTC (not thesis-breaking). CTAS +$59 intraday, KO +$36. All 5 GTC 10% trails live (S1/S4 ✅).

### Premarket snapshot (2026-11-20 11:10 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 227.04 | −$89.70 | −3.80% | 219.49 | 214.61 (238.45) |
| KO | 97.24 | +$64.49 | +2.62% | 88.13 | 90.50 (100.56) |
| NOC | 542.31 | +$9.00 | +0.42% | 502.26 | 502.20 (558.00) |
| CTAS | 220.00 | −$27.28 | −1.12% | 206.91 | 207.42 (230.47) |
| LIN | 511.44 | −$11.40 | −0.55% | 478.29 | 477.32 (530.35) |

Total unrealized −$55.89. Nothing at S2/S3: DHR (−3.80%) weakest, 3.4% above its S2 line; KO (+2.62%) strongest. CTAS is 6.1% above its trail. All 5 trails live (S1/S4 ✅). News: **CTAS** chairman reportedly met President Trump about the UniFirst deal (11/19 PM headline; FTC suit still the binary risk, HSR timing agreement to Dec 11). KO: a BC bottle-depot campaign (immaterial). Nothing new on DHR/NOC/LIN.

### EOD snapshot (2026-11-19 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 227.56 | $2,275.60 | −$84.50 | −3.58% | −$10.20 | 14 | 219.49 | 214.61 (238.45) |
| KO | 96.15 | $2,499.90 | +$36.07 | +1.46% | −$50.44 | 13 | 88.13 | 90.50 (100.56) |
| NOC | 542.31 | $2,169.24 | +$9.00 | +0.42% | −$2.72 | 11 | 502.26 | 502.20 (558.00) |
| CTAS | 218.92 | $2,408.12 | −$39.16 | −1.76% | −$33.88 | 8 | 206.91 | 207.42 (230.47) |
| LIN | 511.15 | $2,044.60 | −$12.56 | −0.61% | −$4.04 | 8 | 478.29 | 477.32 (530.35) |

Total unrealized −$91.15. Market value $11,397.46 (11.4%); cash 88.6%. Day: account −$156.87 (−0.16%) vs SPY −1.98% (730.33 → 715.84 IEX) / QQQ −2.19% → **+1.83% excess**. Attribution vs the 11/18 close: MMM −$55.58 (181.05 → 177.08 fill), KO −$50.44, CTAS −$33.88, DHR −$10.20, LIN −$4.04, NOC −$2.72 (all 6 red; book ≈ −$157 on ~$14.0k ≈ **−1.12%**, ~0.9 pts better than SPY). Closed today: **MMM** 14 @ 177.08 (trail), −$12.19. Nothing at S2/S3: DHR (−3.58%) weakest, 3.7% above its S2 line; KO (+1.46%) strongest. Week to date −0.69% vs SPY −5.10% (+4.41% excess); realized this week −$296.56 (ELV, MRK, MMM). Open routine placed no orders (no commit/record); in hindsight UNP closed −3.42% (290.62) and TXN −2.27% (285.73), so skipping them avoided ≈ −$140. All 5 trails live (status `new`); no hwm moved.

### Midday snapshot (2026-11-19 17:43 UTC, 12:43 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Intraday $ | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 228.79 | −$72.25 | −3.06% | +$2.05 | 219.49 | 214.61 (238.45) |
| KO | 95.86 | +$28.53 | +1.16% | −$57.98 | 88.13 | 90.50 (100.56) |
| NOC | 543.90 | +$15.36 | +0.71% | +$3.64 | 502.26 | 502.20 (558.00) |
| CTAS | 218.82 | −$40.26 | −1.65% | −$34.98 | 206.91 | 207.42 (230.47) |
| LIN | 513.42 | −$3.48 | −0.17% | +$5.04 | 478.29 | 477.32 (530.35) |

Total unrealized −$72.10. Closed today: **MMM** 14 @ 177.08 at 17:06:04 UTC (trail stop 177.21, hwm 196.90; entry 177.95) → realized −$12.19 (−0.49%), held 20 days; MMM traded 177.18 low vs 181.06 prior close (no Alpaca news on it today). Day −$137.82 (−0.14%) vs SPY −0.92% (730.33 → 723.62 IEX) → ≈ +0.78% excess, again mostly the 88% cash. Nothing at S2/S3: DHR (−3.06%) weakest, 4.2% above S2; KO (+1.16%) strongest but gave back −$58 intraday. CTAS is 5.5% above its trail. All 5 GTC 10% trails live (S1/S4 ✅). No orders placed or cancelled by midday.

### Premarket snapshot (2026-11-19 11:08 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 230.73 | −$52.80 | −2.24% | 219.49 | 214.61 (238.45) |
| MMM | 181.10 | +$44.10 | +1.77% | 165.49 | 177.21 (196.90) |
| KO | 97.31 | +$66.23 | +2.69% | 88.13 | 90.50 (100.56) |
| NOC | 542.99 | +$11.72 | +0.54% | 502.26 | 502.20 (558.00) |
| CTAS | 223.00 | +$5.72 | +0.23% | 206.91 | 207.42 (230.47) |
| LIN | 512.07 | −$8.88 | −0.43% | 478.29 | 477.32 (530.35) |

Total unrealized +$66.09. Nothing at S2/S3; DHR (−2.24%) weakest, 5.1% above S2; KO (+2.69%) strongest; MMM $3.89 (2.1%) above its trail. News: **LIN** upgraded to Buy at Kepler Cheuvreux (11/19); KO insider share sale and a Wolfe initiation (11/18); NOC declared its quarterly dividend. Nothing on CTAS/FTC. All 6 trails live (S1/S4 ✅).

### EOD snapshot (2026-11-18 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 228.58 | $2,285.80 | −$74.30 | −3.15% | +$28.10 | 13 | 219.49 | 214.61 (238.45) |
| MMM | 181.05 | $2,534.70 | +$43.40 | +1.74% | +$2.38 | 13 | 165.49 | 177.21 (196.90) |
| KO | 98.09 | $2,550.34 | +$86.51 | +3.51% | −$18.20 | 12 | 88.13 | 90.50 (100.56) |
| NOC | 542.99 | $2,171.96 | +$11.72 | +0.54% | −$41.08 | 10 | 502.26 | 502.20 (558.00) |
| CTAS | 222.00 | $2,442.00 | −$5.28 | −0.22% | −$2.20 | 7 | 206.91 | 207.42 (230.47) |
| LIN | 511.46 | $2,045.84 | −$11.32 | −0.55% | −$14.60 | 7 | 478.29 | 477.32 (530.35) |

Closed today: **ELV** 5 @ 403.60 (trail stop 403.69, hwm 448.54; entry 425.85) → realized −$111.25 (−5.22%), held 13 days; **MRK** 16 @ 138.00 (trail stop 138.03, hwm 153.37; entry 148.82) → realized −$173.12 (−7.27%), held 12 days. Total realized −$284.37 (−0.28% of equity), the account's first closed trades. Both fired within 53 s of each other at 14:00 ET, the FOMC-minutes release. ELV fell −7.6% on the day (433.93 → 401.07 IEX close) on the CMS CRUSH headwind; MRK −3.9% (→ 137.79) after the BELLWAVE discontinuation.

Total unrealized +$50.73 on the 6 remaining. Market value $14,030.64 (14.1%); cash 85.9%. Day: account −$283.17 (−0.28%) vs SPY −0.28% (732.41 → 730.33 IEX) / QQQ +0.38% → ≈ 0.00% excess. Attribution vs the 11/17 close: ELV −$151.65, MRK −$80.16, NOC −$41.08, KO −$18.20, LIN −$14.60, CTAS −$2.20, MMM +$2.38, DHR +$28.10 (≈ −$277 on ~$18.6k, **book ≈ −1.5% vs SPY −0.28%**); the 81% cash cushion is the only reason the account matched SPY. Nothing at S2/S3; DHR (−3.15%) weakest, 4.0% above its S2 line; KO (+3.51%) strongest. MMM is $3.84 (2.1%) above its trail. No orders placed today; 2 trail fills.

### Midday snapshot (2026-11-18 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Intraday $ | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 227.47 | −$85.40 | −3.62% | +$17.00 | 219.49 | 214.61 (238.45) |
| ELV | 408.47 | −$86.90 | −4.08% | −$127.30 | 396.04 | 403.69 (448.54) |
| MMM | 181.77 | +$53.48 | +2.15% | +$12.46 | 165.49 | 177.21 (196.90) |
| MRK | 139.13 | −$155.04 | −6.51% | −$67.84 | 138.40 | 138.03 (153.37) |
| KO | 98.06 | +$85.73 | +3.48% | −$18.98 | 88.13 | 90.50 (100.56) |
| NOC | 541.85 | +$7.16 | +0.33% | −$45.64 | 502.26 | 502.20 (558.00) |
| CTAS | 223.97 | +$16.39 | +0.67% | +$19.47 | 206.91 | 207.42 (230.47) |
| LIN | 512.20 | −$8.36 | −0.41% | −$11.64 | 478.29 | 477.32 (530.35) |

Total unrealized −$172.94. Day −$222.47 (−0.22%) vs SPY −0.14% (IEX 731.37 vs 732.41) → ≈ −0.08% excess; the book itself is ≈ −1.2% on the day, so it underperformed SPY (ELV −5.9% on the day, MRK −3.0%). **MRK −6.51%** (day low 139.055) is $0.73 above its 138.40 S2 line and $1.10 above its 138.03 trail. If it breaks 138.03 the trail fires first; otherwise S2 is re-checked at the next midday. News: Merck discontinued the BELLWAVE nemtabrutinib program (11/17 after close), plus a board change. **ELV** at 408.47 is 1.2% above its 403.69 trail (day low 405.97), still on the CMS CRUSH headwind despite an Argus upgrade to Buy this morning. Nothing at S3; KO (+3.48%) is the strongest. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅). No orders placed, cancelled or filled.

### Premarket snapshot (2026-11-18 11:08 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 225.00 | −$110.10 | −4.67% | 219.49 | 214.61 (238.45) |
| ELV | 433.93 | +$40.40 | +1.90% | 396.04 | 403.69 (448.54) |
| MMM | 181.20 | +$45.50 | +1.83% | 165.49 | 177.21 (196.90) |
| MRK | 143.39 | −$86.88 | −3.65% | 138.40 | 138.03 (153.37) |
| KO | 97.87 | +$80.79 | +3.28% | 88.13 | 90.50 (100.56) |
| NOC | 553.00 | +$51.76 | +2.40% | 502.26 | 502.20 (558.00) |
| CTAS | 220.22 | −$24.86 | −1.02% | 206.91 | 207.42 (230.47) |
| LIN | 514.15 | −$0.56 | −0.03% | 478.29 | 477.32 (530.35) |

Total unrealized −$3.95. Marks are Alpaca pre-open (mostly the re-marked Tue close; KO 97.87 and CTAS 220.22 below their 98.80/222.18 IEX closes). All 8 GTC 10% trails live (status `new`, S1/S4 ✅); no hwm moved overnight; no orders filled. Nothing at S2 or S3; DHR is 2.4% above its S2 line. **ELV:** CMS CRUSH Medicare Advantage audit proposal (11/16) is a new sector headwind — not an exit trigger on its own; see research_log. MRK still under its 50d. Wed 11/18 is not D3; **C2 is 8/8**.

### EOD snapshot (2026-11-17 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 225.77 | $2,257.70 | −$102.40 | −4.34% | −$41.40 | 12 | 219.49 | 214.61 (238.45) |
| ELV | 433.93 | $2,169.65 | +$40.40 | +1.90% | −$61.75 | 12 | 396.04 | 403.69 (448.54) |
| MMM | 180.70 | $2,529.80 | +$38.50 | +1.55% | −$13.72 | 12 | 165.49 | 177.21 (196.90) |
| MRK | 143.01 | $2,288.16 | −$92.96 | −3.90% | −$23.20 | 11 | 138.40 | 138.03 (153.37) |
| KO | 98.93 | $2,572.28 | +$108.45 | +4.40% | −$14.20 | 11 | 88.13 | 90.50 (100.56) |
| NOC | 553.26 | $2,213.04 | +$52.80 | +2.44% | +$30.44 | 9 | 502.26 | 502.20 (558.00) |
| CTAS | 222.20 | $2,444.20 | −$3.08 | −0.13% | −$21.56 | 6 | 206.91 | 207.42 (230.47) |
| LIN | 519.98 | $2,079.92 | +$22.76 | +1.11% | −$13.92 | 6 | 478.29 | 477.32 (530.35) |

Total unrealized +$64.47. Market value $18,554.75 (18.5% of equity); cash 81.5%. Day: account −$159.31 (−0.16%) vs SPY −1.03% / QQQ −0.72% (IEX). The book fell ≈ −0.85% on ~$18.72k, roughly in line with SPY this time (the defensive tilt didn't help); 7 of 8 red, NOC (+$30.44) the only green name; ELV (−$61.75) and DHR (−$41.40) the main drags. DHR (−4.34%) is now the weakest, $6.28 (2.8%) above its 219.49 S2 line; MRK (−3.90%) is 3.2% above 138.40, with its trail 138.03 just below. MMM is $3.49 (1.9%) above its 177.21 trail. Nothing at S3; KO (+4.40%) strongest. All 8 GTC 10% trails live (status `new`, S1/S4 ✅); no hwm moved. No orders placed or filled today.

### Midday snapshot (2026-11-17 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 226.59 | −$94.20 | −3.99% | 219.49 | 214.61 (238.45) |
| ELV | 438.10 | +$61.25 | +2.88% | 396.04 | 403.69 (448.54) |
| MMM | 181.74 | +$53.06 | +2.13% | 165.49 | 177.21 (196.90) |
| MRK | 143.91 | −$78.64 | −3.30% | 138.40 | 138.03 (153.37) |
| KO | 99.23 | +$116.15 | +4.71% | 88.13 | 90.50 (100.56) |
| NOC | 554.79 | +$58.90 | +2.73% | 502.26 | 502.20 (558.00) |
| CTAS | 224.14 | +$18.26 | +0.75% | 206.91 | 207.42 (230.47) |
| LIN | 522.76 | +$33.88 | +1.65% | 478.29 | 477.32 (530.35) |

Total unrealized +$168.66. Day −$55.12 (−0.05%) vs SPY −1.08% (IEX 732.06 vs 740.04) → ≈ +1.0% excess, mostly cash. Today's 15-min equity range $100,113.40–$100,189.36 (no new peak). Nothing at S2 (−7%): DHR (−3.99%, $7.10 / 3.1% above its 219.49 cut line) is the weakest, then MRK (−3.30%, 3.8% above 138.40). Nothing at S3 (+15%); KO (+4.71%) strongest. NOC the only notable green name (+$36.54 intraday). All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅). No orders placed, cancelled or filled.

### Premarket snapshot (2026-11-17 11:10 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 229.91 | −$61.00 | −2.58% | 219.49 | 214.61 (238.45) |
| ELV | 442.80 | +$84.75 | +3.98% | 396.04 | 403.69 (448.54) |
| MMM | 181.68 | +$52.22 | +2.10% | 165.49 | 177.21 (196.90) |
| MRK | 144.43 | −$70.24 | −2.95% | 138.40 | 138.03 (153.37) |
| KO | 99.40 | +$120.57 | +4.89% | 88.13 | 90.50 (100.56) |
| NOC | 545.65 | +$22.36 | +1.03% | 502.26 | 502.20 (558.00) |
| CTAS | 224.65 | +$23.87 | +0.97% | 206.91 | 207.42 (230.47) |
| LIN | 523.42 | +$36.52 | +1.77% | 478.29 | 477.32 (530.35) |

Total unrealized +$209.03. DHR/MMM/NOC show Monday's close (no pre-open prints). All 8 GTC 10% trails live (status `new`, S1/S4 ✅); no hwm moved overnight; no orders filled. Nothing at S2 or S3. **MRK closed Mon under its 50d** (144.54 vs 145.94, IEX), so its technical leg is broken; fundamentals unchanged, not an exit trigger alone. Tue 11/17 is not D3; **C2 is 8/8**.

### EOD snapshot (2026-11-16 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 229.91 | $2,299.10 | −$61.00 | −2.58% | −$31.10 | 11 | 219.49 | 214.61 (238.45) |
| ELV | 446.28 | $2,231.40 | +$102.15 | +4.80% | +$82.95 | 11 | 396.04 | 403.69 (448.54) |
| MMM | 181.68 | $2,543.52 | +$52.22 | +2.10% | −$27.72 | 11 | 165.49 | 177.21 (196.90) |
| MRK | 144.46 | $2,311.36 | −$69.76 | −2.93% | −$52.80 | 10 | 138.40 | 138.03 (153.37) |
| KO | 99.76 | $2,593.76 | +$129.93 | +5.27% | +$13.26 | 10 | 88.13 | 90.50 (100.56) |
| NOC | 545.65 | $2,182.60 | +$22.36 | +1.04% | −$19.12 | 8 | 502.26 | 502.20 (558.00) |
| CTAS | 223.99 | $2,463.89 | +$16.61 | +0.68% | −$24.75 | 5 | 206.91 | 207.42 (230.47) |
| LIN | 523.46 | $2,093.84 | +$36.68 | +1.78% | −$10.40 | 5 | 478.29 | 477.32 (530.35) |

Total unrealized +$229.19. Market value $18,719.47 (18.7% of equity); cash 81.3%. Open risk from close to trails ≈ $1,313 (1.31%). Day: account −$69.68 (−0.07%) vs SPY −1.89% / QQQ −2.68% (IEX). The book fell ≈ −0.37% on ~$18.79k, ~1.5 pts better than SPY; ELV (+$82.95) and KO (+$13.26) were the only green names, MRK (−$52.80) and DHR (−$31.10) the main drags. MRK (−2.93%) and DHR (−2.58%) are the weakest, ~4.2–4.5% above their S2 lines. MMM is $4.47 (2.5%) above its 177.21 trail (near breakeven). Nothing at S3 (+15%); KO (+5.27%) is the strongest. All 8 GTC 10% trails live (status `new`, S1/S4 ✅). Day chg $ uses Alpaca's `lastday_price`, which differs by a few cents from the IEX closes logged 11/13. No orders placed or filled today.

### Midday snapshot (2026-11-16 17:43 UTC, 12:43 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 232.76 | −$32.50 | −1.38% | 219.49 | 214.61 (238.45) |
| ELV | 445.72 | +$99.35 | +4.67% | 396.04 | 403.69 (448.54) |
| MMM | 183.08 | +$71.82 | +2.88% | 165.49 | 177.21 (196.90) |
| MRK | 146.66 | −$34.64 | −1.46% | 138.40 | 138.03 (153.37) |
| KO | 99.34 | +$118.88 | +4.83% | 88.13 | 90.50 (100.56) |
| NOC | 549.41 | +$37.38 | +1.73% | 502.26 | 502.20 (558.00) |
| CTAS | 225.34 | +$31.46 | +1.29% | 206.91 | 207.42 (230.47) |
| LIN | 528.05 | +$55.04 | +2.68% | 478.29 | 477.32 (530.35) |

Total unrealized +$346.79. Day +$47.92 (+0.05%) vs Fri close equity $100,298.83; D1 clear (cap −$2,005.98). Drawdown −0.10% from the $100,448.15 peak (D5 trigger ≤ $90,403.34). Nothing at S2 (−7%): MRK (−1.46%) and DHR (−1.38%) weakest, both >5.5 pts from the cut. Nothing at S3 (+15%): KO (+4.83%) and ELV (+4.67%) strongest. KO set a new hwm 100.56 this morning (trail now 90.50). All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅). No orders placed, cancelled or filled.

### Premarket snapshot (2026-11-16 11:09 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 233.54 | −$24.70 | −1.05% | 219.49 | 214.61 (238.45) |
| ELV | 435.01 | +$45.80 | +2.15% | 396.04 | 403.69 (448.54) |
| MMM | 183.66 | +$79.94 | +3.21% | 165.49 | 177.21 (196.90) |
| MRK | 148.61 | −$3.36 | −0.14% | 138.40 | 138.03 (153.37) |
| KO | 99.80 | +$130.97 | +5.32% | 88.13 | 89.37 (99.30) |
| NOC | 550.43 | +$41.48 | +1.92% | 502.26 | 502.20 (558.00) |
| CTAS | 226.50 | +$44.22 | +1.81% | 206.91 | 207.42 (230.47) |
| LIN | 527.01 | +$50.88 | +2.47% | 478.29 | 477.18 (530.20) |

Total unrealized +$365.23. MMM and NOC show Friday's close (no pre-open prints). All 8 GTC 10% trails live (status `new`, S1/S4 ✅); no hwm moved over the weekend, no orders filled. Nothing at S2 (−7%) or S3 (+15%); DHR (−1.05%) the weakest, KO (+5.32%, RSI 73 on IEX bars) the strongest. Mon 11/16 is not a D3 day; C1 resets to 0/3 but **C2 is 8/8**, so no entries unless a stop fills.

### EOD snapshot (2026-11-13 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 233.02 | $2,330.20 | −$29.90 | −1.27% | +$8.60 | 10 | 219.49 | 214.61 (238.45) |
| ELV | 432.00 | $2,160.00 | +$30.75 | +1.44% | +$10.50 | 10 | 396.04 | 403.69 (448.54) |
| MMM | 183.66 | $2,571.24 | +$79.94 | +3.21% | −$36.12 | 10 | 165.49 | 177.21 (196.90) |
| MRK | 147.76 | $2,364.16 | −$16.96 | −0.71% | +$12.96 | 9 | 138.40 | 138.03 (153.37) |
| KO | 99.20 | $2,579.20 | +$115.37 | +4.68% | +$45.76 | 9 | 88.13 | 89.37 (99.30) |
| NOC | 550.43 | $2,201.72 | +$41.48 | +1.92% | +$5.20 | 7 | 502.26 | 502.20 (558.00) |
| CTAS | 226.24 | $2,488.64 | +$41.36 | +1.69% | −$14.08 | 4 | 206.91 | 207.42 (230.47) |
| LIN | 523.68 | $2,094.72 | +$37.56 | +1.83% | +$4.76 | 4 | 478.29 | 477.18 (530.20) |

Total unrealized +$309.60. Market value $18,789.88 (18.7% of equity); cash 81.3%. Open risk from close to trails ≈ $1,413 (1.41%). Day: account +$37.58 (+0.04%) vs SPY −0.38% / QQQ −1.19%. The book rose ≈ +0.20% on ~$18.76k, beating SPY by ~0.6 pts; 6 of 8 green, led by KO (+$45.76, new hwm 99.30). MMM (−$36.12) and CTAS (−$14.08) were the drags. MMM is now 6.7% off its 196.90 hwm and only $6.45 (3.5%) above its trail (177.21, $0.74 under entry): the likeliest next exit, near breakeven. Nothing at S2 (−7%) or S3 (+15%); DHR (−1.27%) the weakest, KO (+4.68%) the strongest. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅). Days held = trading days after the entry day. No orders placed or filled today.

### Midday snapshot (2026-11-13 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 230.39 | −$56.20 | −2.38% | 219.49 | 214.61 (238.45) |
| ELV | 421.74 | −$20.58 | −0.97% | 396.04 | 403.69 (448.54) |
| MMM | 185.33 | +$103.32 | +4.15% | 165.49 | 177.21 (196.90) |
| MRK | 146.61 | −$35.36 | −1.49% | 138.40 | 138.03 (153.37) |
| KO | 99.12 | +$113.16 | +4.59% | 88.13 | 89.36 (99.29) |
| NOC | 547.12 | +$28.22 | +1.31% | 502.26 | 502.20 (558.00) |
| CTAS | 227.05 | +$50.27 | +2.05% | 206.91 | 207.42 (230.47) |
| LIN | 525.68 | +$45.56 | +2.21% | 478.29 | 477.18 (530.20) |

Total unrealized +$228.42. Day −$33.62 (−0.03%) vs Thu close equity $100,261.98; D1 clear (cap −$2,005.24). Drawdown −0.20% from the $100,428.38 peak (D5 trigger ≤ $90,385.54). Nothing at S2 (−7%): DHR (−2.38%) is weakest, $10.90 above its S2 line. Nothing at S3 (+15%): KO (+4.59%) strongest. ELV's pre-open −3.2% mark did not hold — it trades 421.74 (−1.9% on the day, −0.97% from entry), $18 above its trail. All 8 GTC 10% trailing stops verified live (status `new`, S1/S4 ✅); KO hwm ratcheted 98.38 → 99.29 (stop 89.36). No orders placed, cancelled or filled today.

### Premarket snapshot (2026-11-13 11:09 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 232.16 | −$38.50 | −1.63% | 219.49 | 214.61 (238.45) |
| ELV | 416.01 | −$49.20 | −2.31% | 396.04 | 403.69 (448.54) |
| MMM | 186.24 | +$116.06 | +4.66% | 165.49 | 177.21 (196.90) |
| MRK | 147.78 | −$16.64 | −0.70% | 138.40 | 138.03 (153.37) |
| KO | 97.77 | +$78.19 | +3.17% | 88.13 | 88.54 (98.38) |
| NOC | 549.13 | +$36.28 | +1.68% | 502.26 | 502.20 (558.00) |
| CTAS | 227.75 | +$57.97 | +2.37% | 206.91 | 207.42 (230.47) |
| LIN | 524.55 | +$41.04 | +2.00% | 478.29 | 477.18 (530.20) |

Total unrealized +$225.48. DHR/MMM/NOC show Thursday's close (no pre-open prints). **ELV is marked 416.01, −3.2% vs its 429.90 close**; IEX shows no pre-open trade, so the mark's source is unverified. It is still $12.32 above its trail and $19.97 above S2. No confirmed cause: the only fresh ELV items are its own suits (vs The Perfect Child, filed 11/4; vs CMS over 2027 MA star ratings, ~$516M, filed 11/6). Midday should check it. All 8 GTC 10% trails live (status `new`, S1/S4 ✅); no hwm moved overnight; no orders filled. Nothing at S2 or S3. Fri 11/13 PPI is not D3, but **C2 is 8/8**.

### EOD snapshot (2026-11-12 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 232.16 | $2,321.60 | −$38.50 | −1.63% | −$31.50 | 9 | 219.49 | 214.61 (238.45) |
| ELV | 429.90 | $2,149.50 | +$20.25 | +0.95% | +$2.10 | 9 | 396.04 | 403.69 (448.54) |
| MMM | 186.24 | $2,607.36 | +$116.06 | +4.66% | −$36.96 | 9 | 165.49 | 177.21 (196.90) |
| MRK | 146.95 | $2,351.20 | −$29.92 | −1.26% | −$3.68 | 8 | 138.40 | 138.03 (153.37) |
| KO | 97.44 | $2,533.44 | +$69.61 | +2.83% | −$3.38 | 8 | 88.13 | 88.54 (98.38) |
| NOC | 549.13 | $2,196.52 | +$36.28 | +1.68% | −$7.32 | 6 | 502.26 | 502.20 (558.00) |
| CTAS | 227.52 | $2,502.72 | +$55.44 | +2.27% | +$2.86 | 3 | 206.91 | 207.42 (230.47) |
| LIN | 523.51 | $2,094.04 | +$36.88 | +1.79% | −$12.16 | 3 | 478.29 | 477.18 (530.20) |

Total unrealized +$266.10. Market value $18,756.38 (18.7% of equity); cash 81.3%. Open risk from close to trails ≈ $1,401 (1.40%). Day: account −$90.04 (−0.09%) vs SPY −0.35% / QQQ −0.32%. The book itself fell ≈ −0.48% on ~$18.85k, a bit worse than SPY; only CTAS (+$2.86) and ELV (+$2.10) were green. MMM (−$36.96) and DHR (−$31.50) did most of the damage. MMM is now 5.4% off its 196.90 hwm and its trail (177.21) is only $0.74 below entry, so a further ~4.8% drop exits it near breakeven. Nothing at S2 (−7%) or S3 (+15%); DHR (−1.63%) the weakest, MMM (+4.66%) the strongest. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅); no hwm moved after midday. Days held = trading days after the entry day. No orders placed or filled today.

### Midday snapshot (2026-11-12 17:44 UTC, 12:44 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 234.03 | −$19.80 | −0.84% | 219.49 | 214.61 (238.45) |
| ELV | 433.39 | +$37.70 | +1.77% | 396.04 | 403.69 (448.54) |
| MMM | 188.71 | +$150.64 | +6.05% | 165.49 | 177.21 (196.90) |
| MRK | 148.92 | +$1.52 | +0.06% | 138.40 | 138.03 (153.37) |
| KO | 98.17 | +$88.46 | +3.59% | 88.13 | 88.54 (98.38) |
| NOC | 550.43 | +$41.48 | +1.92% | 502.26 | 502.20 (558.00) |
| CTAS | 228.67 | +$68.09 | +2.78% | 206.91 | 207.42 (230.47) |
| LIN | 526.87 | +$50.32 | +2.45% | 478.29 | 477.18 (530.20) |

Total unrealized +$418.41. Day +$62.27 (+0.06%) vs Wed close equity $100,356.10, so D1 is clear (cap −$2,007.12). Drawdown −0.01% from the $100,428.38 peak (D5 trigger ≤ $90,385.54). Nothing at S2 (−7%): DHR (−0.84%) is the weakest, $14.54 above its S2 line. Nothing at S3 (+15%): MMM (+6.05%) is the strongest. All 8 GTC 10% trailing stops verified live (status `new`, S1/S4 ✅); KO hwm ratcheted to 98.38 since the open. No orders filled today; none placed or cancelled.

### Premarket snapshot (2026-11-12 11:10 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 236.58 | +$5.70 | +0.24% | 219.49 | 214.61 (238.45) |
| ELV | 429.48 | +$18.15 | +0.85% | 396.04 | 403.69 (448.54) |
| MMM | 187.80 | +$137.90 | +5.54% | 165.49 | 177.21 (196.90) |
| MRK | 148.39 | −$6.88 | −0.29% | 138.40 | 138.03 (153.37) |
| KO | 97.88 | +$81.05 | +3.29% | 88.13 | 88.04 (97.83) |
| NOC | 550.96 | +$43.60 | +2.02% | 502.26 | 498.12 (553.47) |
| CTAS | 227.44 | +$54.56 | +2.23% | 206.91 | 204.71 (227.45) |
| LIN | 526.67 | +$49.52 | +2.41% | 478.29 | 474.07 (526.74) |

Total unrealized +$383.60. ELV and NOC show Wednesday's close (no pre-open prints); MRK (+0.8% vs close) and KO (+0.3%) firmer, MMM (−0.6%) softer on thin prints. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅); no hwm moved overnight, no orders filled since EOD. Nothing at S2 (−7%) or S3 (+15%). Thu 11/12 is not a D3 day, but **C2 is 8/8**, so no entries unless a stop fills.

### EOD snapshot (2026-11-11 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 235.31 | $2,353.10 | −$7.00 | −0.30% | −$8.00 | 8 | 219.49 | 214.61 (238.45) |
| ELV | 429.48 | $2,147.40 | +$18.15 | +0.85% | −$0.85 | 8 | 396.04 | 403.69 (448.54) |
| MMM | 188.88 | $2,644.32 | +$153.02 | +6.14% | −$6.86 | 8 | 165.49 | 177.21 (196.90) |
| MRK | 147.18 | $2,354.88 | −$26.24 | −1.10% | −$13.92 | 7 | 138.40 | 138.03 (153.37) |
| KO | 97.52 | $2,535.52 | +$71.69 | +2.91% | +$15.86 | 7 | 88.13 | 88.04 (97.83) |
| NOC | 550.96 | $2,203.84 | +$43.60 | +2.02% | +$9.40 | 5 | 502.26 | 498.12 (553.47) |
| CTAS | 227.26 | $2,499.86 | +$52.58 | +2.15% | +$21.78 | 2 | 206.91 | 204.71 (227.45) |
| LIN | 526.94 | $2,107.76 | +$50.60 | +2.46% | +$20.64 | 2 | 478.29 | 474.07 (526.74) |

Total unrealized +$356.40. Market value $18,846.68 (18.8% of equity); cash 81.2%. Open risk from close to trails ≈ $1,563 (1.56%). Day: account +$38.05 (+0.04%) vs SPY +1.32% / QQQ +2.31% in a broad risk-on rally. The book made +$38.05 on ~$18.81k (≈ +0.20%), 4 of 8 green: CTAS (+$21.78), LIN (+$20.64), KO (+$15.86), NOC (+$9.40); MRK (−$13.92), DHR (−$8.00), MMM (−$6.86), ELV (−$0.85) lagged. Nothing at S2 (−7%) or S3 (+15%); MRK (−1.10%) the weakest, MMM (+6.14%) the strongest. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅); CTAS, LIN and KO hwms ratcheted. Days held = trading days after the entry day. No orders placed or filled today.

### Midday snapshot (2026-11-11 17:45 UTC, 12:45 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 236.40 | +$3.90 | +0.17% | 219.49 | 214.61 (238.45) |
| ELV | 424.61 | −$6.23 | −0.29% | 396.04 | 403.69 (448.54) |
| MMM | 189.84 | +$166.46 | +6.68% | 165.49 | 177.21 (196.90) |
| MRK | 145.88 | −$47.04 | −1.98% | 138.40 | 138.03 (153.37) |
| KO | 96.82 | +$53.49 | +2.17% | 88.13 | 87.65 (97.39) |
| NOC | 547.17 | +$28.44 | +1.32% | 502.26 | 498.12 (553.47) |
| CTAS | 225.21 | +$29.98 | +1.23% | 206.91 | 203.28 (225.87) |
| LIN | 523.69 | +$37.60 | +1.83% | 478.29 | 472.25 (524.72) |

Total unrealized +$266.60. Day −$51.75 (−0.05%), D1 clear (cap −$2,006.37). Nothing at S2 (−7%) — MRK (−1.98%) weakest, $7.48 above its S2 line; nothing at S3 (+15%) — MMM (+6.68%) strongest. All 8 GTC 10% trailing stops verified live (status `new`, S1/S4 ✅); CTAS and LIN hwms ratcheted since the open. No orders placed or cancelled.

### Premarket snapshot (2026-11-11 11:16 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 236.77 | +$7.61 | +0.32% | 219.49 | 214.61 (238.45) |
| ELV | 429.65 | +$19.00 | +0.89% | 396.04 | 403.69 (448.54) |
| MMM | 189.37 | +$159.88 | +6.42% | 165.49 | 177.21 (196.90) |
| MRK | 146.43 | −$38.24 | −1.61% | 138.40 | 138.03 (153.37) |
| KO | 95.84 | +$28.01 | +1.14% | 88.13 | 87.65 (97.39) |
| NOC | 548.61 | +$34.20 | +1.58% | 502.26 | 498.12 (553.47) |
| CTAS | 225.28 | +$30.80 | +1.26% | 206.91 | 202.98 (225.53) |
| LIN | 519.48 | +$20.76 | +1.01% | 478.29 | 471.16 (523.51) |

Total unrealized +$262.02. ELV/MMM/NOC/CTAS show Tuesday's close (no pre-open prints); MRK (−1.1% vs close), KO (−1.1%) and LIN (−0.4%) are softer pre-open on thin prints. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅); no hwm moved overnight. Nothing at S2 (−7%) or S3 (+15%). Drawdown −0.17% from the $100,428.38 peak (D5 trigger ≤ $90,385.54). Wed 11/11 is not a D3 day, but **C2 is 8/8**, so no entries unless a stop fills.

### EOD snapshot (2026-11-10 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 236.11 | $2,361.10 | +$1.00 | +0.04% | +$9.90 | 7 | 219.49 | 214.61 (238.45) |
| ELV | 429.65 | $2,148.25 | +$19.00 | +0.89% | +$57.00 | 7 | 396.04 | 403.69 (448.54) |
| MMM | 189.37 | $2,651.18 | +$159.88 | +6.42% | +$10.36 | 7 | 165.49 | 177.21 (196.90) |
| MRK | 148.05 | $2,368.80 | −$12.32 | −0.52% | −$11.36 | 6 | 138.40 | 138.03 (153.37) |
| KO | 96.86 | $2,518.36 | +$54.53 | +2.21% | +$21.58 | 6 | 88.13 | 87.65 (97.39) |
| NOC | 548.61 | $2,194.44 | +$34.20 | +1.58% | +$38.16 | 4 | 502.26 | 498.12 (553.47) |
| CTAS | 225.28 | $2,478.08 | +$30.80 | +1.26% | +$23.32 | 1 | 206.91 | 202.98 (225.53) |
| LIN | 521.78 | $2,087.12 | +$29.96 | +1.46% | +$5.80 | 1 | 478.29 | 471.16 (523.51) |

Total unrealized +$317.05. Market value $18,807.33 (18.7% of equity); cash 81.3%. Open risk from close to trails ≈ $1,565 (1.56%). Day: account +$154.76 (+0.15%) vs SPY −0.37% / QQQ −0.58% on CPI day. The book made +$154.76 on ~$18.65k (≈ +0.83%), 7 of 8 green; ELV (+$57.00) and NOC (+$38.16) led, MRK (−$11.36) was the only loser. Nothing at S2 (−7%) or S3 (+15%); MRK (−0.52%) is the weakest, MMM (+6.42%) the strongest. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅); NOC, CTAS and LIN hwms ratcheted again after midday. Days held counts trading days including the entry day.

### Midday snapshot (2026-11-10 17:45 UTC, 12:45 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 235.39 | −$6.20 | −0.26% | 219.49 | 214.61 (238.45) |
| ELV | 424.33 | −$7.60 | −0.36% | 396.04 | 403.69 (448.54) |
| MMM | 189.15 | +$156.80 | +6.29% | 165.49 | 177.21 (196.90) |
| MRK | 146.91 | −$30.56 | −1.28% | 138.40 | 138.03 (153.37) |
| KO | 96.86 | +$54.53 | +2.21% | 88.13 | 87.65 (97.39) |
| NOC | 552.96 | +$51.58 | +2.39% | 502.26 | 497.66 (552.96) |
| CTAS | 225.22 | +$30.14 | +1.23% | 206.91 | 202.77 (225.30) |
| LIN | 523.05 | +$35.04 | +1.70% | 478.29 | 471.16 (523.51) |

Total unrealized +$283.73. Intraday P&L vs Mon close equity ($100,162.25): +$121.44 (+0.12%), so D1 is clear. Drawdown −0.14% from the $100,428.38 peak, so D5 is clear. No position is at S2 (−7%) or S3 (+15%); MRK (−1.28%) is the weakest, MMM (+6.29%) the strongest. All 8 GTC 10% trailing stops are live (status `new`, S4 ✅); NOC, CTAS and LIN hwms ratcheted since the premarket. No actions taken (CPI D3 blackout; no entries in midday regardless).

### Premarket snapshot (2026-11-10 11:09 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 234.60 | −$14.10 | −0.60% | 219.49 | 214.61 (238.45) |
| ELV | 418.25 | −$38.00 | −1.79% | 396.04 | 403.69 (448.54) |
| MMM | 188.63 | +$149.52 | +6.00% | 165.49 | 177.21 (196.90) |
| MRK | 149.50 | +$10.88 | +0.46% | 138.40 | 138.03 (153.37) |
| KO | 96.00 | +$32.17 | +1.31% | 88.13 | 87.65 (97.39) |
| NOC | 540.66 | +$2.40 | +0.11% | 502.26 | 489.53 (543.92) |
| CTAS | 223.16 | +$7.48 | +0.31% | 206.91 | 202.01 (224.46) |
| LIN | 520.71 | +$25.68 | +1.25% | 478.29 | 471.08 (523.42) |

Total unrealized +$176.03. ELV/MMM/CTAS show Monday's close (no pre-open prints). All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅); no hwm moved overnight. Nothing at S2 (−7%) or S3 (+15%). Drawdown −0.25% from the $100,428.38 peak, so D5 is clear. **Tue 11/10 is CPI → D3 blackout**, and C2 is 8/8, so no entries today.

### EOD snapshot (2026-11-09 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 235.12 | $2,351.20 | −$8.90 | −0.38% | +$48.70 | 6 | 219.49 | 214.61 (238.45) |
| ELV | 418.25 | $2,091.25 | −$38.00 | −1.78% | −$36.85 | 6 | 396.04 | 403.69 (448.54) |
| MMM | 188.63 | $2,640.82 | +$149.52 | +6.00% | +$48.72 | 6 | 165.49 | 177.21 (196.90) |
| MRK | 148.76 | $2,380.16 | −$0.96 | −0.04% | +$32.48 | 5 | 138.40 | 138.03 (153.37) |
| KO | 95.98 | $2,495.48 | +$31.65 | +1.29% | +$8.06 | 5 | 88.13 | 87.65 (97.39) |
| NOC | 539.07 | $2,156.28 | −$3.96 | −0.18% | +$56.24 | 3 | 502.26 | 489.53 (543.92) |
| CTAS | 223.16 | $2,454.76 | +$7.48 | +0.31% | +$7.48 (from fill) | 0 | 206.91 | 202.01 (224.46) |
| LIN | 516.38 | $2,065.52 | +$8.36 | +0.41% | +$8.36 (from fill) | 0 | 478.29 | 471.08 (523.42) |

Total unrealized +$145.19. Market value $18,635.47 (18.6% of equity); cash 81.4%. Open risk from close to trails ≈ $1,438 (1.44%). Day: account +$173.19 (+0.17%) vs SPY +2.36% / QQQ +3.42% in a broad risk-on rebound. The six names held overnight made +$157.35 (≈ +1.13% of their ~$13.9k value), half of SPY's move; ELV (−$36.85) was the only loser. Nothing at S2 (−7%) or S3 (+15%); ELV (−1.78%) is the weakest, MMM (+6.00%) the strongest. All 8 GTC 10% trailing stops live (status `new`, S1/S4 ✅); CTAS and LIN hwms ratcheted after midday.

### Midday snapshot (2026-11-09 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 232.97 | −$30.40 | −1.29% | 219.49 | 214.61 (238.45) |
| ELV | 423.42 | −$12.15 | −0.57% | 396.04 | 403.69 (448.54) |
| MMM | 188.19 | +$143.36 | +5.75% | 165.49 | 177.21 (196.90) |
| MRK | 147.53 | −$20.72 | −0.87% | 138.40 | 138.03 (153.37) |
| KO | 95.78 | +$26.32 | +1.07% | 88.13 | 87.65 (97.39) |
| NOC | 539.51 | −$2.20 | −0.10% | 502.26 | 489.53 (543.92) |
| CTAS | 222.51 | +$0.33 | +0.01% | 206.91 | 200.93 (223.26) |
| LIN | 521.46 | +$28.68 | +1.39% | 478.29 | 469.45 (521.61) |

Total unrealized +$133.22. Intraday P&L vs Fri close equity ($99,971.97): +$161.22 (+0.16%), so D1 is clear. Drawdown −0.29% from the $100,428.38 peak, so D5 is clear. No position is at S2 (−7%) or S3 (+15%); DHR (−1.29%) is the weakest, MMM (+5.75%) the strongest. All 8 GTC 10% trailing stops are live (status `new`, S4 ✅); NOC, CTAS and LIN hwms ratcheted up since the open. No actions taken.

### Open-routine snapshot (2026-11-09 14:37 UTC = 09:37 ET, Alpaca live marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 230.07 | −$59.40 | −2.52% | 219.49 | 214.61 (238.45) |
| ELV | 425.69 | −$0.80 | −0.04% | 396.04 | 403.69 (448.54) |
| MMM | 185.98 | +$112.42 | +4.51% | 165.49 | 177.21 (196.90) |
| MRK | 146.84 | −$31.76 | −1.33% | 138.40 | 138.03 (153.37) |
| KO | 95.36 | +$15.53 | +0.63% | 88.13 | 87.65 (97.39) |
| NOC | 526.18 | −$55.52 | −2.57% | 502.26 | 485.75 (539.72) |
| CTAS | 222.21 | −$3.02 | −0.12% | 206.91 | 199.98 (222.21) |
| LIN | 514.01 | −$1.10 | −0.05% | 478.29 | 462.52 (513.91) |

Total unrealized −$23.65. Intraday vs Fri close equity ($99,971.97): +$5.77, so D1 is clear. Drawdown −0.45% from peak, so D5 is clear. **2 entries today (CTAS, LIN)**; SPGI rejected on the volume gate; UNP not taken (C2 would exceed 8). C1 2/3, C2 8/8. All 8 GTC 10% trailing stops live (S1/S4 ✅). Sector mix: health care 3 (DHR/ELV/MRK), industrials 2 (MMM/CTAS), staples 1 (KO), defense 1 (NOC), materials 1 (LIN).

### Premarket snapshot (2026-11-09 11:13 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 230.25 | −$57.60 | −2.44% | 219.49 | 214.61 (238.45) |
| ELV | 425.62 | −$1.15 | −0.05% | 396.04 | 403.69 (448.54) |
| MMM | 186.29 | +$116.76 | +4.69% | 165.49 | 177.21 (196.90) |
| MRK | 148.99 | +$2.72 | +0.11% | 138.40 | 138.03 (153.37) |
| KO | 96.26 | +$38.93 | +1.58% | 88.13 | 87.65 (97.39) |
| NOC | 528.57 | −$45.96 | −2.13% | 502.26 | 485.75 (539.72) |

Total unrealized +$54.10. DHR/ELV show Friday's close (no pre-open prints). All 6 GTC 10% trailing stops are live (status `new`, S1/S4 ✅); no hwm moved. Nothing at S2 (−7%) or S3 (+15%). Drawdown −0.37% from the $100,428.38 peak, so D5 is clear. Mon 11/9 is an entry day (C1 0/3, C2 6/8 → max 2). **Tue 11/10 is CPI → D3 blackout.**

### EOD snapshot (2026-11-06 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|---|
| DHR | 230.25 | $2,302.50 | −$57.60 | −2.44% | +$39.10 | 5 | 219.49 | 214.61 (238.45) |
| ELV | 425.62 | $2,128.10 | −$1.15 | −0.05% | −$31.90 | 5 | 396.04 | 403.69 (448.54) |
| MMM | 183.67 | $2,571.38 | +$80.08 | +3.21% | −$57.40 | 5 | 165.49 | 177.21 (196.90) |
| MRK | 146.77 | $2,348.32 | −$32.80 | −1.38% | −$2.72 | 4 | 138.40 | 138.03 (153.37) |
| KO | 95.69 | $2,487.94 | +$24.11 | +0.98% | −$1.04 | 4 | 88.13 | 87.65 (97.39) |
| NOC | 525.01 | $2,100.04 | −$60.20 | −2.79% | −$0.96 | 2 | 502.26 | 485.75 (539.72) |

Total unrealized −$47.56. Market value $13,938.28 (13.9% of equity); cash 86.1%. Open risk from close to trails ≈ $862 (0.86%). The book fell −$54.92 (−0.39% of its market value) while SPY rose +0.27%. MMM (−$57.40, now 6.7% off its 196.90 hwm) and ELV (−$31.90) did the damage; DHR bounced +$39.10. Nothing at S2 (−7%) or S3 (+15%). NOC (−2.79%) and DHR (−2.44%) are the weakest. All 6 GTC 10% trailing stops are live (status `new`, S1/S4 ✅); no hwm moved today.

### Midday snapshot (2026-11-06 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 228.74 | −$72.70 | −3.08% | 219.49 | 214.61 (238.45) |
| ELV | 429.53 | +$18.40 | +0.86% | 396.04 | 403.69 (448.54) |
| MMM | 186.91 | +$125.44 | +5.04% | 165.49 | 177.21 (196.90) |
| MRK | 147.00 | −$29.12 | −1.22% | 138.40 | 138.03 (153.37) |
| KO | 96.11 | +$35.03 | +1.42% | 88.13 | 87.65 (97.39) |
| NOC | 525.92 | −$56.56 | −2.62% | 502.26 | 485.75 (539.72) |

Total unrealized +$20.49. Intraday P&L vs Thu close equity ($100,007.33): +$12.87 (+0.01%), so D1 is clear. Drawdown −0.27% from peak ($100,294.01), so D5 is clear. No position is at S2 (−7%) or S3 (+15%). DHR (−3.08%) is the weakest, 3.9 pts from S2. All 6 GTC 10% trailing stops are live (status `new`, S4 ✅). No actions taken.

### Open-routine snapshot (2026-11-06 14:35 UTC = 09:35 ET, Alpaca live marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 225.42 | −$105.90 | −4.49% | 219.49 | 214.61 (238.45) |
| ELV | 425.84 | −$0.05 | −0.00% | 396.04 | 403.69 (448.54) |
| MMM | 184.17 | +$87.01 | +3.49% | 165.49 | 177.21 (196.90) |
| MRK | 145.51 | −$53.04 | −2.23% | 138.40 | 138.03 (153.37) |
| KO | 94.03 | −$19.05 | −0.77% | 88.13 | 87.65 (97.39) |
| NOC | 513.40 | −$106.63 | −4.94% | 502.26 | 485.75 (539.72) |

Total unrealized −$197.66. Intraday vs Thu close equity: −$205.02 (−0.21%), so D1 is clear. Drawdown −0.49% from peak, so D5 is clear. All 6 GTC 10% trailing stops are live (status `new`, S1/S4 ✅). NOC is now the closest to S2 (−4.94%, 2.06 pts away), then DHR (−4.49%). **No entries:** NFP D3 blackout and C1 3/3. Nothing queued for today.

### Premarket snapshot (2026-11-06 11:20 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | S2 (−7%) | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|
| DHR | 226.34 | −$96.70 | −4.10% | 219.49 | 214.61 (238.45) |
| ELV | 432.00 | +$30.75 | +1.44% | 396.04 | 403.69 (448.54) |
| MMM | 185.00 | +$98.70 | +3.96% | 165.49 | 177.21 (196.90) |
| MRK | 144.80 | −$64.32 | −2.70% | 138.40 | 138.03 (153.37) |
| KO | 94.25 | −$13.33 | −0.54% | 88.13 | 87.65 (97.39) |
| NOC | 523.58 | −$65.92 | −3.05% | 502.26 | 485.75 (539.72) |

Total unrealized −$110.82. All 6 GTC 10% trailing stops are live (status `new`, S1/S4 ✅); no hwm moved overnight. Nothing at S2 (−7%) or S3 (+15%). DHR is the closest to S2 (2.9 pts away), then NOC (3.95 pts) and MRK (4.3 pts). Open risk from marks to trails ≈ $799 (0.80%). Pre-open marks for KO/MMM/MRK are ~1.5% under Thu's close on thin IEX prints; don't over-read them. Drawdown −0.40% from peak, so D5 is clear. Today is the NFP D3 blackout and C1 is 3/3, so no entries.

### EOD snapshot (2026-11-05 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 226.34 | $2,263.40 | −$96.70 | −4.10% | −$85.90 | 4 | 214.61 (238.45) |
| ELV | 432.00 | $2,160.00 | +$30.75 | +1.44% | −$10.90 | 4 | 403.69 (448.54) |
| MMM | 187.77 | $2,628.78 | +$137.48 | +5.52% | −$86.52 | 4 | 177.21 (196.90) |
| MRK | 146.94 | $2,351.04 | −$30.08 | −1.26% | −$54.72 | 3 | 138.03 (153.37) |
| KO | 95.75 | $2,489.50 | +$25.67 | +1.04% | −$1.30 | 3 | 87.65 (97.39) |
| NOC | 525.25 | $2,101.00 | −$59.24 | −2.74% | −$0.40 | 1 | 485.75 (539.72) |

Total unrealized +$7.88. Market value $13,993.72 (14.0% of equity); cash 86.0%. Open risk from close to trails ≈ $918 (0.92%). The book fell −1.68% on its own market value while SPY fell −4.34% (AI/chip selloff, Nasdaq ~−5.5%). No position is at S2 (−7%) or S3 (+15%). DHR is the weakest at −4.10% (S2 = 219.49, 2.9 pts away).

### Midday snapshot (2026-11-05 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Alpaca trail stop (hwm) |
|---|---|---|---|---|
| DHR | 228.41 | −$76.00 | −3.22% | 214.61 (238.45) |
| ELV | 429.82 | +$19.85 | +0.93% | 403.69 (448.54) |
| MMM | 189.93 | +$167.72 | +6.73% | 177.21 (196.90) |
| MRK | 149.44 | +$9.92 | +0.42% | 138.03 (153.37) |
| KO | 95.91 | +$29.83 | +1.21% | 87.65 (97.39) |
| NOC | 521.75 | −$73.26 | −3.39% | 485.75 (539.72) |

Total unrealized +$78.06. Intraday P&L vs Wed close equity ($100,247.59): −$169.56 (−0.17%), so D1 is clear. Drawdown −0.22% from peak ($100,294.01), so D5 is clear. No position is at S2 (−7%) or S3 (+15%). DHR (−3.22%) and NOC (−3.39%) are the weakest, both more than 3.5 pts from S2. All 6 GTC 10% trailing stops are live (S4 ✅). No actions taken.

### Premarket snapshot (2026-11-05 11:15 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | Alpaca trail stop (hwm) |
|---|---|---|---|---|
| DHR | 234.93 | −$10.80 | −0.46% | 213.05 (236.72) |
| ELV | 437.00 | +$55.75 | +2.62% | 394.17 (437.97) |
| MMM | 194.18 | +$227.22 | +9.12% | 175.29 (194.77) |
| MRK | 151.85 | +$48.48 | +2.04% | 135.36 (150.40) |
| KO | 96.67 | +$49.59 | +2.01% | 86.90 (96.56) |
| NOC | 521.01 | −$76.20 | −3.53% | 484.78 (538.65) |

Total unrealized +$294.04. All 6 GTC 10% trailing stops are live (S1/S4 ✅). None at S2 (−7%) or S3 (+15%). NOC is the weakest (−3.53%, 3.47 pts from S2). Drawdown 0.00% (new peak), so D5 is clear.

### EOD snapshot (2026-11-04 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Day chg $ | Days held | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|---|
| DHR | 234.93 | $2,349.30 | −$10.80 | −0.46% | +$48.20 | 3 | 213.05 (236.72) |
| ELV | 431.82 | $2,159.10 | +$29.85 | +1.40% | +$90.35 | 3 | 394.17 (437.97) |
| MMM | 193.95 | $2,715.30 | +$224.00 | +8.99% | +$236.60 | 3 | 175.29 (194.77) |
| MRK | 150.36 | $2,405.76 | +$24.64 | +1.04% | +$91.04 | 2 | 135.36 (150.40) |
| KO | 95.93 | $2,494.18 | +$30.35 | +1.23% | +$29.38 | 2 | 86.90 (96.56) |
| NOC | 525.35 | $2,101.40 | −$58.84 | −2.72% | −$58.84 (from fill) | 0 | 484.78 (538.65) |

Total unrealized +$239.20. Market value $14,225.04 (14.2% of equity); cash 85.8%. Open risk from close to trails ≈ $1,306 (1.30%). Health care (DHR/ELV/MRK) is 48.6% of deployed capital. No position at S2 (−7%) or S3 (+15%); MMM closest at +8.99%.

### EOD snapshot (2026-11-03 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Days held | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 230.11 | $2,301.10 | −$59.00 | −2.50% | 2 | 213.05 (236.72) |
| ELV | 413.75 | $2,068.75 | −$60.50 | −2.84% | 2 | 384.09 (426.77) |
| MMM | 177.05 | $2,478.70 | −$12.60 | −0.51% | 2 | 162.10 (180.11) |
| MRK | 144.67 | $2,314.72 | −$66.40 | −2.79% | 1 | 134.46 (149.40) |
| KO | 94.80 | $2,464.80 | +$0.97 | +0.04% | 1 | 86.63 (96.26) |

Total unrealized −$197.53. Market value $11,628.07 (11.7% of equity). Open risk to stops ≈ $904 (0.91%). Open positions 5/8 (C2). All 5 GTC 10% trailing stops are live (S1/S4 ✅). Health care (DHR/ELV/MRK) is 57% of deployed capital.

### Midday snapshot (2026-11-03 17:42 UTC, 12:42 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Alpaca trail stop (hwm) |
|---|---|---|---|---|
| DHR | 231.31 | −$47.00 | −1.99% | 213.05 (236.72) |
| ELV | 414.43 | −$57.10 | −2.68% | 384.09 (426.77) |
| MMM | 176.57 | −$19.39 | −0.78% | 162.10 (180.11) |
| MRK | 144.56 | −$68.24 | −2.87% | 134.46 (149.40) |
| KO | 94.99 | +$5.78 | +0.24% | 86.63 (96.26) |

Total unrealized −$185.95. Intraday P&L vs Mon close equity ($99,884.46): −$70.43 (−0.07%), so D1 is clear. Drawdown −0.19% from peak, so D5 is clear. No position is at S2 (−7%) or S3 (+15%). All 5 GTC 10% trailing stops are live (S4 ✅). No actions taken.

### Open-routine snapshot (2026-11-03 13:36 UTC = 08:36 ET, pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | Alpaca trail stop (hwm) |
|---|---|---|---|
| DHR | 226.55 | −$94.60 | −4.01% | 213.05 (236.72) |
| ELV | 411.50 | −$71.75 | −3.37% | 384.09 (426.77) |
| MMM | 178.47 | +$7.28 | +0.29% | 162.10 (180.11) |
| MRK | 147.25 | −$25.12 | −1.06% | 134.46 (149.40) |
| KO | 94.82 | +$1.49 | +0.06% | 86.63 (96.26) |

Total unrealized −$182.70. Equity $99,817.28, drawdown −0.18% from peak (D5 clear). All 5 GTC 10% trailing stops are live (S1/S4 ✅). No entries today (none queued).

### Premarket snapshot (2026-11-03 11:08 UTC, Alpaca pre-open marks)

| Ticker | Current | Unrealized P&L | % from entry | Alpaca trail stop (hwm) |
|---|---|---|---|---|
| DHR | 227.97 | −$80.40 | −3.41% | 213.05 (236.72) |
| ELV | 413.36 | −$62.45 | −2.93% | 384.09 (426.77) |
| MMM | 177.50 | −$6.30 | −0.25% | 162.10 (180.11) |
| MRK | 147.53 | −$20.64 | −0.87% | 134.46 (149.40) |
| KO | 95.22 | +$11.89 | +0.48% | 86.63 (96.26) |

Total unrealized −$157.90. All 5 GTC 10% trailing stops are live (S1/S4 ✅). None are near S2 (−7%) or S3 (+15%).

### EOD snapshot (2026-11-02 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Days held | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 227.97 | $2,279.70 | −$80.40 | −3.41% | 1 | 213.05 (236.72) |
| ELV | 413.60 | $2,068.00 | −$61.25 | −2.88% | 1 | 384.09 (426.77) |
| MMM | 178.36 | $2,497.04 | +$5.74 | +0.23% | 1 | 162.10 (180.11) |
| MRK | 148.30 | $2,372.80 | −$8.32 | −0.35% | 0 | 134.46 (149.40) |
| KO | 95.83 | $2,491.58 | +$27.75 | +1.13% | 0 | 86.63 (96.26) |

Total unrealized −$116.48. Deployed $11,709.12 (11.7% of equity). Open risk to stops ≈ $985 (0.99%). Open positions 5/8 (C2).

### Midday snapshot (2026-11-02 17:56 UTC, 12:56 ET, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Alpaca trail stop (hwm) |
|---|---|---|---|---|
| DHR | 229.59 | −$64.20 | −2.72% | 213.05 (236.72) |
| ELV | 412.80 | −$65.28 | −3.07% | 384.09 (426.77) |
| MMM | 178.46 | +$7.14 | +0.29% | 162.10 (180.11) |
| MRK | 148.56 | −$4.24 | −0.18% | 134.27 (149.19) |
| KO | 95.47 | +$18.26 | +0.74% | 86.02 (95.58) |

Total unrealized −$108.32. Intraday P&L vs Fri close equity: +$8.93 (+0.01%), so D1 is clear. Drawdown −0.11% from peak, so D5 is clear. No position is at S2 (−7%) or S3 (+15%). All 5 GTC 10% trailing stops are live (S4 ✅).

### Premarket snapshot (2026-11-02 11:20 UTC, Alpaca marks)

| Ticker | Current | Unrealized P&L | % from entry | Alpaca trail stop (hwm) |
|---|---|---|---|---|
| DHR | 232.23 | −$37.80 | −1.60% | 213.05 (236.72) |
| ELV | 421.02 | −$24.15 | −1.13% | 384.09 (426.77) |
| MMM | 174.58 | −$47.18 | −1.89% | 160.91 (178.79) |

Total unrealized −$109.13. All 3 GTC trailing stops are live (S1/S4 ✅). None are near S2 (−7%) or S3 (+15%).

### EOD snapshot (2026-10-30 close)

| Ticker | Close | Value | Unrealized P&L | % from entry | Days held | Alpaca trail stop (hwm) |
|---|---|---|---|---|---|---|
| DHR | 232.23 | $2,322.30 | −$37.80 | −1.60% | 0 | 213.05 (236.72) |
| ELV | 420.07 | $2,100.35 | −$28.90 | −1.36% | 0 | 384.09 (426.77) |
| MMM | 174.17 | $2,438.38 | −$52.92 | −2.12% | 0 | 160.91 (178.79) |

Total unrealized −$119.62. Deployed $6,861.03 (6.9% of equity). Open risk to stops ≈ $678 (0.68%). Open positions 3/8 (C2).

## Today's P&L (2026-11-25 close — stale; see Account section for current)

- Today open equity (last_equity): $100,035.07 → close equity: $100,045.98
- Daily return: +0.01% (+$10.91)
- SPY daily return: −0.30% (718.91 → 716.735, IEX); QQQ −0.66%
- **Excess vs SPY: +0.31%**
- Realized P&L today: $0 (one entry: CL 25 @ 99.30; no exits)
- Drawdown from peak: −0.43% (D5 threshold −10%)
- D1 daily loss cap: +0.01% > −2% → not breached
- WTD (since Fri 11/20 close $99,499.14): +0.55% vs SPY +3.77% → −3.22%; D4 → `weekly_defensive: NO`

## Prior day P&L (2026-11-24 close)

- Close equity $100,027.20, daily +0.28% vs SPY −0.51% → +0.79% excess (see 11/24 EOD snapshot)

## Prior day P&L (2026-11-23 close)

- Close equity $99,749.96, daily +0.24% vs SPY +4.62% → −4.37% excess (see 11/23 EOD snapshot)

## Prior day P&L (2026-11-20 close)

- Today open equity (last_equity): $99,606.76 → close equity: $99,499.14
- Daily return: −0.11% (−$107.62)
- SPY daily return: −3.51% (715.84 → 690.68, IEX); QQQ −5.48%
- **Excess vs SPY: +3.40%**
- Realized P&L today: $0 (no fills)
- Drawdown from peak: −0.97% (D5 threshold −10%)
- D1 daily loss cap: −0.11% > −2% → not breached

## Week closed Fri 11/20 (Fri 11/13 close → Fri 11/20 close)

- Week return: −0.80% ($100,299.56 → $99,499.14)
- SPY week return: −8.43% (754.27 → 690.68, IEX)
- Excess vs SPY: +7.63%
- D4 weekly loss check: −0.80% > −5% → `weekly_defensive: NO`
- Week of 11/23 starts with C1 0/3, C2 5/8

## Prior day P&L (2026-11-19 close)

- Close equity $99,612.15, daily −0.16% vs SPY −1.98% → +1.83% excess (see 11/19 EOD snapshot)

## Prior day P&L (2026-11-18 close)

- Today open equity (last_equity): $100,049.49 → close equity: $99,766.32
- Daily return: −0.28% (−$283.17)
- SPY daily return: −0.28% (732.41 → 730.33, IEX)
- Excess vs SPY: +0.00%
- Realized P&L today: −$284.37 (ELV −$111.25, MRK −$173.12)
- Drawdown from peak: −0.71% (D5 threshold −10%)
- D1 daily loss cap: −0.28% > −2% → not breached

## Week to date as of Wed 11/18 (since Fri 11/13 close)

- WTD return: −0.53% ($100,299.56 → $99,766.32)
- SPY WTD: −3.17% (754.27 → 730.33)
- Excess vs SPY: +2.64%
- D4 weekly loss check: −0.53% > −5% → `weekly_defensive: NO`

## Prior day P&L (2026-11-17 close)

- Today open equity: $100,223.74 (Alpaca last_equity) → close equity: $100,064.43
- Daily return: −0.16% (−$159.31)
- SPY daily return: −1.03% (740.04 → 732.41, IEX); QQQ −0.72% (661.80 → 657.06)
- **Excess vs SPY: +0.87%**
- Drawdown from peak: −0.41% (vs $100,475.28; D5 threshold −10%)
- D1 daily loss cap: −0.16% > −2% → not breached

## Week to date as of Tue 11/17 (superseded)

- Week return: −0.24% ($100,299.56 → $100,064.43)
- SPY week return: −2.90% (754.27 → 732.41)
- Excess vs SPY: +2.66%
- D4 weekly loss check: −0.24% > −5% → `weekly_defensive: NO`
- New entries this week: 0/3

## Prior day P&L (2026-11-16 close)

- Today open equity: $100,298.83 (Alpaca last_equity) → close equity: $100,229.15
- Daily return: −0.07% (−$69.68)
- SPY daily return: −1.89% (754.27 → 740.04, IEX); QQQ −2.68% (680.01 → 661.80)
- **Excess vs SPY: +1.82%**
- Drawdown from peak: −0.24% (vs $100,475.28; D5 threshold −10%)
- D1 daily loss cap: −0.07% > −2% → not breached

## Week to date as of Mon 11/16 (superseded)

- Week return: −0.07% ($100,299.56 → $100,229.15)
- SPY week return: −1.89% (754.27 → 740.04)
- Excess vs SPY: +1.82%
- D4 weekly loss check: −0.07% > −5% → `weekly_defensive: NO`
- New entries this week: 0/3

## Prior day P&L (2026-11-13 close)

- Today open equity: $100,261.98 (Alpaca last_equity) → close equity: $100,299.56
- Daily return: +0.04% (+$37.58)
- SPY daily return: −0.38% (757.16 → 754.27, IEX)
- **Excess vs SPY: +0.42%**
- Drawdown from peak: −0.13% (vs $100,428.38; D5 threshold −10%)
- D1 daily loss cap: +0.04% > −2% → not breached

## Week (Fri 11/6 close → Fri 11/13 close)

- Week return: +0.35% (prior Friday close equity $99,952.41 → $100,299.56)
- SPY week return: +2.57% (735.40 → 754.27)
- Excess vs SPY: −2.22%
- D4 weekly loss check: +0.35% > −5% → `weekly_defensive: NO`
- New entries this week: 2/3 (CTAS, LIN on 11/9)

## Prior day P&L (2026-11-12 close)

- Today open equity: $100,356.10 (Alpaca last_equity) → close equity: $100,266.06
- Daily return: −0.09% (−$90.04)
- SPY daily return: −0.35% (759.80 → 757.16, IEX)
- **Excess vs SPY: +0.26%**
- Drawdown from peak: −0.16% (vs $100,428.38; D5 threshold −10%)
- D1 daily loss cap: −0.09% > −2% → not breached

## Week to date as of Thu 11/12 (superseded)

- Week return: +0.31% (prior Friday close equity $99,952.41 → $100,266.06)
- SPY week return: +2.96% (735.40 → 757.16)
- Excess vs SPY: −2.65%
- D4 weekly loss check: +0.31% > −5% → `weekly_defensive: NO`

## Prior day P&L (2026-11-11 close)

- Today open equity: $100,318.31 (Alpaca last_equity) → close equity: $100,356.36
- Daily return: +0.04% (+$38.05)
- SPY daily return: +1.32% (749.93 → 759.80, IEX)
- **Excess vs SPY: −1.28%**
- Drawdown from peak: −0.07% (vs $100,428.38; D5 threshold −10%)
- D1 daily loss cap: +0.04% > −2% → not breached

## Week to date as of Wed 11/11 (superseded)

- Week return: +0.40% (prior Friday close equity $99,952.41 → $100,356.36)
- SPY week return: +3.32% (735.40 → 759.80)
- Excess vs SPY: −2.92%
- D4 weekly loss check: +0.40% > −5% → `weekly_defensive: NO`

## Prior day P&L (2026-11-10 close)

- Today open equity: $100,162.25 (Alpaca last_equity) → close equity: $100,317.01
- Daily return: +0.15% (+$154.76)
- SPY daily return: −0.37% (752.72 → 749.93, IEX)
- **Excess vs SPY: +0.52%**
- Drawdown from peak: −0.11% (vs $100,428.38; D5 threshold −10%)
- D1 daily loss cap: +0.15% > −2% → not breached

## Week to date as of Tue 11/10 (superseded)

- Week return: +0.36% (prior Friday close equity $99,952.41 → $100,317.01)
- SPY week return: +1.98% (735.40 → 749.93)
- Excess vs SPY: −1.61%
- D4 weekly loss check: +0.36% > −5% → `weekly_defensive: NO`
- Since the 11/4 close (before the 11/5 selloff): account +0.08% ($100,239.18 → $100,317.01) vs SPY −2.19% (766.73 → 749.93) → +2.27% excess over the full drop-and-rebound

## Prior day P&L (2026-11-09 close)

- Today open equity: $99,971.97 (Alpaca last_equity) → close equity: $100,145.16
- Daily return: +0.17% (+$173.19)
- SPY daily return: +2.36% (735.40 → 752.72, IEX)
- **Excess vs SPY: −2.18%**
- Drawdown from peak: −0.28% (vs $100,428.38; D5 threshold −10%)
- D1 daily loss cap: +0.17% > −2% → not breached

## Week to date as of Mon 11/9 (superseded)

- Week return: +0.19% (prior Friday close equity $99,952.41 → $100,145.16; +0.17% vs Alpaca's $99,971.97)
- SPY week return: +2.36% (735.40 → 752.72)
- Excess vs SPY: −2.16%
- D4 weekly loss check: +0.19% > −5% → `weekly_defensive: NO`
- Since the 11/4 close (before the 11/5 selloff): account −0.09% ($100,239.18 → $100,145.16) vs SPY −1.83% (766.73 → 752.72) → +1.74% excess over the full drop-and-rebound

## Prior day P&L (2026-11-06 close)

- Today open equity: $100,007.33 (Alpaca last_equity) → close equity: $99,952.41
- Daily return: −0.05% (−$54.92)
- SPY daily return: +0.27% (733.43 → 735.40, IEX)
- **Excess vs SPY: −0.32%**
- Drawdown from peak: −0.34% (vs $100,294.01; D5 threshold −10%)
- D1 daily loss cap: −0.05% > −2% → not breached

## Week (since Fri 10/30 close) — week closed

- Week return: +0.07% (prior Friday close equity $99,882.75 → $99,952.41)
- SPY week return: −2.69% (755.72 → 735.40)
- Excess vs SPY: +2.76%
- D4 weekly loss check: +0.07% > −5% → `weekly_defensive: NO`
- Prior Friday close for the 11/9 week: **$99,952.41**

## Prior day P&L (2026-11-05 close)

- Today open equity: $100,247.59 (Alpaca last_equity) → close equity: $100,007.85
- Daily return: −0.24% (−$239.74)
- SPY daily return: −4.34% (766.73 → 733.43, IEX)
- **Excess vs SPY: +4.10%**
- Drawdown from peak: −0.29% (vs $100,294.01; D5 threshold −10%)
- D1 daily loss cap: −0.24% > −2% → not breached

## Week to date as of Thu 11/5 (superseded)

- Week return: +0.13% (prior Friday close equity $99,882.75 → $100,007.85)
- SPY week return: −2.95% (755.72 → 733.43)
- Excess vs SPY: +3.07%
- D4 weekly loss check: +0.13% > −5% → `weekly_defensive: NO`

## Prior day P&L (2026-11-04 close)

- Today open equity: $99,802.45 → close equity: $100,239.18
- Daily return: +0.44% (+$436.73)
- SPY daily return: +1.64% (754.38 → 766.73, IEX)
- Excess vs SPY: −1.20%
- Drawdown from peak: 0.00% (new peak; D5 threshold −10%)
- D1 daily loss cap: +0.44% > −2% → not breached

## Prior day P&L (2026-11-03 close)

- Today open equity: $99,884.46 → close equity: $99,802.45
- Daily return: −0.08% (−$82.01)
- SPY daily return: +0.31% (752.04 → 754.38, IEX)
- Excess vs SPY: −0.39%

## Prior day P&L (2026-11-02 close)

- Today open equity: $99,882.75 → close equity: $99,883.51
- Daily return: +0.00% (+$0.76)
- SPY daily return: −0.49% (755.72 → 752.04, IEX)
- Excess vs SPY: +0.49%
- Drawdown from peak: −0.12% (D5 threshold −10%)
- D1 daily loss cap: +0.00% > −2% → not breached

## Prior day P&L (2026-10-30 close)

- Today open equity: $100,000.00 → close equity: $99,880.38
- Daily return: −0.12%
- SPY daily return: −1.79% (769.49 → 755.72, IEX)
- Excess vs SPY: +1.67%
- Drawdown from peak: −0.12% (D5 threshold −10%)
- D1 daily loss cap: −0.12% > −2% → not breached

## Prior week (since Fri 10/23 close) — week closed

- Week return: −0.12% (prior Friday close equity $100,000.00)
- SPY week return: −0.54% (759.83 → 755.72)
- Excess vs SPY: +0.42%
- D4 weekly loss check: −0.12% > −5% → `weekly_defensive: NO`

## Week closed 2026-W53 (Thu 12/24 close → Thu 12/31 close; Fri 1/1 holiday) — weekly review

- Week return: −0.29% ($99,518.39 → $99,232.97, Alpaca official; EOD-logged $99,509.18 → $99,235.17 = −0.28%)
- SPY week return: −2.27% (740.23 → 723.41, SIP); QQQ −2.69%
- Excess vs SPY: +1.98% (grade B; ≈ +1.9 pts cash, book −1.73% with 7 of 7 red ≈ +0.1 pt; see `memory/weekly_review.md`)
- Realized this week: $0 (no exits). Entries: 0 (SPGI/JBL rejected on the volume gate all four sessions; 12/30 readings 0.99× / 0.00× found only on branch PR #75). Drawdown low $99,184.38 (Thu 12/31 17:45 UTC, −0.34% vs week start, −1.28% from peak)
- D4 weekly loss check: −0.29% > −5% → `weekly_defensive: NO`
- Week starting Mon 1/4: C1 resets to 0/3; C2 7/8. D4 measures vs $99,232.97 (Alpaca official 12/31 close). Fri 1/8 NFP = D3. Since inception −0.77% vs SPY −4.79% (+4.03%)

## Week closed 2026-W52 (Fri 12/18 close → Thu 12/24 close; Fri 12/25 holiday) — weekly review

- Week return: +0.23% ($99,286.45 → $99,518.39; Alpaca re-marked the 12/18 close to $99,277.89 → +0.24%)
- SPY week return: +1.76% (727.31 → 740.08, IEX); QQQ +0.44%
- Excess vs SPY: −1.52% (grade D; ≈ −1.5 pts cash, carried book +1.72% ≈ matched SPY; see `memory/weekly_review.md`)
- Realized this week: $0 (no exits). Entries: AVGO (Mon 12/21), RTX (Thu 12/24). Drawdown low $99,229.95 (Mon 12/21 17:15 UTC, −0.06% vs week start)
- D4 weekly loss check: +0.23% > −5% → `weekly_defensive: NO`
- Week starting Mon 12/28: C1 resets to 0/3; C2 7/8. D4 measures vs the $99,518.39 Thu 12/24 close (Alpaca official; EOD logged $99,509.18 before the re-mark). Since inception −0.48% vs SPY −2.60% (+2.12%)

## Week closed 2026-W49 (Fri 11/27 close → Fri 12/4 close) — weekly review

- Week return: −0.09% ($100,155.20 → $100,067.27)
- SPY week return: −0.10% (728.86 → 728.16, IEX); QQQ +0.58%
- Excess vs SPY: +0.01% (grade C; ≈ +0.08 pts cash, ≈ −0.07 pts selection; book −0.46%; see `memory/weekly_review.md`)
- Realized this week: $0 (no entries, no exits). Drawdown low $99,671.41 (Thu 12/3 09:30 ET, −0.48% vs week start)
- D4 weekly loss check: −0.09% > −5% → `weekly_defensive: NO`
- Week starting Mon 12/7: C1 resets to 0/3; C2 8/8. Since inception +0.07% vs SPY −4.17% (+4.24%)
- Next week: FOMC Wed 12/9 and CPI Thu 12/10 (D3); CTAS HSR timing agreement ends Fri 12/11, earnings Thu 12/17. NOC/TGT trails within 0.7%/1.3% of entry

## Week closed 2026-W48 (Fri 11/20 close → Fri 11/27 close) — weekly review

- Week return: +0.66% ($99,499.14 → $100,155.20)
- SPY week return: +5.53% (690.68 → 728.86, IEX); QQQ +6.73%
- Excess vs SPY: −4.87% (grade D; ≈ −4.6 pts from ~81–89% cash, ≈ −0.3 pts selection; book ≈ +3.8%; see `memory/weekly_review.md`)
- Realized this week: $0 (no exits). Entries: WMT, TGT (Mon), CL (Wed)
- D4 weekly loss check: +0.66% > −5% → `weekly_defensive: NO`
- Week starting Mon 11/30: C1 resets to 0/3; C2 8/8. Since inception +0.16% vs SPY −4.08% (+4.23%)
- **Mon 11/30 flag:** DHR (entry 10/30) reaches 30+ calendar days; STRATEGY exit #5 (flat ±3% for 30+ days) applies if it's ≥ 228.93 (closed 228.89, −3.02%). KO (entry 11/2) reaches 30 days Wed 12/2 (+3.19% now). No routine owns exit #5; see weekly review

## Week closed 2026-W47 (Fri 11/13 close → Fri 11/20 close) — weekly review

- Week return: −0.80% ($100,299.56 → $99,499.14)
- SPY week return: −8.43% (754.27 → 690.68, IEX); QQQ −10.33%
- Excess vs SPY: +7.63% (grade B; ≈ 6.85 pts from cash; book −4.26%; see `memory/weekly_review.md`)
- Realized this week: −$296.56 (ELV, MRK, MMM; 0/3, −0.43R avg)
- D4 weekly loss check: −0.80% > −5% → `weekly_defensive: NO`
- Week starting Mon 11/23: C1 resets to 0/3; C2 5/8. Since inception −0.50% vs SPY −9.10% (+8.60%)

## Week closed 2026-W46 (Fri 11/6 close → Fri 11/13 close) — weekly review

- Week return: +0.35% ($99,952.41 → $100,299.56)
- SPY week return: +2.57% (735.40 → 754.27, IEX)
- Excess vs SPY: −2.22% (grade D; see `memory/weekly_review.md`)
- D4 weekly loss check: +0.35% > −5% → `weekly_defensive: NO`
- Week starting Mon 11/16: C1 resets to 0/3; C2 still 8/8 → entries only if a stop fills

## New entries this week

- **Week of 12/14:** 0 / 3 (closed). C2 5/8 from 12/16 (three slots open); nothing passed F+T all week. Third straight zero-entry week.
- **Week of 12/28:** 0 / 3 (reset Mon 12/28; SPGI queued rank 1, JBL fallback). C2 7/8.
- **Week of 12/21:** 2 / 3 (closed) — AVGO Mon 12/21, RTX Thu 12/24 (Christmas Eve half day). C2 7/8.
- **Week of 11/30:** 0 / 3 (closed). C2 8/8 all week; no slot opened. Fri 12/4 D3 (NFP).
- **Week of 11/23:** 3 / 3 — WMT and TGT on Mon 11/23, CL on Wed 11/25. C2 8/8. No entries possible Fri 11/27.
- **Week of 11/16:** 0 / 3 (closed). C2 went 8/8 → 5/8 after the ELV/MRK (11/18) and MMM (11/19) trail stop-outs. The open routine placed nothing Thu 11/19 (UNP/TXN queued) or Fri 11/20 (TJX/WMT queued); outcome not logged either day.
- **Week of 11/9:** 2 / 3 — CTAS and LIN on Mon 11/9. C2 is 8/8, so no further entries until a position closes.
- Week of 11/2: 3 / 3 — MRK and KO on Mon 11/2, NOC on Wed 11/4.
- Prior week (10/26): 3/3, DHR, ELV, MMM (all 2026-10-30).
