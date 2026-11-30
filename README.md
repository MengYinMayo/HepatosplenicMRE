# Abdominal MRE Analysis Platform

** AI-Assisted Hepatosplenic MRI/MRE Image Analysis**  
Principal Investigator: Meng Yin, PhD  

---

## Overview

A portable, standardized MATLAB platform for converting abbreviated abdominal
MRE examinations into scalable multi-organ phenotypes for prognostic modeling
of portal hypertension, hepatic reserve, and body-composition vulnerability.

**Sequences processed:** 3-plane Scout · Dixon MRI (Water/Fat/FF/IP/OP) · 2D MRE

**Features extracted:** Liver/spleen volume · PDFF · Stiffness maps · Cross-organ
ratios · Abdominal muscle area · SAT area · Muscle:fat ratio · L1–L2 measures ·
Spatial heterogeneity descriptors

---

## Requirements

| Item | Version |
|------|---------|
| MATLAB | R2019b or later (R2025b recommended) |
| Image Processing Toolbox |
| Statistics & Machine Learning Toolbox |
| Deep Learning Toolbox | Required (Phase 4 — AI-assisted segmentation) |
---

## Current Segmentation Status

All production ROIs are currently drawn or refined manually by the user. The
app retains seed-assisted segmentation controls and internal placeholder state
for future deep-learning segmentation, but no deep-learning model is currently
loaded or used for research measurements.

---

## Project Layout

The repository root contains the application and launch scripts:

- `AbdominalMRE_App.m` — main programmatic App Designer class
- `setup_platform.m` — resets and configures the MATLAB path
- `RunTest.m` — convenience launcher

Canonical helper functions live only under `functions/`:

- `functions/io/` — DICOM parsing, series selection, and MRE construction
- `functions/registration/` — localizer loading and landmark propagation
- `functions/segmentation/` — Dixon volume construction and future
  segmentation extensions

Run `setup_platform.m` before launching the app when the MATLAB path may contain
older copies of these functions.

---

## Deployment

The platform is designed for **identical deployment** at:
- **Mayo Clinic** — model development
- **UCSD** — external validation

Both sites use `platform_config.json` to ensure harmonized feature definitions
and identical feature-generation rules, so external validation tests model
transportability rather than processing differences.

---

## License

Mayo Clinic Internal Research Use. Not for clinical deployment without
institutional review.

