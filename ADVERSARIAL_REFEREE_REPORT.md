# Independent Adversarial Refereeing Report — Gaia DR4 6308812594204740352 (`WISE J150254.71-141250.4`)

**Author:** David Jiménez Alba (`@noemascope` / `@Belzedar94`)  
**Date:** 2026-12-10  
**Offline verifier:** `python3 scripts/reproduce_all_numbers.py`

| Check | Hypothesis Tested | Result | Quantitative Proof |
|---|---|---|---|
| **D1** | Background galaxy behind `W3`? | **PASS** | Direct 2D AllWISE Atlas (`2250m137_ac51`) centroiding gives `W3-W1 = 0.20"`; empirical 1-deg cone has only 4 bright red `W3 <= 8.46` sources -> **`P_chance = 1.23e-8` (1 in 81 million)**. |
| **D2** | NEOWISE scan parity or color-drift artifact? | **PASS** | Removing semi-annual scan parity (`H2-H1 = +0.0455m`) still leaves `sigma_W2 = 0.0426m` (`2.8x` above 10 field controls `0.0154m`); subtracting 28 stacked all-sky red controls (`0.0078m`) leaves `0.0366m`; independent **unWISE coadds** recover `Delta W2 = 0.111m` vs `0.003m` across 12 red controls. |
| **D3** | Optical variability or SPHEREx discontinuity? | **PASS** | 572 clean ZTF epochs stay flat (`sigma_r = 0.020m`); 2025 SPHEREx DR1 resolves a smooth continuum rising to `2.55x` photosphere at `4.95 um`. |
| **D4** | DR3 vs DR4 RV / RUWE transparency | **PASS (CAVEAT)** | DR4 shows spotless `RUWE = 0.987` and 28 flat RVs (`-17.21 +/- 0.62 km/s`), while DR3 had `RUWE = 1.367` and `-21.15 +/- 2.03 km/s` (8 transits); flagged openly for RV follow-up. |
