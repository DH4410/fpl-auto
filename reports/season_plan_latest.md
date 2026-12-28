# FPL Season Plan — GW18

*Generated 2026-12-28 15:32 UTC — advisory only, no transfers executed*

---

## How the Bot Works

All predictions run locally — no external AI APIs are called. GitHub Actions fetches fresh FPL data every run, re-scores all players, and solves the MILP. Nothing is hardcoded between gameweeks.

**Scoring model:** FPL's own `ep_next` × P(start) × fixture-difficulty multiplier for the immediate GW. For subsequent GWs the base rate is a reliability-adjusted points-per-game — raw current-season PPG regressed toward a position / `ep_next` prior so a one- or two-game sample can't inflate the projection — then scaled by FDR. The result is a 6-GW forward projection per player, which the MILP uses to find the optimal squad and transfer.

**DEFCON:** The training data includes CBIT, recoveries, and tackles from 2025-26 onward. Players with consistently high defensive activity score higher on the DC model sub-head, so DEFCON potential is captured indirectly. FPL's own `ep_next` also includes the DEFCON bonus in its expected-points calculation (60% weight here), so it's partially accounted for. The bot does not predict threshold-crossing probability explicitly — that would require match-level simulation.

---

## Immediate Action — GW18

**Captain:** Manzambi (6.30 xPts → 12.60 effective with double)  
**Vice:** Haaland (6.16 xPts)  
**Transfer:** OUT Gibbs-White (£7.9m) → IN Manzambi (£6.3m)  
**Bank after:** £3.2m  
**FT next GW:** 1  

---

## Why the Bot Chose This Squad

### Starting XI

- **Tzolakis** (GKP, £4.7m): 4.32 xPts for GW18, ranked #2/16 among GKPs in candidate pool. Hull City fixture. P(start) 90%.
- **Bogle** (DEF, £4.9m): 3.10 xPts for GW18, ranked #22/45 among DEFs in candidate pool. Leeds fixture. P(start) 90%.
- **De Cuyper** (DEF, £5.8m): 4.41 xPts for GW18, ranked #1/45 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Gabriel** (DEF, £8.4m): 2.88 xPts for GW18, ranked #28/45 among DEFs in candidate pool. Arsenal fixture. P(start) 90%.
- **Vuskovic** (DEF, £5.6m): 3.83 xPts for GW18, ranked #7/45 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Barnes** (MID, £6.7m): 5.50 xPts for GW18, ranked #3/71 among MIDs in candidate pool. Newcastle fixture. P(start) 90%.
- **Groß** (MID, £6.4m): 4.16 xPts for GW18, ranked #6/71 among MIDs in candidate pool. Brighton fixture. P(start) 90%.
- **Manzambi** (MID, £6.3m) [**CAPTAIN**]: Highest projected return in the squad: 6.30 xPts (12.60 effective with captain double). Ranked #2/71 among MIDs in the 150-player candidate pool. Captain is always the highest-xPts player in the XI.
- **Szoboszlai** (MID, £6.9m): 3.99 xPts for GW18, ranked #8/71 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Wirtz** (MID, £8.1m): 3.47 xPts for GW18, ranked #18/71 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Haaland** (FWD, £15.9m) [**Vice**]: 6.16 xPts for GW18, ranked #1/18 among FWDs in candidate pool. Man City fixture. P(start) 90%.

### Bench

*Bench picks are weighted at 10% in the MILP objective. The optimizer intentionally spends budget on the starting XI and uses bench slots for legal squad shape.*

- **Evanilson** (FWD, £6.6m): 2.19 xPts. Budget saved here funds the premium XI picks.
- **Emegha** (FWD, £4.9m): 0.00 xPts. Budget saved here funds the premium XI picks.
- **Trafford** (GKP, £5.2m): 3.90 xPts. Budget saved here funds the premium XI picks.
- **Mendy** (DEF, £4.1m): 1.34 xPts. Budget saved here funds the premium XI picks.

---

## Transfer Decision

**OUT:** Gibbs-White (£7.9m, 2.76 xPts GW18)
**IN:** Manzambi (£6.3m, 6.30 xPts GW18)
**Net this week:** +3.54 xPts

Manzambi projects 6.30 xPts vs Gibbs-White's 2.76 — a 3.54 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.

---

## Players We Considered But Didn't Pick

### GW17 Standout Performers — Why They're Not In Your Squad

*(A big GW score doesn't automatically trigger a transfer — the bot's 6-GW forward model uses EWMA form features that smooth out single-match spikes. One hot game shifts the model's view less than you'd expect.)*

- **João Pedro** (FWD, Chelsea): **17 pts in GW17** (3 goals, clean sheet). Not transferred in — Forward projection 1.27 xPts (ranked #141 overall) is competitive, but bringing them in at £7.7m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Hinshelwood** (MID, Brighton): **16 pts in GW17** (2 goals, clean sheet). Not transferred in — The 3-player Brighton cap is already maxed in the squad. Bringing them in would mean dropping another Brighton player, which the MILP found to be a worse 6-GW outcome.
- **N.Angulo** (MID, Sunderland): **12 pts in GW17** (1 goal, clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Kostoulas** (FWD, Brighton): **11 pts in GW17** (1 goal, 1 assist, clean sheet). Not transferred in — The 3-player Brighton cap is already maxed in the squad. Bringing them in would mean dropping another Brighton player, which the MILP found to be a worse 6-GW outcome.
- **Rashford** (MID, Man Utd): **11 pts in GW17** (1 goal, clean sheet). Not transferred in — Forward projection 3.48 xPts (ranked #39 overall) is competitive, but bringing them in at £6.8m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Ouattara** (DEF, Ipswich Town): **11 pts in GW17** (clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Van den Berg** (DEF, Brentford): **10 pts in GW17** (clean sheet, DEFCON bonus (16 CBIT)). Not transferred in — Forward projection 3.34 xPts (ranked #48 overall) is competitive, but bringing them in at £4.9m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Gusto** (DEF, Chelsea): **10 pts in GW17** (1 assist, clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Kinsky** (GKP, Spurs): **10 pts in GW17** (clean sheet, 3 saves). Not transferred in — Forward projection: 3.83 xPts for GW18 (ranked #24 overall). This is below our lowest-ranked GKP in the squad (3.90 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.

### Highest-Projected Players Not In Your Squad

- **B.Fernandes** (MID, Man Utd, £11.7m, 6.94 xPts): ranked #1 overall. £11.7m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Osorio** (MID, Crystal Palace, £5.4m, 5.13 xPts): ranked #5 overall. £5.4m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Verbruggen** (GKP, Brighton, £5.0m, 4.86 xPts): ranked #6 overall. 3-player Brighton cap is maxed.
- **Maddison** (MID, Spurs, £6.3m, 4.47 xPts): ranked #7 overall. £6.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Hall** (DEF, Newcastle, £5.2m, 4.41 xPts): ranked #9 overall. £5.2m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Calvert-Lewin** (FWD, Leeds, £6.5m, 4.35 xPts): ranked #10 overall. £6.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Silva** (DEF, Bournemouth, £5.3m, 4.23 xPts): ranked #12 overall. £5.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Thomas-Asante** (FWD, Coventry City, £5.0m, 4.14 xPts): ranked #15 overall. £5.0m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.

---

## GW-by-GW Plan

|   GW | Transfers              | Chip   | Captain   | Vice      |   XI xPts |   Bench xPts |   Hits |   FT→ | Bank   |
|-----:|:-----------------------|:-------|:----------|:----------|----------:|-------------:|-------:|------:|:-------|
|   18 | Manzambi ← Gibbs-White | —      | Manzambi  | Haaland   |     54.42 |         7.44 |      0 |     1 | £3.2m  |
|   19 | N.Jackson ← Emegha     | —      | Haaland   | De Cuyper |     64.57 |        14.6  |      0 |     1 | £1.1m  |
|   20 | Van Hecke ← Mendy      | —      | Haaland   | Groß      |     60.26 |        13.91 |      0 |     1 | £0.1m  |
|   21 | Roll                   | —      | Haaland   | Barnes    |     64.44 |        15.78 |      0 |     2 | £0.1m  |
|   22 | Roll                   | —      | Manzambi  | N.Jackson |     59.39 |        15.44 |      0 |     3 | £0.1m  |
|   23 | Roll                   | —      | Manzambi  | N.Jackson |     62.59 |        15.88 |      0 |     4 | £0.1m  |

---

## Starting XI — GW18

**GKP:** **Tzolakis**  
**DEF:** **Gabriel** | **De Cuyper** | **Bogle** | **Vuskovic**  
**MID:** **Manzambi**(C) | **Groß** | **Wirtz** | **Szoboszlai** | **Barnes**  
**FWD:** **Haaland**  

**Bench:** Evanilson | Emegha | Trafford | Mendy