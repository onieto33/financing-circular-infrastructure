# Financing Circular Infrastructure under Fiscal Constraints

## Overview

This repository contains the computational model supporting the manuscript:

**Financing Circular Infrastructure under Fiscal Constraints: From Investment Viability to Capacity Deployment**

The model integrates System Dynamics (SD), regional Input–Output (I–O) analysis, and lifecycle greenhouse gas (GHG) assessment to evaluate public grants and loan guarantees for financing circular recovery infrastructure under fiscal constraints.

The empirical application focuses on municipal waste recovery in the Basque Country over 2026–2035.

## Model structure

The computational framework includes:

- Private investment viability and project valuation.
- Public grants and loan guarantees.
- Annual fiscal-commitment limits.
- Intertemporal allocation of fiscal resources.
- Dynamic recovery-capacity deployment.
- Regional economic effects.
- Lifecycle GHG savings.
- Sensitivity analysis.
- Numerical validation.

## Repository structure

- `SD_IO_GHG_Model.ipynb`: computational model and replication of numerical results.
- `requirements.txt`: Python dependencies.
- `data/`: input data documentation and datasets where redistribution is permitted.

## Input data

The model uses six input files derived from the following sources:

| File | Source |
|---|---|
| `coefficientes_tecnicos.xlsx` | Eustat |
| `TablaIOEuskadi.xlsx` | Eustat |
| `demanda_c.xlsx` | Eustat |
| `Basque2024.csv` | Basque Government |
| `Bizkaia2021.csv` | Provincial Council of Bizkaia |
| `CarbonWARM2.csv` | WRAP – CarbonWARM2 |

Input data are subject to their respective source licences and terms of use.

## Reproducing the results

The notebook can be executed in Jupyter Notebook or Google Colab.

1. Download the repository.
2. Install the required Python packages.
3. Place the six input files in the `data/` directory. Alternatively, upload them through the file selector when running the notebook in Google Colab.
4. Open `SD_IO_GHG_Model.ipynb`.
5. Execute all cells sequentially.

The notebook generates the numerical results, sensitivity analyses, tables and computational figures supporting the manuscript. The final cell performs numerical consistency checks and exports the replication outputs.

## Data and code availability

This repository is intended to support the transparency and reproducibility of the research. Third-party datasets remain subject to their original terms of use.
