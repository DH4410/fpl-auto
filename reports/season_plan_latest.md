# FPL Season Plan — GW14

*Generated 2026-12-04 08:53 UTC — advisory only, no transfers executed*

---

## How the Bot Works

All predictions run locally — no external AI APIs are called. GitHub Actions fetches fresh FPL data every run, re-scores all players, and solves the MILP. Nothing is hardcoded between gameweeks.

**Scoring model:** FPL's own `ep_next` × P(start) × fixture-difficulty multiplier for the immediate GW. For subsequent GWs the base rate is a reliability-adjusted points-per-game — raw current-season PPG regressed toward a position / `ep_next` prior so a one- or two-game sample can't inflate the projection — then scaled by FDR. The result is a 6-GW forward projection per player, which the MILP uses to find the optimal squad and transfer.

**DEFCON:** The training data includes CBIT, recoveries, and tackles from 2025-26 onward. Players with consistently high defensive activity score higher on the DC model sub-head, so DEFCON potential is captured indirectly. FPL's own `ep_next` also includes the DEFCON bonus in its expected-points calculation (60% weight here), so it's partially accounted for. The bot does not predict threshold-crossing probability explicitly — that would require match-level simulation.

---

## Immediate Action — GW14

**Captain:** Wirtz (6.80 xPts → 13.60 effective with double)  
**Vice:** Rudoni (6.11 xPts)  
**Transfer:** OUT Belloumi (£5.1m) → IN Szoboszlai (£6.8m)  
**Transfer:** OUT Cherki (£7.5m) → IN Gibbs-White (£7.9m)  
**Bank after:** £0.5m  
**FT next GW:** 1  

---

## Why the Bot Chose This Squad

### Starting XI

- **Tzolakis** (GKP, £4.7m): 4.50 xPts for GW14, ranked #1/11 among GKPs in candidate pool. Hull City fixture. P(start) 90%.
- **Gabriel** (DEF, £8.1m): 3.01 xPts for GW14, ranked #28/47 among DEFs in candidate pool. Arsenal fixture. P(start) 90%.
- **Konsa** (DEF, £4.8m): 2.74 xPts for GW14, ranked #36/47 among DEFs in candidate pool. Arsenal fixture. P(start) 90%.
- **Vuskovic** (DEF, £5.4m): 2.81 xPts for GW14, ranked #32/47 among DEFs in candidate pool. Brighton fixture. P(start) 90%.
- **Gibbs-White** (MID, £7.9m): 5.25 xPts for GW14, ranked #4/74 among MIDs in candidate pool. Nott'm Forest fixture. P(start) 90%.
- **Groß** (MID, £6.4m): 4.26 xPts for GW14, ranked #10/74 among MIDs in candidate pool. Brighton fixture. P(start) 90%.
- **Rudoni** (MID, £5.0m) [**Vice**]: 6.11 xPts for GW14, ranked #2/74 among MIDs in candidate pool. Coventry City fixture. P(start) 90%.
- **Szoboszlai** (MID, £6.8m): 5.24 xPts for GW14, ranked #5/74 among MIDs in candidate pool. Liverpool fixture. P(start) 90%.
- **Wirtz** (MID, £7.8m) [**CAPTAIN**]: Highest projected return in the squad: 6.80 xPts (13.59 effective with captain double). Ranked #1/74 among MIDs in the 150-player candidate pool. Captain is always the highest-xPts player in the XI.
- **Evanilson** (FWD, £6.7m): 4.03 xPts for GW14, ranked #6/18 among FWDs in candidate pool. Bournemouth fixture. P(start) 90%.
- **Haaland** (FWD, £15.7m): 4.58 xPts for GW14, ranked #3/18 among FWDs in candidate pool. Man City fixture. P(start) 90%.

### Bench

*Bench picks are weighted at 10% in the MILP objective. The optimizer intentionally spends budget on the starting XI and uses bench slots for legal squad shape.*

- **De Cuyper** (DEF, £5.6m): 2.64 xPts. Budget saved here funds the premium XI picks.
- **N.Jackson** (FWD, £7.2m): 3.07 xPts. Budget saved here funds the premium XI picks.
- **Bogle** (DEF, £4.9m): 0.00 xPts. Budget saved here funds the premium XI picks.
- **Trafford** (GKP, £5.1m): 4.23 xPts. Budget saved here funds the premium XI picks.

---

## Transfer Decision

**OUT:** Belloumi (£5.1m, 3.12 xPts GW14)
**IN:** Szoboszlai (£6.8m, 5.24 xPts GW14)
**Net this week:** +2.12 xPts

Szoboszlai projects 5.24 xPts vs Belloumi's 3.12 — a 2.12 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.
**OUT:** Cherki (£7.5m, 2.84 xPts GW14)
**IN:** Gibbs-White (£7.9m, 5.25 xPts GW14)
**Net this week:** +2.41 xPts

Gibbs-White projects 5.25 xPts vs Cherki's 2.84 — a 2.41 xPts improvement this GW alone. The MILP confirmed this swap also improves the full 6-GW plan after accounting for future fixtures and the value of free transfers.

---

## Players We Considered But Didn't Pick

### GW12 Standout Performers — Why They're Not In Your Squad

*(A big GW score doesn't automatically trigger a transfer — the bot's 6-GW forward model uses EWMA form features that smooth out single-match spikes. One hot game shifts the model's view less than you'd expect.)*

- **Longstaff** (MID, Leeds): **19 pts in GW12** (2 goals, 1 assist, clean sheet). Not transferred in — Forward projection: 3.86 xPts for GW14 (ranked #34 overall). This is below our lowest-ranked MID in the squad (4.26 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Maddison** (MID, Spurs): **16 pts in GW12** (2 goals, clean sheet). Not transferred in — Forward projection: 3.25 xPts for GW14 (ranked #63 overall). This is below our lowest-ranked MID in the squad (4.26 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Ajer** (DEF, Brentford): **14 pts in GW12** (1 goal, clean sheet). Not transferred in — Forward projection 3.97 xPts (ranked #31 overall) is competitive, but bringing them in at £4.6m would require dropping a player the MILP values more over the full 6-GW horizon.
- **O.Dango** (MID, Brentford): **14 pts in GW12** (3 assists, clean sheet). Not transferred in — Forward projection 4.82 xPts (ranked #10 overall) is competitive, but bringing them in at £6.2m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Slater** (MID, Hull City): **13 pts in GW12** (1 goal, 1 assist, clean sheet). Not transferred in — Forward projection 4.50 xPts (ranked #17 overall) is competitive, but bringing them in at £4.5m would require dropping a player the MILP values more over the full 6-GW horizon.
- **Wilson** (FWD, Brentford): **12 pts in GW12** (2 goals). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Emegha** (FWD, Chelsea): **12 pts in GW12** (2 goals). Not transferred in — Forward projection 5.22 xPts (ranked #7 overall) is competitive, but bringing them in at £4.9m would require dropping a player the MILP values more over the full 6-GW horizon.
- **McBurnie** (FWD, Hull City): **12 pts in GW12** (1 goal, 1 assist, clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Gomes** (MID, Aston Villa): **11 pts in GW12** (1 goal). Not transferred in — Forward projection: 3.93 xPts for GW14 (ranked #33 overall). This is below our lowest-ranked MID in the squad (4.26 xPts). The EWMA form model smooths over single-match spikes — a big GW shifts the average less than the raw score suggests.
- **Gudmundsson** (DEF, Leeds): **11 pts in GW12** (1 assist, clean sheet). Not transferred in — Their 6-GW projected return sits outside the top-150 candidate pool. The EWMA model hasn't built enough forward-looking form from this performance to move them into contention yet.
- **Robertson** (DEF, Spurs): **11 pts in GW12** (1 assist, clean sheet). Not transferred in — Forward projection 2.63 xPts (ranked #113 overall) is competitive, but bringing them in at £4.3m would require dropping a player the MILP values more over the full 6-GW horizon.

### Highest-Projected Players Not In Your Squad

- **Barnes** (MID, Newcastle, £6.2m, 5.77 xPts): ranked #3 overall. £6.2m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Silva** (DEF, Bournemouth, £5.2m, 5.40 xPts): ranked #4 overall. £5.2m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Emegha** (FWD, Chelsea, £4.9m, 5.22 xPts): ranked #7 overall. £4.9m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Muniz** (FWD, Fulham, £5.3m, 5.07 xPts): ranked #8 overall. £5.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Hill** (DEF, Bournemouth, £5.8m, 5.00 xPts): ranked #9 overall. £5.8m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **O.Dango** (MID, Brentford, £6.2m, 4.82 xPts): ranked #10 overall. £6.2m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Muharemović** (DEF, Leeds, £5.3m, 4.68 xPts): ranked #12 overall. £5.3m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.
- **Elvedi** (DEF, Leeds, £4.5m, 4.68 xPts): ranked #11 overall. £4.5m is hard to fit within £100m without dropping a player the MILP values more over 6 GWs.

---

## Chip Schedule

| GW | Chip | Est. Gain |
|---:|---|---:|
| 17 | Triple Captain | +7.1 pts |

*Hold all chips this GW — the model currently prefers Triple Captain in GW17 (+7.1 pts). 6 GW(s) remain before this chip set expires with 1 chip(s) unused; expiry only softens thresholds and never forces a chip.*

---

## GW-by-GW Plan

|   GW | Transfers                                   | Chip           | Captain   | Vice        |   XI xPts |   Bench xPts |   Hits |   FT→ | Bank   |
|-----:|:--------------------------------------------|:---------------|:----------|:------------|----------:|-------------:|-------:|------:|:-------|
|   14 | Szoboszlai ← Belloumi, Gibbs-White ← Cherki | —              | Wirtz     | Rudoni      |     56.12 |         9.94 |      0 |     1 | £0.5m  |
|   15 | Ajer ← Gabriel                              | —              | Wirtz     | Gibbs-White |     59.65 |        13.7  |      0 |     1 | £3.9m  |
|   16 | Tavernier ← Rudoni                          | —              | Haaland   | Wirtz       |     65.52 |        14.34 |      0 |     1 | £1.9m  |
|   17 | Roll                                        | Triple Captain | Wirtz     | Szoboszlai  |     63.61 |        15.71 |      0 |     2 | £1.9m  |
|   18 | Roll                                        | —              | Wirtz     | Tavernier   |     63.42 |        15.44 |      0 |     3 | £1.9m  |
|   19 | Roll                                        | —              | Wirtz     | Gibbs-White |     64.6  |        15.51 |      0 |     4 | £1.9m  |

---

## Starting XI — GW14

**GKP:** **Tzolakis**  
**DEF:** **Gabriel** | **Konsa** | **Vuskovic**  
**MID:** **Groß** | **Rudoni** | **Wirtz**(C) | **Szoboszlai** | **Gibbs-White**  
**FWD:** **Evanilson** | **Haaland**  

**Bench:** De Cuyper | N.Jackson | Bogle | Trafford