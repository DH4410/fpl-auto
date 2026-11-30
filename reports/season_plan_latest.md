# FPL Season Plan — GW13

*Generated 2026-11-30 20:48 UTC — advisory only, no transfers executed*

---

## How the Bot Works

All predictions run locally — no external AI APIs are called. GitHub Actions fetches fresh FPL data every run, re-scores all players, and solves the MILP. Nothing is hardcoded between gameweeks.

**Scoring model:** FPL's own `ep_next` × P(start) × fixture-difficulty multiplier for the immediate GW. For subsequent GWs the base rate is a reliability-adjusted points-per-game — raw current-season PPG regressed toward a position / `ep_next` prior so a one- or two-game sample can't inflate the projection — then scaled by FDR. The result is a 6-GW forward projection per player, which the MILP uses to find the optimal squad and transfer.

**DEFCON:** The training data includes CBIT, recoveries, and tackles from 2025-26 onward. Players with consistently high defensive activity score higher on the DC model sub-head, so DEFCON potential is captured indirectly. FPL's own `ep_next` also includes the DEFCON bonus in its expected-points calculation (60% weight here), so it's partially accounted for. The bot does not predict threshold-crossing probability explicitly — that would require match-level simulation.

---

## Immediate Action — GW13

**Captain:** Wirtz (6.02 xPts → 12.04 effective with double)  
**Vice:** Muharemović (6.03 xPts)  
**Transfer:** OUT Bogle (£4.7m) → IN Muharemović (£5.2m)  
**Bank after:** £2.1m  
**FT next GW:** 1  

---

## Why the Bot Chose This Squad

### Starting XI

- **Tzolakis** (GKP, £4.7m): 5.13 xPts for GW13, ranked #1/12 among GKPs in candidate pool. Hull City fixture. P(start) 90%.
- **Gabriel** (DEF, £8.1m): 3.50 xPts for GW13, ranked #18/41 among DEFs in candidate pool. Arsenal fixture. P(start) 90%.
- **Konsa** (DEF, £4.9m): 3.81 xPts for GW13, ranked #13/41 among DEFs in candidate pool. Arsenal fixture. P(start) 90%.
- **Muharemović** (DEF, £5.2m) [**Vice**]: 6.03 xPts for GW13, ranked #2/41 among DEFs in candidate pool. Leeds fixture. P(start) 90%.
- **Belloumi** (MID, £5.2m): 3.39 xPts for GW13, ranked #25/79 among MIDs in candidate pool. Hull City fixture. P(start) 90%.
- **Groß** (MID, £6.4m): 4.18 xPts for GW13, ranked #13/79 among MIDs in candidate pool. Brighton fixture. P(start) 90%.
- **Rudoni** (MID, £5.0m): 4.94 xPts for GW13, ranked #7/79 among MIDs in candidate pool. Coventry City fixture. P(start) 90%.
- **Wirtz** (MID, £7.6m) [**CAPTAIN**]: Highest projected return in the squad: 6.02 xPts (12.05 effective with captain double). Ranked #1/79 among MIDs in the 150-player candidate pool. Captain is always the highest-xPts player in the XI.
- **Evanilson** (FWD, £6.7m): 4.83 xPts for GW13, ranked #5/18 among FWDs in candidate pool. Bournemouth fixture. P(start) 90%.
- **Haaland** (FWD, £15.7m): 4.05 xPts for GW13, ranked #8/18 among FWDs in candidate pool. Man City fixture. P(start) 90%.
- **N.Jackson** (FWD, £7.3m): 3.62 xPts for GW13, ranked #10/18 among FWDs in candidate pool. Aston Villa fixture. P(start) 90%.

### Bench

*Bench picks are weighted at 10% in the MILP objective. The optimizer intentionally spends budget on the starting XI and uses bench slots for legal squad shape.*

- **De Cuyper** (DEF, £5.6m): 2.52 xPts. Budget saved here funds the premium XI picks.
- **Trafford** (GKP, £5.1m): 4.35 xPts. Budget saved here funds the premium XI picks.
- **Cherki** (MID, £7.7m): 3.39 xPts. Budget saved here funds the premium XI picks.
- **Vuskovic** (DEF, £5.4m): 1.14 xPts. Budget saved here funds the premium XI picks.

---

## Transfer Decision

**OUT:** Bogle (£4.7m, 0.00 xPts GW13)
**IN:** Muharemović (£5.2m, 6.03 xPts GW13)
**Net this week:** +6.03 xPts

Muharemović projects 6.03 xPts vs Bogle's 0.00 — a 6.03 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.

---

## Players We Considered But Didn't Pick

### GW12 Standout Performers — Why They're Not In Your Squad

*(A big GW score doesn't automatically trigger a transfer — the bot's 6-GW forward model uses EWMA form features that smooth out single-match spikes. One hot game shifts the model's view less than you'd expect.)*

- **Longstaff** (MID, Leeds): **19 pts in GW12** (2 goals, 1 assist, clean sheet). Not transferred in — Forward projection 4.43 xPts (ranked #24 overall) is competitive, but bringing them in at £4.8m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Maddison** (MID, Spurs): **16 pts in GW12** (2 goals, clean sheet). Not transferred in — Forward projection 4.36 xPts (ranked #25 overall) is competitive, but bringing them in at £6.2m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Ajer** (DEF, Brentford): **14 pts in GW12** (1 goal, clean sheet). Not transferred in — Forward projection 4.67 xPts (ranked #19 overall) is competitive, but bringing them in at £4.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **O.Dango** (MID, Brentford): **14 pts in GW12** (3 assists, clean sheet). Not transferred in — Forward projection 4.25 xPts (ranked #29 overall) is competitive, but bringing them in at £6.2m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Slater** (MID, Hull City): **13 pts in GW12** (1 goal, 1 assist, clean sheet). Not transferred in — Forward projection 5.40 xPts (ranked #8 overall) is competitive, but bringing them in at £4.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Gibbs-White** (MID, Nott'm Forest): **13 pts in GW12** (2 goals). Not transferred in — Forward projection 5.17 xPts (ranked #9 overall) is competitive, but bringing them in at £7.8m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Wilson** (FWD, Brentford): **12 pts in GW12** (2 goals). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Emegha** (FWD, Chelsea): **12 pts in GW12** (2 goals). Not transferred in — Forward projection 6.30 xPts (ranked #1 overall) is competitive, but bringing them in at £4.9m would require dropping a player the MILP values more over the full 6-GW horizon.
- **McBurnie** (FWD, Hull City): **12 pts in GW12** (1 goal, 1 assist, clean sheet). Not transferred in — Forward projection 5.82 xPts (ranked #5 overall) is competitive, but bringing them in at £5.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Gomes** (MID, Aston Villa): **11 pts in GW12** (1 goal). Not transferred in — Forward projection: 3.15 xPts for GW13 (ranked #82 overall). This is below our lowest-ranked MID in the squad (3.39 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Gudmundsson** (DEF, Leeds): **11 pts in GW12** (1 assist, clean sheet). Not transferred in — Forward projection 3.20 xPts (ranked #79 overall) is competitive, but bringing them in at £4.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Robertson** (DEF, Spurs): **11 pts in GW12** (1 assist, clean sheet). Not transferred in — Forward projection 4.29 xPts (ranked #28 overall) is competitive, but bringing them in at £4.3m would require dropping a player the MILP values more over the full 6-GW horizon.

### Highest-Projected Players Not In Your Squad

- **Emegha** (FWD, Chelsea, £4.9m, 6.30 xPts): ranked #1 overall. £4.9m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Elvedi** (DEF, Leeds, £4.5m, 6.03 xPts): ranked #3 overall. £4.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **McBurnie** (FWD, Hull City, £5.5m, 5.82 xPts): ranked #5 overall. £5.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Szoboszlai** (MID, Liverpool, £6.8m, 5.77 xPts): ranked #6 overall. £6.8m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Alysson** (MID, Aston Villa, £4.9m, 5.53 xPts): ranked #7 overall. £4.9m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Slater** (MID, Hull City, £4.5m, 5.40 xPts): ranked #8 overall. £4.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Gibbs-White** (MID, Nott'm Forest, £7.8m, 5.17 xPts): ranked #9 overall. £7.8m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Tavernier** (MID, Bournemouth, £6.8m, 5.09 xPts): ranked #11 overall. £6.8m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.

---

## GW-by-GW Plan

|   GW | Transfers            | Chip   | Captain   | Vice        |   XI xPts |   Bench xPts |   Hits |   FT→ | Bank   |
|-----:|:---------------------|:-------|:----------|:------------|----------:|-------------:|-------:|------:|:-------|
|   13 | Muharemović ← Bogle  | —      | Wirtz     | Muharemović |     55.52 |        11.4  |      0 |     1 | £2.1m  |
|   14 | Tavernier ← Belloumi | —      | Tavernier | Groß        |     65.45 |        15.3  |      0 |     1 | £0.4m  |
|   15 | Ajer ← Vuskovic      | —      | Groß      | Wirtz       |     56.98 |        15.89 |      0 |     1 | £1.1m  |
|   16 | Longstaff ← Rudoni   | —      | Tavernier | Groß        |     69.82 |        15.39 |      0 |     1 | £1.2m  |
|   17 | Roll                 | —      | Tavernier | Wirtz       |     65.2  |        16.56 |      0 |     2 | £1.2m  |
|   18 | Roll                 | —      | Tavernier | Evanilson   |     68.08 |        16.41 |      0 |     3 | £1.2m  |

---

## Starting XI — GW13

**GKP:** **Tzolakis**  
**DEF:** **Gabriel** | **Konsa** | **Muharemović**  
**MID:** **Groß** | **Rudoni** | **Belloumi** | **Wirtz**(C)  
**FWD:** **Evanilson** | **N.Jackson** | **Haaland**  

**Bench:** De Cuyper | Trafford | Cherki | Vuskovic