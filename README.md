# Semiconductor Hiring in the USA

Who do the world's largest semiconductor companies hire in the United States, for which roles, and at what pay?
This project builds an original dataset from public U.S. government records and company career sites,
and uses machine learning to answer that question.

## Research questions

1. How many H-1B positions does each company request per year (FY2020–FY2026), and how has that changed?
2. Which role families are they hiring for: analog, digital, verification, physical design, process, software?
3. What drives the offered salary?
4. Which skills do current job postings ask for, and which ones are associated with higher pay?

## Scope

- **Companies:** the 30 largest semiconductor companies by market capitalization as of November 2026
  ([companiesmarketcap](https://companiesmarketcap.com/semiconductors/largest-semiconductor-companies-by-market-cap/)),
  including their U.S. subsidiaries.
- **Period:** U.S. federal fiscal years 2020–2026 (October 2019 – September 2026).
- **Job postings:** a snapshot of open roles at the companies that publish on Workday.

## Data sources

| Source | What it provides | Access |
| --- | --- | --- |
| [LCA disclosure data](https://www.dol.gov/agencies/eta/foreign-labor/performance), U.S. Department of Labor (OFLC) | Per application: employer, job title, SOC code, offered wage, wage level (I–IV), worksite, number of positions, new vs. continued employment | Excel files per fiscal year |
| [H-1B Employer Data Hub](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub), USCIS | Approved and denied petitions per employer and year, initial vs. continuing | CSV files per fiscal year |
| Company career sites (Workday) | Per posting: title, location, description, salary range where pay-transparency laws apply | Public JSON endpoint |

Raw data is not committed to this repository. See [Getting the data](#getting-the-data).

## Repository structure

```
config/           company list and employer-name matching rules
data/raw/         downloaded source files (not tracked)
data/processed/   cleaned datasets (not tracked)
notebooks/        01_lca_build, 02_postings_build, 03_analysis_models
reports/figures/  exported charts
```

## Setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Getting the data

1. From the [OFLC Performance Data page](https://www.dol.gov/agencies/eta/foreign-labor/performance), download
   `LCA_Disclosure_Data_FY<year>_Q4.xlsx` for FY2020–FY2025 and the latest available file for FY2026
   (not the "Appendix A" or "Worksite" files).
2. Save them to `data/raw/lca/`.

The first notebook checks that each Q4 file covers the full fiscal year.

## Roadmap

- [ ] `01_lca_build`: build the LCA dataset
- [ ] `02_postings_build`: build the job postings snapshot
- [ ] `03_analysis_models`: exploratory analysis, role classification, salary regression, skill selection

## Limitations

- An LCA is filed before a visa petition. It is not a visa and not a hire.
- The data covers U.S. hiring of foreign workers only, not total employment.
- Wages are offered base salaries, excluding equity and bonuses.
- Job postings are a point-in-time snapshot and do not equal hires.

## About

Final project for a machine learning course at Universidad Nacional del Sur (UNS), Argentina.
Author: Patricio Wallace.
