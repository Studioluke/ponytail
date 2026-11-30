## Risk review Monday 2026-11-30

**Kill switch:** off
**Account:** ACTIVE, equity $100,003.22, day trades (5d) n/a, PDT flag n/a

### Limits
| Rule | Used | Limit |
|---|---|---|
| Daily loss | $-1.89 | -$6.00 |
| Losing trades today | 4 | 3 |
| Weekly loss | $-1.89 | -$15.00 |
| Risk per trade | max $0.75 today | $1.50 |
| Open positions | 0 now | 5 |
| Position size | max $59.76 today | $60.00 (20% of capital) |

### Trades today
| Symbol | Qty | Entry | Stop | Risk $ | P&L | R | Exit |
|---|---|---|---|---|---|---|---|
| DELL | 0.18 | 331.73 | 327.54 | 0.75 | -0.74 | -0.98 | stop |
| SNOW | 0.209 | 285.93 | 284.24 | 0.35 | -0.35 | -0.99 | stop |
| MU | 0.086 | 690.03 | 681.32 | 0.75 | -0.75 | -1.00 | stop |
| SH | 0.883 | 33.91 | 33.54 | 0.33 | -0.04 | -0.12 | trail |

### Since paper trading began
114 trades, P&L $3.78, win rate 29%, profit factor 1.13, average +0.04R, max drawdown $10.43 (3.48%), longest losing streak 15.

| Group | Trades | P&L | Win rate | Avg R |
|---|---|---|---|---|
| control | 6 | $-1.77 | 0% | -1.00R |
| core | 15 | $-1.75 | 40% | +0.00R |
| explore | 28 | $-4.80 | 32% | +0.00R |
| in_play | 4 | $4.79 | 50% | +0.46R |
| lasthalf | 12 | $-1.28 | 17% | -0.32R |
| noise | 14 | $1.52 | 29% | +0.18R |
| sip_orb | 35 | $7.07 | 29% | +0.30R |

Learning trades are the forced 11:00 ET trade at half risk on days with no entry.

**Risks taken knowingly (learning mode):** 29 trades, P&L $-3.66, win rate 28%, average -0.20R. Other trades average +0.12R.

### Strategy experiment (since 2026-11-05)
| Strategy | Live | Shadow | Win rate | Profit factor | Avg R | P&L (live) | Verdict |
|---|---|---|---|---|---|---|---|
| sip_orb | 35 | 28 | 29% | 2.00 | +0.43R | $7.07 | promote (more slots) |
| noise | 14 | 1 | 27% | 1.91 | +0.13R | $1.52 | testing (15/40) |
| lasthalf | 12 | 10 | 36% | 0.24 | -0.23R | $-1.28 | testing (22/40) |
| control | 6 | 10 | 25% | 0.19 | -0.64R | $-1.77 | testing (16/40) |
| sip_orb_wide | 0 | 45 | 49% | 2.18 | +0.56R | $0.00 | promote (more slots) |
| sip_orb_mkt | 0 | 5 | 20% | 0.53 | -0.13R | $0.00 | testing (5/40) |
| sip_orb_gapdn | 0 | 3 | 33% | 0.78 | +0.45R | $0.00 | testing (3/40) |
| noise_band | 0 | 2 | 50% | 21.76 | +1.16R | $0.00 | testing (2/40) |
| lasthalf_vwap | 0 | 1 | 100% | inf | +0.32R | $0.00 | testing (1/40) |

**sip_orb live only:** 35 trades, win rate 29%, PF 1.73, avg +0.30R, $7.07.
**sip_orb worst day (live+shadow):** 2026-11-17, -5.70R over 5 trades.
**sip_orb since promotion (2026-11-19):** 23 trades, avg +0.36R, 23/40.

Shadow trades are signals that got no slot, replayed on the day's bars. Promote at 40+ trades with PF above 1.2; retire at 40 trades with average R below 0.

**Breaches:**
- 2026-10-27 SOFI: entered with $1.53 risk, cap $1.50
- 2026-10-27 UPS: entered with $1.56 risk, cap $1.50
- 2026-11-17 NKE: lost -1.51R, stop did not hold

### Live-money gate
| Check | Pass | Value |
|---|---|---|
| At least 30 closed paper trades | yes | 114 |
| Profit factor at least 1.2 | no | 1.13 |
| Positive average R | yes | +0.04R |
| Max drawdown under 6% of capital | yes | 3.48% |
| No risk rule breaches | no | 3 |

**Same gate, 2026-11-05 onward:** At least 30 closed paper trades yes (67); Profit factor at least 1.2 yes (1.40); Positive average R yes (+0.04R); Max drawdown under 6% of capital yes (1.17%); No risk rule breaches no (1). Does not pass.

**Verdict:** stay on paper

