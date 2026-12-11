# FPL Season Plan — GW15

*Generated 2026-12-11 17:36 UTC — advisory only, no transfers executed*

---

## How the Bot Works

All predictions run locally — no external AI APIs are called. GitHub Actions fetches fresh FPL data every run, re-scores all players, and solves the MILP. Nothing is hardcoded between gameweeks.

**Scoring model:** FPL's own `ep_next` × P(start) × fixture-difficulty multiplier for the immediate GW. For subsequent GWs the base rate is a reliability-adjusted points-per-game — raw current-season PPG regressed toward a position / `ep_next` prior so a one- or two-game sample can't inflate the projection — then scaled by FDR. The result is a 6-GW forward projection per player, which the MILP uses to find the optimal squad and transfer.

**DEFCON:** The training data includes CBIT, recoveries, and tackles from 2025-26 onward. Players with consistently high defensive activity score higher on the DC model sub-head, so DEFCON potential is captured indirectly. FPL's own `ep_next` also includes the DEFCON bonus in its expected-points calculation (60% weight here), so it's partially accounted for. The bot does not predict threshold-crossing probability explicitly — that would require match-level simulation.

---

## Immediate Action — GW15

**Chip:** Triple Captain  
**Captain:** Rudoni (7.32 xPts → 14.64 effective with double)  
**Vice:** Emegha (5.85 xPts)  
**Transfer:** OUT N.Jackson (£7.1m) → IN Emegha (£4.9m)  
**Bank after:** £2.7m  
**FT next GW:** 1  

---

## Why the Bot Chose This Squad

### Starting XI

- **Tzolakis** (GKP, £4.7m): 5.58 xPts for GW15, ranked #1/14 among GKPs in candidate pool. Hull City fixture. P(start) 90%.
- **De Cuyper** (DEF, £5.7m): 2.80 xPts for GW15, ranked #33/48 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Gabriel** (DEF, £8.2m): 3.37 xPts for GW15, ranked #19/48 among DEFs in candidate pool. Arsenal fixture. P(start) 90%.
- **Vuskovic** (DEF, £5.4m): 3.42 xPts for GW15, ranked #17/48 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Gibbs-White** (MID, £8.0m): 4.73 xPts for GW15, ranked #8/69 among MIDs in candidate pool. Nott'm Forest fixture. P(start) 90%.
- **Groß** (MID, £6.4m): 3.22 xPts for GW15, ranked #28/69 among MIDs in candidate pool. Brighton fixture. P(start) 90%.
- **Rudoni** (MID, £5.1m) [**CAPTAIN**]: Highest projected return in the squad: 7.32 xPts (14.63 effective with captain double). Ranked #1/69 among MIDs in the 150-player candidate pool. Captain is always the highest-xPts player in the XI.
- **Szoboszlai** (MID, £6.9m): 4.76 xPts for GW15, ranked #6/69 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Wirtz** (MID, £8.0m): 5.39 xPts for GW15, ranked #3/69 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Emegha** (FWD, £4.9m) [**Vice**]: 5.85 xPts for GW15, ranked #1/19 among FWDs in candidate pool. Chelsea fixture. P(start) 90%.
- **Haaland** (FWD, £15.8m): 5.06 xPts for GW15, ranked #3/19 among FWDs in candidate pool. Man City fixture. P(start) 90%.

### Bench

*Bench picks are weighted at 10% in the MILP objective. The optimizer intentionally spends budget on the starting XI and uses bench slots for legal squad shape.*

- **Konsa** (DEF, £4.8m): 2.12 xPts. Budget saved here funds the premium XI picks.
- **Evanilson** (FWD, £6.8m): 3.18 xPts. Budget saved here funds the premium XI picks.
- **Bogle** (DEF, £4.9m): 2.78 xPts. Budget saved here funds the premium XI picks.
- **Trafford** (GKP, £5.2m): 2.84 xPts. Budget saved here funds the premium XI picks.

---

## Transfer Decision

**OUT:** N.Jackson (£7.1m, 1.68 xPts GW15)
**IN:** Emegha (£4.9m, 5.85 xPts GW15)
**Net this week:** +4.17 xPts

Emegha projects 5.85 xPts vs N.Jackson's 1.68 — a 4.17 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.

---

## Players We Considered But Didn't Pick

### GW14 Standout Performers — Why They're Not In Your Squad

*(A big GW score doesn't automatically trigger a transfer — the bot's 6-GW forward model uses EWMA form features that smooth out single-match spikes. One hot game shifts the model's view less than you'd expect.)*

- **Caicedo** (MID, Chelsea): **16 pts in GW14** (1 goal, 1 assist, clean sheet). Not transferred in — Forward projection 4.04 xPts (ranked #25 overall) is competitive, but bringing them in at £5.3m would require dropping a player the MILP values more over the full 6-GW horizon.
- **B.Fernandes** (MID, Man Utd): **16 pts in GW14** (1 goal, 2 assists). Not transferred in — Forward projection 4.87 xPts (ranked #11 overall) is competitive, but bringing them in at £11.6m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Cunha** (MID, Man Utd): **14 pts in GW14** (2 goals). Not transferred in — Forward projection: 3.05 xPts for GW15 (ranked #75 overall). This is below our lowest-ranked MID in the squad (3.22 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Hume** (DEF, Sunderland): **14 pts in GW14** (1 goal, clean sheet). Not transferred in — Forward projection 3.95 xPts (ranked #27 overall) is competitive, but bringing them in at £4.1m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Mateta** (FWD, Crystal Palace): **13 pts in GW14** (2 goals, clean sheet). Not transferred in — Forward projection 3.87 xPts (ranked #30 overall) is competitive, but bringing them in at £6.3m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Calvert-Lewin** (FWD, Leeds): **13 pts in GW14** (2 goals). Not transferred in — Forward projection 5.29 xPts (ranked #6 overall) is competitive, but bringing them in at £6.3m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Yeremy** (MID, Crystal Palace): **12 pts in GW14** (1 goal, 1 assist, clean sheet). Not transferred in — Forward projection 5.09 xPts (ranked #7 overall) is competitive, but bringing them in at £5.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **O'Reilly** (DEF, Man City): **11 pts in GW14** (1 assist, clean sheet). Not transferred in — Forward projection 3.46 xPts (ranked #46 overall) is competitive, but bringing them in at £6.2m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Murillo** (DEF, Nott'm Forest): **11 pts in GW14** (clean sheet, DEFCON bonus (11 CBIT)). Not transferred in — Forward projection 3.40 xPts (ranked #52 overall) is competitive, but bringing them in at £5.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Dewsbury-Hall** (MID, Everton): **10 pts in GW14** (1 goal). Not transferred in — Forward projection 3.32 xPts (ranked #58 overall) is competitive, but bringing them in at £6.7m would require dropping a player the MILP values more over the full 6-GW horizon.

### Highest-Projected Players Not In Your Squad

- **Barnes** (MID, Newcastle, £6.4m, 5.65 xPts): ranked #3 overall. £6.4m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Calvert-Lewin** (FWD, Leeds, £6.3m, 5.29 xPts): ranked #6 overall. £6.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Yeremy** (MID, Crystal Palace, £5.5m, 5.09 xPts): ranked #7 overall. £5.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Silva** (DEF, Bournemouth, £5.2m, 4.95 xPts): ranked #9 overall. £5.2m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Muniz** (FWD, Fulham, £5.3m, 4.89 xPts): ranked #10 overall. £5.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **B.Fernandes** (MID, Man Utd, £11.6m, 4.87 xPts): ranked #11 overall. £11.6m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Belloumi** (MID, Hull City, £5.1m, 4.74 xPts): ranked #13 overall. £5.1m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Roefs** (GKP, Sunderland, £4.8m, 4.70 xPts): ranked #15 overall. £4.8m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.

---

## Chip Schedule

| GW | Chip | Est. Gain |
|---:|---|---:|
| 15 | Triple Captain | +7.3 pts |

*Play Triple Captain this GW (est. +7.3 pts; needs 5.7). 5 GW(s) remain before this chip set expires with 1 chip(s) unused; expiry only softens thresholds and never forces a chip.*

---

## GW-by-GW Plan

|   GW | Transfers          | Chip           | Captain   | Vice    |   XI xPts |   Bench xPts |   Hits |   FT→ | Bank   |
|-----:|:-------------------|:---------------|:----------|:--------|----------:|-------------:|-------:|------:|:-------|
|   15 | Emegha ← N.Jackson | Triple Captain | Rudoni    | Emegha  |     58.8  |        10.93 |      0 |     1 | £2.7m  |
|   16 | Hill ← Konsa       | —              | Haaland   | Hill    |     64.62 |        16.35 |      0 |     1 | £1.6m  |
|   17 | Roll               | —              | Emegha    | Wirtz   |     62.16 |        16.56 |      0 |     2 | £1.6m  |
|   18 | Roll               | —              | Emegha    | Haaland |     63.08 |        17.6  |      0 |     3 | £1.6m  |
|   19 | Roll               | —              | Wirtz     | Haaland |     62.24 |        16.56 |      0 |     4 | £1.6m  |
|   20 | Roll               | —              | Emegha    | Rudoni  |     62.89 |        14.65 |      0 |     5 | £1.6m  |

---

## Starting XI — GW15

**GKP:** **Tzolakis**  
**DEF:** **Gabriel** | **De Cuyper** | **Vuskovic**  
**MID:** **Groß** | **Rudoni**(C) | **Wirtz** | **Szoboszlai** | **Gibbs-White**  
**FWD:** **Emegha** | **Haaland**  

**Bench:** Konsa | Evanilson | Bogle | Trafford