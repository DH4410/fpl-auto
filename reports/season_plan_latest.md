# FPL Season Plan — GW16

*Generated 2026-12-17 23:20 UTC — advisory only, no transfers executed*

---

## How the Bot Works

All predictions run locally — no external AI APIs are called. GitHub Actions fetches fresh FPL data every run, re-scores all players, and solves the MILP. Nothing is hardcoded between gameweeks.

**Scoring model:** FPL's own `ep_next` × P(start) × fixture-difficulty multiplier for the immediate GW. For subsequent GWs the base rate is a reliability-adjusted points-per-game — raw current-season PPG regressed toward a position / `ep_next` prior so a one- or two-game sample can't inflate the projection — then scaled by FDR. The result is a 6-GW forward projection per player, which the MILP uses to find the optimal squad and transfer.

**DEFCON:** The training data includes CBIT, recoveries, and tackles from 2025-26 onward. Players with consistently high defensive activity score higher on the DC model sub-head, so DEFCON potential is captured indirectly. FPL's own `ep_next` also includes the DEFCON bonus in its expected-points calculation (60% weight here), so it's partially accounted for. The bot does not predict threshold-crossing probability explicitly — that would require match-level simulation.

---

## Immediate Action — GW16

**Captain:** Rudoni (6.33 xPts → 12.66 effective with double)  
**Vice:** Wirtz (5.06 xPts)  
**Transfer:** OUT Konsa (£4.6m) → IN Mendy (£4.1m)  
**Bank after:** £3.2m  
**FT next GW:** 1  

---

## Why the Bot Chose This Squad

### Starting XI

- **Tzolakis** (GKP, £4.7m): 6.30 xPts for GW16, ranked #1/16 among GKPs in candidate pool. Hull City fixture. P(start) 90%.
- **Bogle** (DEF, £4.9m): 3.42 xPts for GW16, ranked #18/43 among DEFs in candidate pool. Leeds fixture. P(start) 90%.
- **De Cuyper** (DEF, £5.7m): 3.13 xPts for GW16, ranked #23/43 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Gabriel** (DEF, £8.3m): 3.26 xPts for GW16, ranked #21/43 among DEFs in candidate pool. Arsenal fixture. P(start) 90%.
- **Mendy** (DEF, £4.1m): 4.86 xPts for GW16, ranked #2/43 among DEFs in candidate pool. Hull City fixture. P(start) 90%.
- **Gibbs-White** (MID, £8.0m): 4.23 xPts for GW16, ranked #12/72 among MIDs in candidate pool. Nott'm Forest fixture. P(start) 90%.
- **Groß** (MID, £6.3m): 3.99 xPts for GW16, ranked #16/72 among MIDs in candidate pool. Brighton fixture. P(start) 90%.
- **Rudoni** (MID, £5.1m) [**CAPTAIN**]: Highest projected return in the squad: 6.33 xPts (12.65 effective with captain double). Ranked #1/72 among MIDs in the 150-player candidate pool. Captain is always the highest-xPts player in the XI.
- **Szoboszlai** (MID, £6.9m): 4.44 xPts for GW16, ranked #7/72 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Wirtz** (MID, £8.1m) [**Vice**]: 5.06 xPts for GW16, ranked #2/72 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Haaland** (FWD, £15.8m): 4.62 xPts for GW16, ranked #2/19 among FWDs in candidate pool. Man City fixture. P(start) 90%.

### Bench

*Bench picks are weighted at 10% in the MILP objective. The optimizer intentionally spends budget on the starting XI and uses bench slots for legal squad shape.*

- **Evanilson** (FWD, £6.7m): 2.96 xPts. Budget saved here funds the premium XI picks.
- **Emegha** (FWD, £4.9m): 0.00 xPts. Budget saved here funds the premium XI picks.
- **Trafford** (GKP, £5.2m): 4.11 xPts. Budget saved here funds the premium XI picks.
- **Vuskovic** (DEF, £5.5m): 2.92 xPts. Budget saved here funds the premium XI picks.

---

## Transfer Decision

**OUT:** Konsa (£4.6m, 1.70 xPts GW16)
**IN:** Mendy (£4.1m, 4.86 xPts GW16)
**Net this week:** +3.16 xPts

Mendy projects 4.86 xPts vs Konsa's 1.70 — a 3.16 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.

---

## Players We Considered But Didn't Pick

### GW15 Standout Performers — Why They're Not In Your Squad

*(A big GW score doesn't automatically trigger a transfer — the bot's 6-GW forward model uses EWMA form features that smooth out single-match spikes. One hot game shifts the model's view less than you'd expect.)*

- **N.Jackson** (FWD, Aston Villa): **20 pts in GW15** (3 goals, 1 assist, clean sheet). Not transferred in — Forward projection 4.04 xPts (ranked #31 overall) is competitive, but bringing them in at £7.1m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Ødegaard** (MID, Arsenal): **15 pts in GW15** (2 goals). Not transferred in — Forward projection 4.11 xPts (ranked #29 overall) is competitive, but bringing them in at £6.7m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Alysson** (MID, Aston Villa): **13 pts in GW15** (2 goals). Not transferred in — Forward projection: 3.95 xPts for GW16 (ranked #38 overall). This is below our lowest-ranked MID in the squad (3.99 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Mateta** (FWD, Crystal Palace): **13 pts in GW15** (2 goals). Not transferred in — Forward projection 5.52 xPts (ranked #3 overall) is competitive, but bringing them in at £6.4m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Ndoye** (MID, Nott'm Forest): **13 pts in GW15** (1 goal, 1 assist). Not transferred in — Forward projection: 2.47 xPts for GW16 (ranked #108 overall). This is below our lowest-ranked MID in the squad (3.99 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Fernandez-Pardo** (FWD, Newcastle): **13 pts in GW15** (2 goals, clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Manzambi** (MID, Aston Villa): **11 pts in GW15** (1 goal, 1 assist). Not transferred in — Forward projection 4.32 xPts (ranked #17 overall) is competitive, but bringing them in at £6.3m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Kelleher** (GKP, Brentford): **11 pts in GW15** (clean sheet, 7 saves). Not transferred in — Forward projection 4.52 xPts (ranked #12 overall) is competitive, but bringing them in at £5.0m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Gomez** (MID, Brighton): **11 pts in GW15** (2 assists). Not transferred in — The 3-player Brighton cap is already maxed in the squad. Bringing them in would mean dropping another Brighton player, which the MILP found to be a worse 6-GW outcome.
- **Delap** (FWD, Nott'm Forest): **11 pts in GW15** (1 goal, 1 assist). Not transferred in — Forward projection 2.78 xPts (ranked #103 overall) is competitive, but bringing them in at £5.3m would require dropping a player the MILP values more over the full 6-GW horizon.
- **J.Murphy** (MID, Newcastle): **11 pts in GW15** (2 assists, clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.

### Highest-Projected Players Not In Your Squad

- **Mateta** (FWD, Crystal Palace, £6.4m, 5.52 xPts): ranked #3 overall. £6.4m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Elvedi** (DEF, Leeds, £4.5m, 4.86 xPts): ranked #5 overall. £4.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Yeremy** (MID, Crystal Palace, £5.5m, 4.59 xPts): ranked #8 overall. £5.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Hill** (DEF, Bournemouth, £5.9m, 4.58 xPts): ranked #9 overall. £5.9m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Barnes** (MID, Newcastle, £6.5m, 4.57 xPts): ranked #10 overall. £6.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Lewis-Potter** (MID, Brentford, £5.6m, 4.54 xPts): ranked #11 overall. £5.6m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Kelleher** (GKP, Brentford, £5.0m, 4.52 xPts): ranked #12 overall. £5.0m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **O.Dango** (MID, Brentford, £6.3m, 4.51 xPts): ranked #13 overall. £6.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.

---

## GW-by-GW Plan

|   GW | Transfers            | Chip   | Captain   | Vice    |   XI xPts |   Bench xPts |   Hits |   FT→ | Bank   |
|-----:|:---------------------|:-------|:----------|:--------|----------:|-------------:|-------:|------:|:-------|
|   16 | Mendy ← Konsa        | —      | Rudoni    | Wirtz   |     55.97 |         9.99 |      0 |     1 | £3.2m  |
|   17 | N.Jackson ← Emegha   | —      | Groß      | Haaland |     60.18 |        15.99 |      0 |     1 | £1.0m  |
|   18 | Barnes ← Gibbs-White | —      | Barnes    | Haaland |     60.62 |        16.4  |      0 |     1 | £2.4m  |
|   19 | Roll                 | —      | Groß      | Wirtz   |     62.05 |        16.19 |      0 |     2 | £2.4m  |
|   20 | Roll                 | —      | Rudoni    | Groß    |     59.11 |        14.21 |      0 |     3 | £2.4m  |
|   21 | Roll                 | —      | Haaland   | Barnes  |     60.85 |        15.96 |      0 |     4 | £2.4m  |

---

## Starting XI — GW16

**GKP:** **Tzolakis**  
**DEF:** **Gabriel** | **De Cuyper** | **Bogle** | **Mendy**  
**MID:** **Groß** | **Rudoni**(C) | **Wirtz** | **Szoboszlai** | **Gibbs-White**  
**FWD:** **Haaland**  

**Bench:** Evanilson | Emegha | Trafford | Vuskovic