# SWARM A — Orbit Determination and Maneuver Detection

EKF-based orbit determination for ESA's SWARM Alpha satellite (NORAD ID 39452) with Mahalanobis maneuver detection and SGP4 validation.

**Data:** ESA GPSxNAV_1B SP3, October 8–22 2024 (30 min cadence)  
**Tools:** Python, Orekit, Space-Track API

---

## What it does

- **State estimation** — EKF via Orekit `KalmanEstimator`, position and velocity in EME2000 from onboard GPS PV measurements
- **Maneuver detection** — Mahalanobis distance on pre-fit innovations flagged against χ²(6) at 99.9% confidence
- **Three-scenario validation** — full data, maneuver gap (Oct 15), quiet gap (Oct 12)
- **TLE comparison** — 24h free numerical propagation from Oct 22 filter end state vs SGP4

## Filter parameters

| | |
|---|---|
| Gravity | Holmes-Featherstone 8×8 |
| Atmosphere | NRLMSISE-00 + CSSI space weather |
| Spacecraft | Cd = 2.2, area = 0.97 m² |
| Q | diag(1, 1, 1, 1×10⁻⁴, 1×10⁻⁴, 1×10⁻⁴) |
| P₀ | diag(10⁶, 10⁶, 10⁶, 100, 100, 100) |
| Measurement noise | σ_pos = 10 m, σ_vel = 0.1 m/s |

## Key results

- Filter tracks GPS to within ±10 m across the full observation window
- Maneuver flagged at re-acquisition **2024-10-16 00:30 GPS**. Consistent with confirmed SWARM A formation maintenance burn on October 15
- TLE comparison: divergence grows from ~0.8 km to ~3.5 km over 24h, driven by accumulated error during the free propagation

## Setup

**Requirements**

```bash
pip install -r requirements.txt
```

Orekit requires Java — install OpenJDK 11+ and set `JAVA_HOME`.

**Space-Track credentials**

Create a `.env` file in the repo root:

```
SPACETRACK_USER=your_email
SPACETRACK_PASS=your_password
```

**Orekit data**

`download_orekit_data_curdir()` runs automatically on first execution (~60 MB download).

**Run**

Open `swarm_a_orbit_determination.ipynb` and run all cells top to bottom.

## Files

```
swarm-od/
├── swarm_a_orbit_determination.ipynb
├── swarm_a_oct2024_full.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Data source

ESA [SWARM Level-1b](https://earth.esa.int/eogateway/missions/swarm) GPS navigation product (GPSxNAV_1B), downsampled from 1 Hz to 30-minute cadence.
