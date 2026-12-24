# FPL Season Plan — GW17

*Generated 2026-12-24 23:54 UTC — advisory only, no transfers executed*

---

## How the Bot Works

All predictions run locally — no external AI APIs are called. GitHub Actions fetches fresh FPL data every run, re-scores all players, and solves the MILP. Nothing is hardcoded between gameweeks.

**Scoring model:** FPL's own `ep_next` × P(start) × fixture-difficulty multiplier for the immediate GW. For subsequent GWs the base rate is a reliability-adjusted points-per-game — raw current-season PPG regressed toward a position / `ep_next` prior so a one- or two-game sample can't inflate the projection — then scaled by FDR. The result is a 6-GW forward projection per player, which the MILP uses to find the optimal squad and transfer.

**DEFCON:** The training data includes CBIT, recoveries, and tackles from 2025-26 onward. Players with consistently high defensive activity score higher on the DC model sub-head, so DEFCON potential is captured indirectly. FPL's own `ep_next` also includes the DEFCON bonus in its expected-points calculation (60% weight here), so it's partially accounted for. The bot does not predict threshold-crossing probability explicitly — that would require match-level simulation.

---

## Immediate Action — GW17

**Captain:** Barnes (6.10 xPts → 12.20 effective with double)  
**Vice:** Haaland (5.91 xPts)  
**Transfer:** OUT Rudoni (£5.0m) → IN Barnes (£6.6m)  
**Bank after:** £1.6m  
**FT next GW:** 1  

---

## Why the Bot Chose This Squad

### Starting XI

- **Tzolakis** (GKP, £4.7m): 4.50 xPts for GW17, ranked #2/15 among GKPs in candidate pool. Hull City fixture. P(start) 90%.
- **Bogle** (DEF, £4.9m): 3.02 xPts for GW17, ranked #20/42 among DEFs in candidate pool. Leeds fixture. P(start) 90%.
- **De Cuyper** (DEF, £5.8m): 4.23 xPts for GW17, ranked #7/42 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Mendy** (DEF, £4.1m): 4.50 xPts for GW17, ranked #5/42 among DEFs in candidate pool. Hull City fixture. P(start) 90%.
- **Vuskovic** (DEF, £5.6m): 3.55 xPts for GW17, ranked #14/42 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Barnes** (MID, £6.6m) [**CAPTAIN**]: Highest projected return in the squad: 6.10 xPts (12.19 effective with captain double). Ranked #3/74 among MIDs in the 150-player candidate pool. Captain is always the highest-xPts player in the XI.
- **Gibbs-White** (MID, £8.0m): 4.15 xPts for GW17, ranked #11/74 among MIDs in candidate pool. Nott'm Forest fixture. P(start) 90%.
- **Groß** (MID, £6.4m): 4.32 xPts for GW17, ranked #9/74 among MIDs in candidate pool. Brighton fixture. P(start) 90%.
- **Szoboszlai** (MID, £6.9m): 3.26 xPts for GW17, ranked #26/74 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Wirtz** (MID, £8.1m): 3.95 xPts for GW17, ranked #15/74 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Haaland** (FWD, £15.9m) [**Vice**]: 5.91 xPts for GW17, ranked #1/19 among FWDs in candidate pool. Man City fixture. P(start) 90%.

### Bench

*Bench picks are weighted at 10% in the MILP objective. The optimizer intentionally spends budget on the starting XI and uses bench slots for legal squad shape.*

- **Gabriel** (DEF, £8.3m): 2.75 xPts. Budget saved here funds the premium XI picks.
- **Evanilson** (FWD, £6.7m): 2.53 xPts. Budget saved here funds the premium XI picks.
- **Emegha** (FWD, £4.9m): 0.00 xPts. Budget saved here funds the premium XI picks.
- **Trafford** (GKP, £5.2m): 4.15 xPts. Budget saved here funds the premium XI picks.

---

## Transfer Decision

**OUT:** Rudoni (£5.0m, 1.90 xPts GW17)
**IN:** Barnes (£6.6m, 6.10 xPts GW17)
**Net this week:** +4.20 xPts

Barnes projects 6.10 xPts vs Rudoni's 1.90 — a 4.20 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.

---

## Players We Considered But Didn't Pick

### GW16 Standout Performers — Why They're Not In Your Squad

*(A big GW score doesn't automatically trigger a transfer — the bot's 6-GW forward model uses EWMA form features that smooth out single-match spikes. One hot game shifts the model's view less than you'd expect.)*

- **Gomez** (MID, Brighton): **16 pts in GW16** (2 goals, clean sheet). Not transferred in — The 3-player Brighton cap is already maxed in the squad. Bringing them in would mean dropping another Brighton player, which the MILP found to be a worse 6-GW outcome.
- **Alysson** (MID, Aston Villa): **15 pts in GW16** (2 goals, clean sheet). Not transferred in — Forward projection 5.46 xPts (ranked #6 overall) is competitive, but bringing them in at £5.1m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Gakpo** (MID, Liverpool): **15 pts in GW16** (2 goals). Not transferred in — Forward projection 3.30 xPts (ranked #52 overall) is competitive, but bringing them in at £7.0m would require dropping a player the MILP values more over the full 6-GW horizon.
- **B.Fernandes** (MID, Man Utd): **15 pts in GW16** (2 goals). Not transferred in — Forward projection 6.94 xPts (ranked #1 overall) is competitive, but bringing them in at £11.7m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Osorio** (MID, Crystal Palace): **13 pts in GW16** (2 goals). Not transferred in — Forward projection 5.94 xPts (ranked #4 overall) is competitive, but bringing them in at £5.4m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Manzambi** (MID, Aston Villa): **11 pts in GW16** (2 assists, clean sheet). Not transferred in — Forward projection 6.12 xPts (ranked #2 overall) is competitive, but bringing them in at £6.2m would require dropping a player the MILP values more over the full 6-GW horizon.
- **James** (MID, Leeds): **11 pts in GW16** (1 goal, 1 assist). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Calvert-Lewin** (FWD, Leeds): **11 pts in GW16** (2 goals, clean sheet). Not transferred in — Forward projection 3.57 xPts (ranked #41 overall) is competitive, but bringing them in at £6.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Silva** (DEF, Bournemouth): **10 pts in GW16** (1 goal). Not transferred in — Forward projection 4.68 xPts (ranked #11 overall) is competitive, but bringing them in at £5.3m would require dropping a player the MILP values more over the full 6-GW horizon.

### Highest-Projected Players Not In Your Squad

- **B.Fernandes** (MID, Man Utd, £11.7m, 6.94 xPts): ranked #1 overall. £11.7m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Manzambi** (MID, Aston Villa, £6.2m, 6.12 xPts): ranked #2 overall. £6.2m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Osorio** (MID, Crystal Palace, £5.4m, 5.94 xPts): ranked #4 overall. £5.4m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Alysson** (MID, Aston Villa, £5.1m, 5.46 xPts): ranked #6 overall. £5.1m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **O.Dango** (MID, Brentford, £6.4m, 5.09 xPts): ranked #7 overall. £6.4m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Elvedi** (DEF, Leeds, £4.5m, 5.04 xPts): ranked #8 overall. £4.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Muharemović** (DEF, Leeds, £5.5m, 4.86 xPts): ranked #9 overall. £5.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Hall** (DEF, Newcastle, £5.2m, 4.85 xPts): ranked #10 overall. £5.2m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.

---

## GW-by-GW Plan

|   GW | Transfers              | Chip   | Captain   | Vice    |   XI xPts |   Bench xPts |   Hits |   FT→ | Bank   |
|-----:|:-----------------------|:-------|:----------|:--------|----------:|-------------:|-------:|------:|:-------|
|   17 | Barnes ← Rudoni        | —      | Barnes    | Haaland |     53.59 |         9.43 |      0 |     1 | £1.6m  |
|   18 | Calvert-Lewin ← Emegha | —      | Barnes    | Haaland |     62.71 |        16.96 |      0 |     1 | £0.0m  |
|   19 | Manzambi ← Szoboszlai  | —      | Groß      | Haaland |     64    |        16.69 |      0 |     1 | £0.6m  |
|   20 | Roll                   | —      | Barnes    | Groß    |     59.41 |        14.59 |      0 |     2 | £0.6m  |
|   21 | Roll                   | —      | Haaland   | Barnes  |     63    |        14.49 |      0 |     3 | £0.6m  |
|   22 | Roll                   | —      | Manzambi  | Haaland |     58.1  |        16.09 |      0 |     4 | £0.6m  |

---

## Starting XI — GW17

**GKP:** **Tzolakis**  
**DEF:** **De Cuyper** | **Bogle** | **Vuskovic** | **Mendy**  
**MID:** **Groß** | **Wirtz** | **Szoboszlai** | **Barnes**(C) | **Gibbs-White**  
**FWD:** **Haaland**  

**Bench:** Gabriel | Evanilson | Emegha | Trafford