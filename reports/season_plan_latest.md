# FPL Season Plan — GW19

*Generated 2026-12-31 11:55 UTC — advisory only, no transfers executed*

---

## How the Bot Works

All predictions run locally — no external AI APIs are called. GitHub Actions fetches fresh FPL data every run, re-scores all players, and solves the MILP. Nothing is hardcoded between gameweeks.

**Scoring model:** FPL's own `ep_next` × P(start) × fixture-difficulty multiplier for the immediate GW. For subsequent GWs the base rate is a reliability-adjusted points-per-game — raw current-season PPG regressed toward a position / `ep_next` prior so a one- or two-game sample can't inflate the projection — then scaled by FDR. The result is a 6-GW forward projection per player, which the MILP uses to find the optimal squad and transfer.

**DEFCON:** The training data includes CBIT, recoveries, and tackles from 2025-26 onward. Players with consistently high defensive activity score higher on the DC model sub-head, so DEFCON potential is captured indirectly. FPL's own `ep_next` also includes the DEFCON bonus in its expected-points calculation (60% weight here), so it's partially accounted for. The bot does not predict threshold-crossing probability explicitly — that would require match-level simulation.

---

## Immediate Action — GW19

**Captain:** Barnes (5.98 xPts → 11.96 effective with double)  
**Vice:** Haaland (5.91 xPts)  
**Transfer:** OUT Mendy (£4.1m) → IN Elvedi (£4.5m)  
**Bank after:** £2.8m  
**FT next GW:** 1  

---

## Why the Bot Chose This Squad

### Starting XI

- **Tzolakis** (GKP, £4.8m): 4.23 xPts for GW19, ranked #2/13 among GKPs in candidate pool. Hull City fixture. P(start) 90%.
- **Bogle** (DEF, £4.9m): 3.34 xPts for GW19, ranked #17/45 among DEFs in candidate pool. Leeds fixture. P(start) 90%.
- **De Cuyper** (DEF, £5.9m): 4.33 xPts for GW19, ranked #3/45 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Elvedi** (DEF, £4.5m): 5.58 xPts for GW19, ranked #1/45 among DEFs in candidate pool. Leeds fixture. P(start) 90%.
- **Vuskovic** (DEF, £5.7m): 4.01 xPts for GW19, ranked #5/45 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Barnes** (MID, £6.8m) [**CAPTAIN**]: Highest projected return in the squad: 5.98 xPts (11.96 effective with captain double). Ranked #2/71 among MIDs in the 150-player candidate pool. Captain is always the highest-xPts player in the XI.
- **Groß** (MID, £6.4m): 4.54 xPts for GW19, ranked #8/71 among MIDs in candidate pool. Brighton fixture. P(start) 90%.
- **Manzambi** (MID, £6.4m): 5.58 xPts for GW19, ranked #3/71 among MIDs in candidate pool. Aston Villa fixture. P(start) 90%.
- **Szoboszlai** (MID, £6.9m): 4.34 xPts for GW19, ranked #11/71 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Wirtz** (MID, £8.0m): 4.47 xPts for GW19, ranked #9/71 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Haaland** (FWD, £15.9m) [**Vice**]: 5.91 xPts for GW19, ranked #1/21 among FWDs in candidate pool. Man City fixture. P(start) 90%.

### Bench

*Bench picks are weighted at 10% in the MILP objective. The optimizer intentionally spends budget on the starting XI and uses bench slots for legal squad shape.*

- **Gabriel** (DEF, £8.4m): 2.96 xPts. Budget saved here funds the premium XI picks.
- **Evanilson** (FWD, £6.5m): 1.71 xPts. Budget saved here funds the premium XI picks.
- **Emegha** (FWD, £4.9m): 0.00 xPts. Budget saved here funds the premium XI picks.
- **Trafford** (GKP, £5.3m): 4.01 xPts. Budget saved here funds the premium XI picks.

---

## Transfer Decision

**OUT:** Mendy (£4.1m, 0.00 xPts GW19)
**IN:** Elvedi (£4.5m, 5.58 xPts GW19)
**Net this week:** +5.58 xPts

Elvedi projects 5.58 xPts vs Mendy's 0.00 — a 5.58 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.

---

## Players We Considered But Didn't Pick

### GW17 Standout Performers — Why They're Not In Your Squad

*(A big GW score doesn't automatically trigger a transfer — the bot's 6-GW forward model uses EWMA form features that smooth out single-match spikes. One hot game shifts the model's view less than you'd expect.)*

- **João Pedro** (FWD, Chelsea): **17 pts in GW17** (3 goals, clean sheet). Not transferred in — Forward projection 2.29 xPts (ranked #114 overall) is competitive, but bringing them in at £7.8m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Hinshelwood** (MID, Brighton): **16 pts in GW17** (2 goals, clean sheet). Not transferred in — The 3-player Brighton cap is already maxed in the squad. Bringing them in would mean dropping another Brighton player, which the MILP found to be a worse 6-GW outcome.
- **N.Angulo** (MID, Sunderland): **12 pts in GW17** (1 goal, clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Kostoulas** (FWD, Brighton): **11 pts in GW17** (1 goal, 1 assist, clean sheet). Not transferred in — The 3-player Brighton cap is already maxed in the squad. Bringing them in would mean dropping another Brighton player, which the MILP found to be a worse 6-GW outcome.
- **Rashford** (MID, Man Utd): **11 pts in GW17** (1 goal, clean sheet). Not transferred in — Forward projection: 4.04 xPts for GW19 (ranked #22 overall). This is below our lowest-ranked MID in the squad (4.34 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Ouattara** (DEF, Ipswich Town): **11 pts in GW17** (clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Van den Berg** (DEF, Brentford): **10 pts in GW17** (clean sheet, DEFCON bonus (16 CBIT)). Not transferred in — Forward projection 3.62 xPts (ranked #43 overall) is competitive, but bringing them in at £4.9m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Gusto** (DEF, Chelsea): **10 pts in GW17** (1 assist, clean sheet). Not transferred in — Forward projection 3.51 xPts (ranked #49 overall) is competitive, but bringing them in at £4.7m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Kinsky** (GKP, Spurs): **10 pts in GW17** (clean sheet, 3 saves). Not transferred in — Forward projection: 3.12 xPts for GW19 (ranked #67 overall). This is below our lowest-ranked GKP in the squad (4.01 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.

### Highest-Projected Players Not In Your Squad

- **B.Fernandes** (MID, Man Utd, £11.8m, 6.28 xPts): ranked #1 overall. £11.8m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Rudoni** (MID, Coventry City, £5.0m, 5.25 xPts): ranked #6 overall. £5.0m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Osorio** (MID, Crystal Palace, £5.4m, 4.95 xPts): ranked #8 overall. £5.4m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Silva** (DEF, Bournemouth, £5.3m, 4.95 xPts): ranked #7 overall. £5.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Verbruggen** (GKP, Brighton, £5.0m, 4.71 xPts): ranked #9 overall. 3-player Brighton cap is maxed.
- **Caicedo** (MID, Chelsea, £5.3m, 4.66 xPts): ranked #10 overall. £5.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Rogers** (MID, Chelsea, £8.1m, 4.62 xPts): ranked #11 overall. £8.1m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Gomez** (MID, Brighton, £5.1m, 4.43 xPts): ranked #14 overall. 3-player Brighton cap is maxed.

---

## GW-by-GW Plan

|   GW | Transfers          | Chip   | Captain   | Vice      |   XI xPts |   Bench xPts |   Hits |   FT→ | Bank   |
|-----:|:-------------------|:-------|:----------|:----------|----------:|-------------:|-------:|------:|:-------|
|   19 | Elvedi ← Mendy     | —      | Barnes    | Haaland   |     58.3  |         8.68 |      0 |     1 | £2.8m  |
|   20 | N.Jackson ← Emegha | —      | Barnes    | Groß      |     59.83 |        13.69 |      0 |     1 | £0.7m  |
|   21 | Roll               | —      | Barnes    | Haaland   |     64.62 |        15.31 |      0 |     2 | £0.7m  |
|   22 | Roll               | —      | Manzambi  | N.Jackson |     57.75 |        15.52 |      0 |     3 | £0.7m  |
|   23 | Roll               | —      | Manzambi  | Groß      |     61.54 |        16.09 |      0 |     4 | £0.7m  |
|   24 | Roll               | —      | Haaland   | Barnes    |     61.13 |        12.98 |      0 |     5 | £0.7m  |

---

## Starting XI — GW19

**GKP:** **Tzolakis**  
**DEF:** **De Cuyper** | **Bogle** | **Vuskovic** | **Elvedi**  
**MID:** **Manzambi** | **Groß** | **Wirtz** | **Szoboszlai** | **Barnes**(C)  
**FWD:** **Haaland**  

**Bench:** Gabriel | Evanilson | Emegha | Trafford