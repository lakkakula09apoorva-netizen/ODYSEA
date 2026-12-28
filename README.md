# ODySEA — Antarctic voyage decision support (prototype)

Decision support only. **Not certified for navigation. The Master retains authority.**

**Ocean Dynamics & Sea-Ice Analytics (ODySEA)** is an Antarctic maritime decision-support research prototype. This v0.3 implementation combines sea-ice ensemble forecasting, probabilistic iceberg-drift modelling, environmental risk layers and multi-objective voyage routing. A Streamlit dashboard and FastAPI endpoints expose the standalone routing core.

## Key Features

- Residual XGBoost sea-ice ensemble forecasting (scikit-learn fallback).
- Chance-constrained route planning with ice, wind, iceberg exposure and current-aware route costs.
- Comparison of route alternatives using estimated travel time, distance, fuel and risk.
- Monte Carlo iceberg drift and historical tracking intelligence through USNIC/BYU data.
- Synthetic demonstration mode and a separate live-data routing mode with clearly identified inputs.
- Streamlit dashboard, documented FastAPI endpoints and automated core tests.

## Architecture

```mermaid
flowchart LR
    A[Sea ice observation or synthetic input] --> E[Ice forecast / ice risk grid]
    B[Wind and ocean currents] --> F[Environmental routing costs]
    C[Iceberg positions and tracking history] --> G[Drift ensemble and exposure]
    E --> H[Chance-constrained route planner]
    F --> H
    G --> H
    H --> I[Route alternatives and metrics]
    I --> J[Streamlit dashboard]
    I --> K[FastAPI endpoints]
```

## Technology Stack

Python, NumPy, SciPy, Pandas, scikit-learn/XGBoost, Xarray, NetCDF, PyProj, Streamlit, Folium and FastAPI.

## Project Structure

```text
ODYSEA/
├── app.py                 # Streamlit dashboard
├── odysea/                # Forecasting, drift, routing, fuel and live data loaders
│   └── api.py             # FastAPI endpoints
├── scripts/
│   ├── selftest.py        # Synthetic end-to-end core demonstration
│   └── download_live_data.py
├── tests/test_core.py     # Automated core tests
├── requirements.txt
├── requirements-live.txt
├── requirements-optional.txt
├── CHANGELOG.md
└── PORTING.md             # Guide for porting to a separate React application
```

## Getting Started

Create a virtual environment in the project root:

```bash
python -m venv .venv
```

Activate it using `.\.venv\Scripts\Activate.ps1` in Windows PowerShell, or `source .venv/bin/activate` on Linux/macOS. Then install dependencies:

```bash
python -m pip install -r requirements.txt
python scripts/selftest.py
python -m unittest discover -s tests -v
```

Start the dashboard:

```bash
streamlit run app.py
```

Or start the API:

```bash
uvicorn odysea.api:app
```

API documentation is available at `http://127.0.0.1:8000/docs`.

The synthetic demonstration does not require the original NetCDF data. Downloaded datasets are excluded from the repository. If you have the optional historical Copernicus input from an authorized source, place it at `data/copernicus/bharati_sea_ice_feb_mar_2024.nc`; otherwise use the synthetic demo. To use current observations and forecasts, follow the live-data instructions below.

## Modes
| Mode | Ice source | Notes |
|---|---|---|
| Existing Demo Routes | synthetic scenario, or your own NetCDF (`ice(time,lat,lon)`, optional `u10,v10,sst`) | labelled SYNTHETIC unless a NetCDF is given |
| Live NOAA Routes | `data/live/antarctic_ice_nsidc.nc` (NOAA/NSIDC G10016 V4, Antarctic daily SIC) + `data/live/antarctic_currents*.nc` (Copernicus Marine global daily currents; newest file is used) | one ice observation, **not an ice forecast**; currents are model analysis/forecast fields and affect route cost/time; never falls back to demo routes |

API: `POST /plan`, `POST /plan/live`, `GET /legs`, `GET /health`.

### Download the live routing inputs

1. Install the normal dependencies: `pip install -r requirements.txt`
2. Install the Copernicus downloader: `pip install -r requirements-live.txt`
3. Create a free account at [Copernicus Marine](https://data.marine.copernicus.eu/) and configure the client once with `copernicusmarine login`.
4. From the project root, run: `python scripts/download_live_data.py`

The script searches the previous 15 calendar days for the newest public NOAA/NSIDC G10016 V4 Antarctic daily file and saves it as `data/live/antarctic_ice_nsidc.nc`. It then subsets the Copernicus global daily current dataset to the ODySEA region and saves `data/live/antarctic_currents_route.nc`. If the newest NOAA file has not yet been published, it tries earlier dates. Copernicus Marine account credentials are required for the current subset download; do not put credentials in source code.

The loader reads the NOAA CF projection metadata, concentration, QA and standard-deviation fields; it reads Copernicus eastward/northward currents (`uo`, `vo`) at the shallowest depth. The latest available current time is projected along each route segment and affects route cost, estimated transit time and fuel comparison. Missing current values are treated as neutral flow (0 m/s); missing/invalid NOAA ice remains blocked. These currents are model analysis/forecast fields, not direct current-meter observations. NOAA/NSIDC G10016 V4 is near-real-time and preliminary; replace it with the final CDR when that is published.

## What the router does
1. Bagged residual-XGBoost ensemble + initial-state noise → ice ensemble.
2. Chance-constrained routing: cells with P(ice ≥ limit) > `p_block` are blocked; routes whose ensemble exceedance > 50 % are rejected.
3. Monte-Carlo iceberg drift → exposure probability field **inside** routing.
4. Gale/storm wind cost inside routing. Pareto filter over distance, time, fuel, ice risk, berg exposure.
5. P10–P90 time and fuel per route. Sparse graph and SciPy Dijkstra; route computation time depends on the input grid and environment.

## Validation

The prepared source passed all 20 core unit tests and the synthetic end-to-end self-test, producing route options for all three voyage legs using the scikit-learn fallback. These checks validate prototype behaviour on synthetic data, not real-world navigation accuracy. Live-data downloads and the dashboard were not run in the test environment.

## Honest status
- Fuel/speed constants, the 0.80 ice limit, drift coefficients and buffers are **assumed prototype values**.
- Fuel is for **comparing options**, not a prediction of tonnes burned.
- Forecast horizon is days; legs are weeks: beyond the horizon the router uses worst-day ice.
- Demo mode mixes real USNIC iceberg positions with synthetic ice/wind: fine for a demo, meaningless for a decision.
- USNIC download URL in `odysea/nic.py` is unverified; you can override it with the env var `USNIC_CSV_URL` or load a saved weekly file with `nic.load_csv(path)`.
- Live mode and the Streamlit UI were not executed in the environment these changes were made in (no network / packages) — run `streamlit run app.py` once and check both modes.
- Not validated against a real ship track.

See `CHANGELOG.md` for the original v0.3 changes and `PORTING.md` for adapting this routing core to a separate FastAPI/React application.

## Live wind + iceberg-history integration (added)

Run the live-data downloader after installing the requirements and logging in to Copernicus Marine:

```powershell
pip install -r requirements.txt
pip install -r requirements-live.txt
copernicusmarine login
python scripts\download_live_data.py
```

The downloader now also retrieves:

- `data/live/antarctic_wind_forecast.nc`: ECMWF IFS 0.25 10 m wind speed/direction forecast via the Open-Meteo ECMWF API, sampled on a coarse Antarctic grid and interpolated to the ODySEA route grid.
- `data/live/byu_iceberg_consolidated_v8.zip`: BYU/NIC historical iceberg tracks (1978–22 April 2025).

Live route planning now uses observed NOAA/NSIDC sea ice, Copernicus surface currents, and the ECMWF wind forecast together. Wind policy: gale cells (>=17.2 m/s) receive a route-cost penalty; storm cells (>=24.5 m/s) receive a stronger penalty; hurricane-force cells (>=32.9 m/s, about 64 kt) are excluded from normal routing. Route metrics report gale/storm/hurricane-force distance. This is a prototype decision-support policy, not a certified navigation rule.

The Iceberg Intelligence table joins live USNIC iceberg IDs to the BYU/NIC consolidated historical tracks and shows first/last recorded dates, tracked span, years since first record, and observation count. These are **tracking-history** measures, not the physical age of an iceberg. Historical database coverage is through 22 April 2025; the USNIC live feed supplies current positions separately.

Wind forecasts are time-limited and spatially sampled at 3-degree intervals before interpolation. The app reports the forecast validity time; refresh the downloader regularly. Do not treat this prototype as a substitute for official ice charts, marine forecasts, ice-pilot advice, or vessel-specific safety procedures.
