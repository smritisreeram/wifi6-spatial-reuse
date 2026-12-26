# Data-Driven Performance Modeling of IEEE 802.11ax Spatial Reuse Using Gradient Boosting Regressors

Project page and manuscript for **Data-Driven Performance Modeling of IEEE 802.11ax Spatial Reuse Using Gradient Boosting Regressors** (Smriti Sreeram\*, Debadutta Khadanga, Jaya Subalakshmi Ramamoorthi; \*presenting author), **accepted to IEEE ACCT 2027**.

[![Venue: IEEE ACCT 2027](https://img.shields.io/badge/Venue-IEEE%20ACCT%202027-0f766e.svg)](https://smritisreeram.github.io/wifi6-spatial-reuse/)
[![Project Page](https://img.shields.io/badge/Project-Page-2563eb.svg)](https://smritisreeram.github.io/wifi6-spatial-reuse/)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF-dc2626.svg)](Data-Driven%20Performance%20Modeling%20of%20IEEE%20802.11ax%20Spatial%20Reuse%20Using%20Gradient%20Boosting%20Regressors.pdf)
[![Dataset: ITU-ML5G-PS-004](https://img.shields.io/badge/Dataset-ITU--ML5G--PS--004-d97706.svg)](https://doi.org/10.5281/zenodo.5575058)

> **Project Page:** [https://smritisreeram.github.io/wifi6-spatial-reuse/](https://smritisreeram.github.io/wifi6-spatial-reuse/) (served via GitHub Pages from `main` -> `/ (root)`)

---

## Overview

Spatial reuse (SR) in IEEE 802.11ax allows a station to ignore inter-BSS transmissions below an adjustable OBSS/PD threshold, trading higher spatial concurrency against interference and transmit-power caps. Because packet-level simulation (such as Komondor) is too slow for interactive exploration, we train Optuna-tuned gradient-boosted regressors (**XGBoost**, **LightGBM**, and **CatBoost**) on all **42,000 Komondor simulations** (83,013 labelled stations across 2,000 deployments) from the public **ITU AI/ML Challenge 2021** spatial-reuse dataset using only **13 geometry- and configuration-derived features** computed by a single shared radio model.

### Key Findings

| Finding | Metric | Result |
|---|---|---|
| **5-Fold Grouped CV (Real)** | CatBoost RMSE / $R^2$ (deployment-grouped) | `10.66 ± 0.49 Mbps` / `0.821 ± 0.014` |
| **Unseen Hold-Out (400 Deployments)** | CatBoost MAE / RMSE / $R^2$ ($n = 16,464$) | **`6.20 Mbps`** / `11.45 Mbps` / **`0.801`** (vs. `19.53 Mbps` mean baseline) |
| **Scenario Breakdown** | Scenario 2 (1-4 STA/AP) vs. Scenario 1 (1 STA/AP) | `MAE 3.80 Mbps` ($R^2 = 0.707$) vs. `13.26 Mbps` ($R^2 = 0.521$) |
| **OBSS/PD Curve Tracking** | Peak mean throughput (Komondor vs. CatBoost) | `-77 dBm` (`27.8 Mbps`) vs. `-75 dBm` (`~2.7 Mbps` log-retransform offset) |
| **TreeSHAP Top Drivers** | Mean \|SHAP\| in $\log(1 + \text{Mbps})$ ($n = 2,000$) | `num_stas_in_bss` (`0.48`), `interferer_rssi_dbm` (`0.19`), `distance_to_nearest_obss_ap_m` (`0.19`) |
| **Two-Cell Demo Sweep** | Total throughput at `-82 dBm` -> `-75 dBm` (best) | `150.58 -> 155.54 Mbps` (`+3.3%`, Jain `0.990`, PER `0.366 -> 0.509`) |
| **Deployment Threshold Audit** | BSS A throughput gain vs. `-82 dBm` (400 unseen) | Model sweep `+5.6%` (`42%` oracle) vs. Fixed `-77 dBm` `+6.3%` (`47%`) vs. Oracle `+13.2%` |
| **Surrogate Serving Speed** | 5-AP, 30-STA layout on laptop CPU (206 tests) | `~5.5 ms` per `/predict` · `~0.1 s` per 21-point `/sweep` |
| **Synthetic PER & Fixed Scope** | Synthetic PER hold-out $R^2$ (Eq. 4 formula fit) | `0.998` (formula replication only; width/CW/TX power fixed in real ITU data) |

---

## Repository Structure

```text
.
├── index.html
├── Data-Driven Performance Modeling of IEEE 802.11ax Spatial Reuse Using Gradient Boosting Regressors.pdf
├── static/
│   ├── css/
│   │   └── index.css
│   ├── js/
│   │   └── carousel.js
│   └── images/
│       ├── teaser.svg
│       ├── compare_twocell.svg
│       ├── compare_scen2.svg
│       ├── compare_scen1.svg
│       ├── compare_limits.svg
│       ├── fig_model_accuracy.svg
│       ├── fig_obsspd_sweeps.svg
│       ├── fig_shap_left.svg
│       ├── fig_pdp_right.svg
│       ├── fig_threshold_audit.svg
│       └── framework.svg
└── README.md
```

---

## Dataset & Scope

- **Real Throughput Data:** Public [ITU AI/ML Challenge 2021 IEEE 802.11ax Spatial Reuse Dataset](https://doi.org/10.5281/zenodo.5575058) (`ITU-ML5G-PS-004`, CC BY 4.0), generated with the Komondor simulator (42,000 simulations, 2,000 deployments, 83,013 labelled station rows).
- **Explicit Dataset Limitations:** In the real ITU dataset, channel width (`20 MHz`), minimum contention window (`CW_min = 16`), transmit power (`20 dBm`), and unique per-BSS colors are held constant, and packet error rate (PER) is not reported. Accordingly, the PER regressor is trained on a documented analytical synthetic generator (111,501 station rows across 4,000 scenarios) and its $R^2 = 0.998$ score reflects formula replication rather than real wireless link measurements.

---

## Local Preview

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

---

## Citation

If you find this work useful in your research, please cite:

```bibtex
@inproceedings{sreeram2027spatialreuse,
  title     = {Data-Driven Performance Modeling of IEEE 802.11ax Spatial Reuse Using Gradient Boosting Regressors},
  author    = {Smriti Sreeram and Debadutta Khadanga and Jaya Subalakshmi Ramamoorthi},
  booktitle = {IEEE ACCT 2027},
  year      = {2027},
  note      = {Accepted}
}
```
