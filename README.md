# Semiconductor Hiring in the USA

How hard is it to get a semiconductor company to sponsor your H-1B visa? I couldn't find reliable data, so I built my own
from public U.S. government records for the top 100 semiconductor companies by market cap, fiscal years 2020 to 2026.

## Context

The H-1B is a work visa that only an employer can request, for a skilled worker with at least a bachelor's degree.
It also lets the worker start the green card process right away.

## Data

- **LCA, [U.S. Department of Labor](https://www.dol.gov/agencies/eta/foreign-labor/performance):** the Labor Condition
  Application, the step an employer must complete before filing an H-1B petition. All quarterly files from FY2020 to FY2026.
- **H-1B petitions, [USCIS](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub):** the petitions
  (Form I-129) the employer files once the LCA is certified, approved and denied per employer and year.
- **Companies:** top 100 semiconductor companies by market cap, from
  [companiesmarketcap](https://companiesmarketcap.com/semiconductors/largest-semiconductor-companies-by-market-cap/)
  (29 Nov 2026).

The raw files are about 3 GB compressed, so only the cleaned datasets are included, in `data/processed/`.

## Notebooks

1. `01_LCA.ipynb` builds the LCA dataset: 108,840 H-1B applications from the top-100 companies.
2. `02_H-1B.ipynb` builds the USCIS petitions dataset: 731 rows (company entity × year).
3. `03_Analysis.ipynb` analyzes both: job-title clustering, wage-level classification, salary regression and feature selection.

## Main findings

- About **3,100 people per year** get their first H-1B at these companies (about 5,100 counting people who change
  employer), and 98.7% of those petitions are approved.
- **Wage levels II and III make up 72%** of the applications: jobs asking for roughly 3 to 4 years of experience.
- Intel, Qualcomm and NVIDIA take 46% of the new H-1B visas. Marvell, which has an office in Córdoba, Argentina, is in
  the top 15 and pays above the top-100 median.
- Software, firmware and AI is the largest job family and the fastest growing one (17% to 23% of the applications).

![H-1B approvals by petition type](reports/figures/h1b_approvals_by_type.png)

## Run it

```bash
pip install -r requirements.txt
```

`notebooks/03_Analysis.ipynb` only needs the files in `data/processed/`. To rebuild the datasets, download the raw
files into `data/raw/LCAs/` and `data/raw/H-1B/` and run notebooks 01 and 02.

## About

Final project for the Machine Learning course at Universidad Nacional del Sur (UNS), Argentina. Author: Patricio Wallace.
