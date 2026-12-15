# EpiSpatial-SDSS: Spatio-Temporal Epidemiological Decision Support System

An interactive, browser-based Spatial Decision Support System (SDSS) and metapopulation epidemiology workbench modeling climate-forced infectious disease transmission, gravity-driven human mobility, and multi-intervention public health policy outcomes across interconnected districts.

**[Launch Live Spatial SDSS](https://KaranveerSinghB.github.io/epispatial-sdss/)** *(Enable GitHub Pages on your `main` branch to activate this link)*

---

## Overview

Vector-borne and climate-sensitive infectious diseases respond nonlinearly to local temperature anomalies, precipitation-driven breeding habitats, vegetation cover, and inter-regional transit networks. **EpiSpatial-SDSS** provides a zero-dependency simulation environment where researchers and public health analysts can:

1. **Simulate Spatio-Temporal Outbreak Dynamics (`index.html`):** Model coupled Susceptible–Exposed–Infectious–Recovered–Vaccinated ($SEIR\text{-}V$) compartments across 8 heterogeneous urban, peri-urban, and rural districts in real time.
2. **Test Environmental & Policy Interventions:** Dynamically adjust ambient temperature, CHIRPS-style precipitation anomalies, and gravity-model mobility coupling while toggling targeted larviciding/vector control, ring vaccination, and inter-district travel restrictions.
3. **Execute Automated Policy Sweeps:** Run a built-in 4-regime temperature sweep across 120-day outbreak horizons and export publication-ready Chart.js PNG figures alongside raw CSV epidemiological telemetry.

---

## Mathematical & Epidemiological Formulation

* **Metapopulation $SEIR\text{-}V$ Dynamics:** Each district $i$ evolves via coupled ordinary differential equations tracking Susceptible ($S_i$), Exposed ($E_i$), Infectious ($I_i$), Recovered ($R_i$), and Vaccinated ($V_i$) populations:
  $$\lambda_i(t) = \beta_{\text{eff},i}(t)\frac{I_i}{N_i} + \alpha_{\text{mob}} \sum_{j \neq i} M_{ij}\frac{I_j}{N_j}$$
* **Briere Thermal Suitability Curve:** Vector-borne transmission rates ($\beta_{\text{eff},i}$) scale with local temperature $T_i(t)$ using an asymmetric Briere thermal performance response bounded by minimum ($T_{\min}$), optimal ($T_{\text{opt}}$), and maximum ($T_{\max}$) physiological thresholds:
  $$B(T) \propto T(T - T_{\min})\sqrt{\max(0, T_{\max} - T)}$$
* **Remote-Sensing Environmental Forcing:** Integrates district-level Normalized Difference Vegetation Index ($\text{NDVI}_i$), surface water availability, and seasonal monsoon cycles with precipitation anomalies to compute local Vector Suitability Indices and effective reproduction numbers ($R_t$).
* **Gravity-Model Spatial Mobility:** Inter-district pathogen importation weights ($M_{ij}$) scale proportionally to population product and inversely with Euclidean transit distance:
  $$M_{ij} \propto \frac{N_i N_j}{d_{ij}^{\gamma}}$$

---

## Supported Pathogen & Policy Modules

* **Disease Presets:**
  * **Dengue (*Aedes aegypti*):** Vector-driven transmission sensitive to temperature ($T_{\text{opt}} = 29.0^\circ\text{C}$), standing-water precipitation anomalies, and NDVI.
  * **Malaria (*Anopheles*):** Longer intrinsic/extrinsic incubation dynamics ($T_{\text{opt}} = 25.5^\circ\text{C}$) strongly coupled to wetland and riparian indices.
  * **Respiratory Viral Outbreak:** Direct human-to-human transmission governed by mobility coupling and seasonal temperature shifts.
* **Interactive Interventions:**
  * **Targeted Vector Control / Larviciding:** Suppresses local vector indices proportionally to intervention coverage.
  * **Ring Vaccination / Prophylaxis:** Triggers reactive immunization when district prevalence crosses outbreak detection thresholds.
  * **Inter-District Travel Restrictions:** Attenuates gravity-model edge fluxes by 85% to evaluate spatial containment.

---

## Repository Structure

```text
epispatial-sdss/
├── index.html    # Self-contained spatial canvas, SEIR-V solver, & Chart.js policy sweep engine
└── README.md     # Mathematical formulation, architecture, and usage guide
