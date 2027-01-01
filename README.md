# Surveillance Camera Map — Atlas of Watched Streets

**How much extra distance buys how much less exposure?** A route-privacy
study on a *fictional* grid city: synthetic cameras watch synthetic streets,
and a Dijkstra search trades route length against camera exposure with one
knob, the privacy weight λ.

> **Defensive & synthetic only.** Every city, building and camera here is
> generated from a seed. There is no real camera data, no real place, and no
> scraping anywhere in this project. The point is privacy engineering:
> measuring the cost of being watched less, and arguing for systems and
> streets that collect less in the first place. Do not point this at real
> surveillance infrastructure — it deliberately has no way to ingest any.

## Measured results (actually run, not estimated)

Benchmark: **1,000 random origin→destination routes** across fresh seeded
cities (a new 28×20 city, 14 cameras, every 50 routes; OD pairs at least 40%
of the city span apart), shortest route (λ = 0) vs private route (λ = 2.5):

| Measure | Result |
|---|---|
| Routes with strictly less exposure | **900 / 1,000** (100 unchanged — already private) |
| Mean exposure reduction | **59.5%** (median 64.3%) |
| Mean detour paid for it | **+7.9%** length (median +5.0%) |
| Mean route length | 22.30 → 24.02 cells |
| Mean total exposure | 4.32 → 1.40 |
| Wall time for all 1,000 comparisons (+ sweep below) | ~9 s, pure Python |

The tradeoff curve over the same 1,000 routes — note the diminishing
returns, which is the interesting part:

| λ (privacy weight) | Mean detour | Mean exposure reduction |
|---|---|---|
| 0.5 | +1.0% | −31.5% |
| 1.0 | +3.2% | −44.3% |
| 2.5 | +7.9% | −59.5% |
| 5.0 | +12.4% | −67.3% |
| 10.0 | +17.7% | −72.2% |

A tiny detour buys a third of the privacy; the last few percent of exposure
are the expensive ones. Reproduce with
`python3 -m surveillance_map.demo --routes 1000` (seeded, so the numbers
match; only the wall time varies).

One worked example (seed-42 city, corner to corner, λ = 2.5): shortest
38.97 cells with exposure 9.76 and 13 exposed cells walked; private route
41.31 cells (**+6.0%**) with exposure 5.51 (**−43.6%**) and 7 exposed cells.
In that city 107 of 436 street cells (24.5%) are watched at all — most
privacy is won simply by routing through the unwatched majority.

## How it works

- **City** (`generate_city`): 28×20 grid, building blocks placed with a
  one-cell street moat so the map never seals shut, 14 cameras on street
  cells looking along compass directions.
- **Exposure** (`compute_exposure`): each camera covers a cone (field of
  view + range). A cell's exposure is the sum over cameras that can see it
  of a contribution decaying with distance and softening toward the cone
  edges. **Buildings block line of sight**, so the street behind a block is
  genuinely dark.
- **Routing** (`find_route`): Dijkstra over the 8-connected grid graph
  (diagonals may not cut corners through buildings). Entering a cell costs
  `step_length + λ × exposure[cell]`. λ = 0 is the plain shortest path;
  larger λ trades distance for privacy.
- **Comparison** (`compare_routes`, `pareto_sweep`, `benchmark`): length,
  total/mean/peak exposure, exposed cells walked, detour % and exposure
  reduction % — for one route, a λ sweep, or 1,000 random routes.

## The map plate (`index.html`)

A self-contained cartographic UI — no build step, no external assets. The
same model is re-implemented in JavaScript in the page: canvas grid city
with building blocks, camera view cones, an exposure heat-wash, animated
drawing of both routes with a travelling dot, a λ slider (0 = fastest,
10 = ghost), a live shortest-vs-private stats table, and the λ tradeoff
curve. Click streets to move Start/Goal, generate new seeded cities, or
take a random route. Hovering shows each cell's grid reference and exposure.

## Run it

```bash
cd surveillance-camera-map

# Interactive map (any static server, or just open the file)
python3 -m http.server 8000        # then http://localhost:8000

# CLI demo: ASCII map + worked example + benchmark
python3 -m surveillance_map.demo --routes 1000
python3 -m surveillance_map.demo --routes 200 --weight 5 --seed 7

# Tests (27, stdlib unittest, no dependencies)
python3 -m unittest discover -s tests -v
```

Python 3.10+, standard library only.

## Files

```
surveillance_map/core.py   grid city, cameras, exposure, Dijkstra, benchmark
surveillance_map/demo.py   CLI: ASCII map, example comparison, benchmark
surveillance_map/__init__.py
index.html                 cartographic map UI (canvas, λ slider, stats)
tests/test_core.py         27 unittests: cones, occlusion, routing, benchmark
```

## Interview line

"I built a route-privacy simulator on a fictional grid city — cameras with
view cones and building occlusion produce a per-cell exposure map, then
Dijkstra with a privacy-weighted cost trades distance against exposure;
over 1,000 random routes, a mean 7.9% detour cut exposure by 59.5%, with
clear diminishing returns as the weight grows."

## Safety / ethics

Synthetic data only, by design: there is no importer for real camera
locations and the cities are invented. The defensive framing matters — this
quantifies what surveillance coverage costs the people walking through it,
which is an argument for data minimisation, not a tool for evading real
security systems.
