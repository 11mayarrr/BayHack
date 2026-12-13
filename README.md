**English** | **[العربية](README.ar.md)**

# Bayyin: When Does Giving Peak on Ehsan?

**Team Bayyin:** Maram Saleh Al-Rubaish · Mayar Sulaiman Al-Oraini

A hackathon analysis of manual-donation timing on Ehsan, Saudi Arabia's national charity platform (April 2021 – June 2023). The goal is to shortlist the best times to launch campaigns and send reminders, with an interactive dashboard for the Ehsan team.

- **Interactive dashboard:** https://11mayarrr.github.io/BayHack/ (`index.html`)
- **Executive summary:** [`report/executive_summary.pdf`](report/executive_summary.pdf)
- **AI usage report:** [`ai_usage_log.md`](ai_usage_log.md), PDF copy in [`report/ai_usage_report.pdf`](report/ai_usage_report.pdf)

## Key findings

| # | Period | Rise in daily donors | 95% interval |
|---|---|---|---|
| 1 | Last ten nights of Ramadan | +484% | +410% to +569% |
| 2 | Ramadan (days 1–20) | +156% | +129% to +185% |
| 3 | Dhul Hijjah 1–9 (incl. Arafah) | +153% | +100% to +221% |
| 4 | Friday (vs. Sunday) | +54% | +39% to +70% |
| 5 | Government payday (27th + 3 days) | +26% | +12% to +41% |

- Peak hour is **17:00**; the strongest slot in the week is **Friday 17:00–18:00**.
- Ramadan has two peaks: **suhoor** and **just before iftar**.
- Saturday is the weakest weekday, and the two Eids do not lift giving.

These are associations in the data, not proof of cause. They are candidate periods to test, not a proven best time to advertise (no campaign data was available).

## Methodology

1. Exclude 10,981 automatic deductions (their timing is set by the system, not the donor) and merge 45 duplicates, leaving 29,522 transactions from 1,362 donors.
2. Aggregate to donor-day, then to a daily series (811 days with data).
3. A Poisson model of daily donor counts controls jointly for day of week, platform growth, Hijri seasons and payday windows, with HAC standard errors.
4. Every result gets a second, independent check; a finding is called a "clear rise" only if the model and the check agree.
5. Hours come from transaction creation time as recorded (assumed Saudi time).

## Repository layout

```
.
├── analysis.ipynb                 full analysis notebook (payday, seasons, Friday, robustness, forecast, hour of day)
├── index.html                     interactive dashboard (single file, data embedded)
├── data_clean/
│   ├── ehsan_rows_2021-04_2023-06.csv   cleaned data (semicolon-separated)
│   └── dashboard_data/                  aggregated tables read by the dashboard
├── scripts/
│   ├── prepare_dashboard_data.py  builds aggregated tables from the cleaned file
│   ├── build_dashboard.py         injects the tables into the dashboard template
│   └── dashboard_template.html
├── outputs/
│   ├── figures/                   notebook charts and dashboard screenshots
│   └── tables/                    all result tables (no donor identifiers)
├── report/                        executive summary and AI usage report (PDF)
└── ai_usage_log.md
```

## Run it

**Analysis:** open `analysis.ipynb` in Google Colab and choose *Runtime → Restart session and run all*; the first cell asks you to upload `data_clean/ehsan_rows_2021-04_2023-06.csv`. Locally, from the repo root: `pip install pandas statsmodels hijridate matplotlib`, then run the notebook. Outputs are written to `outputs/tables/` and `outputs/figures/`.

**Dashboard:**

```bash
pip install pandas
python scripts/prepare_dashboard_data.py data_clean/ehsan_rows_2021-04_2023-06.csv
python scripts/build_dashboard.py data_clean/dashboard_data scripts/dashboard_template.html index.html
```

Then open `index.html` in a browser (it needs internet for fonts and d3).

## AI usage

AI assistance is documented in [`ai_usage_log.md`](ai_usage_log.md).
