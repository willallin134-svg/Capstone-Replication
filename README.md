# Replication files: A Peg Under Pressure

Code and data for William Allin, "A Peg Under Pressure: Credibility and Curve Distortion under Japan's Yield Curve Control," senior thesis, December 2026.

The four R Markdown files, run in order, produce every table and figure in the paper except Table 1, which was compiled by hand from BoJ statements, and Figure 1, which `expectations_figure.R` makes. Public data are included. The five Bloomberg files are not included because Bloomberg's license does not allow redistribution, and `01_cleaning.Rmd` stops until they are added to `Raw Data/`.

## Contents

```
01_cleaning.Rmd            raw files to Cleaned Data/; daily panel on the Tokyo calendar
02_construction.Rmd        Nelson-Siegel gap, placebo gaps, choice of lambda, OIS forwards, ADF tests
03_monitoring.Rmd          OLS-CUSUM monitors, training-window grid, robustness, calm-window check, pre-window drift
04_local_projections.Rmd   local projections, robustness, summary statistics, series and BMS figures
expectations_figure.R      Figure 1
Raw Data/                  inputs (Bloomberg files to be added)
Cleaned Data/              created by 01 and 02
Outputs/                   tables (.tex) and figures (.pdf)
```

## Running the code

1. Add the five Bloomberg files listed below to `Raw Data/`.
2. Knit `01` to `04` in order, since each reads files the earlier ones write. Or, from R with this folder as the working directory:

   ```r
   for (f in c("01_cleaning", "02_construction", "03_monitoring", "04_local_projections"))
     rmarkdown::render(paste0(f, ".Rmd"))
   source("expectations_figure.R")
   ```

3. Tables and figures are written to `Outputs/`.

Each file finds the data through the `root` parameter in its header, which defaults to the folder the file is in. To keep the data elsewhere, use `rmarkdown::render("01_cleaning.Rmd", params = list(root = "path/to/folder"))`.

The checks table in `01` should show 2,624 rows for `jgb` (Tokyo business days from January 4, 2016 to September 30, 2026). `01` cuts the MoF yields at September 30, 2026, so a newer download of that file gives the same sample.

The only random step is the placebo draws for the BoJ event test in `04`, which uses `set.seed(2016)`. That test is not reported in the paper.

Knitting to PDF needs a LaTeX installation with the `fvextra` package (TinyTeX installs it on demand). Running the chunks in RStudio without knitting writes the same outputs.

## Software

R version 4.5.1 (2025-06-13 ucrt) 
 tidyverse 2.0.0, readxl 1.4.5, strucchange 1.6.0, sandwich 3.1.1, lmtest 0.9.40, patchwork 1.3.2, urca 1.3.4, rmarkdown 2.29, knitr 1.50

Packages: [package versions]. tidyverse 2.0.0 or later is needed because the code uses lubridate functions without loading lubridate.

## Data

### Included

| File in `Raw Data/` | Source | Notes |
|---|---|---|
| `jgbcme_all.csv` | Ministry of Finance, JGB interest rates, historical data: https://www.mof.go.jp/english/policy/jgbs/reference/interest_rate/historical/jgbcme_all.csv | Constant-maturity yields at the 3 p.m. close. |
| `DGS10.csv` | FRED, 10-year Treasury constant maturity: https://fred.stlouisfed.org/series/DGS10 | From December 1, 2015. |
| `usdjpy_boj_1700.csv` | Bank of Japan Time-Series Data Search, series FM08'FXERD04 | USD/JPY spot at 5 p.m. JST. |
| `mof_fx_interventions.csv` | Ministry of Finance, Foreign Exchange Intervention Operations: https://www.mof.go.jp/english/policy/international_policy/reference/feio/index.html | Daily data since 1991. Shift-JIS encoding. |
| `USMPD.xlsx` | U.S. Monetary Policy Event-Study Database (Acosta et al. 2025): https://www.frbsf.org/research-and-insights/data-and-indicators/us-monetary-policy-event-study-database/ | Version updated October 30, 2026. |
| `bauer_swanson_mps.xlsx` | Monetary Policy Surprises (Bauer and Swanson 2023): https://www.frbsf.org/research-and-insights/data-and-indicators/monetary-policy-surprises/ | Used only to check the USMPD surprises. The code reads the sheet "FOMC (update 2023)", which later versions of the file may rename. |
| `mof_jgb_auctions.xls` | Ministry of Finance, JGB auction results, historical data | 10-year auctions are on sheet 5. |
| `boj_bond_market_survey_DI.csv` | BoJ Bond Market Survey: https://www.boj.or.jp/en/paym/bond/bond_list/index.htm | Functioning DI (current, all respondents), November 2015 to November 2026, transcribed from the survey PDFs. Each value was checked against the next survey's previous-survey column and against high minus low; the `verification` column records this. Through November 2017 the survey covered only institutions eligible for BoJ JGB operations. |
| `tankan_outlook_5y.csv`, `cpirev.xlsx` | Bank of Japan: Tankan firms' 5-year inflation outlook (all enterprises); Indicators for Core CPI | Figure 1 only. |

### Compiled by the author

| File in `Raw Data/` | Contents and sources |
|---|---|
| `boj_mpm_calendar.csv` | Monetary Policy Meeting dates from September 2016, meeting end times from the minutes, and a class for what each meeting changed. From the BoJ's list of past meetings (https://www.boj.or.jp/en/mopo/mpmsche_minu/past.htm), statements, and minutes. |
| `boj_events.csv` | The eight YCC decisions, with release times from the statements and the direction of each change. |
| `boj_offmeeting_ops_2022.csv` | Off-meeting operation announcements in 2022, from the BoJ's *Market Operations in Fiscal 2021* (Box 7) and *Fiscal 2022* (Box 3): https://www.boj.or.jp/en/research/brp/mor/data/mor220928.pdf and https://www.boj.or.jp/en/research/brp/mor/data/mor230908.pdf |

### Not included (Bloomberg)

Pulled from a Bloomberg Terminal in November 2026. To run the code, save each as a CSV in `Raw Data/` with the name and layout below.

| File | Series | Layout |
|---|---|---|
| `tona_ois.csv` | TONA OIS par rates, 1 to 12 years: `JYSO1` to `JYSO12` Curncy, CMPT (Tokyo close) pricing source. Daily from January 1, 2016. | Date in the first column; one column per tenor, with the ticker (e.g. `JYSO10`) in the header. |
| `MOVE.csv` | ICE BofA MOVE Index: `MOVE Index`. Daily from January 1, 2016. | Columns `Date` and `MOVE Index`. |
| `CPI_surprise.csv` | US CPI, headline, month over month: first print and Bloomberg survey median. Ticker: `CPI CHNG Index`. | Column 2 release date (year-month-day), column 3 actual with the header `Actual CPI`, column 4 survey median `BN_SURVEY_MEDIAN`, column 5 reference month. Column 1 is not used. |
| `CoreCPI_surprise.csv` | US CPI less food and energy, month over month. Ticker: `CPUPXCHG Index`. | Same layout; the column 3 header contains `Core`. |
| `NFP_Surprise.csv` | US nonfarm payrolls, monthly change in thousands. Ticker: `NFP TCH Index`. | Same layout; the column 3 header contains `NFP`. |

## Tables and figures

| Exhibit | File in `Outputs/` | Made by |
|---|---|---|
| Table 1 | | by hand, from BoJ statements |
| Table 2 | `desc_stats.tex` | 04 |
| Table 3 | `adf_windows.tex` | 02 |
| Table 4 | `monitor_main.tex` | 03 |
| Table 5 | `pre_move.tex` | 03 |
| Table 6 | `event_counts.tex` | 04 |
| Table 7 | `lp_regimes.tex` | 04 |
| Table 8 | `monitor_robust.tex`; Panel A from `monitor_grid.tex` | 03 |
| Table 9 | `lp_window_filter.tex` | 04 |
| Table 10 | `lp_loo.tex` | 04 |
| Table A1 | | by hand |
| Table B1 | `lambda_holdout_bias.tex` | 02 |
| Table C1 | `monitor_grid.tex` | 03 |
| Table C2 | `monitor_size.tex` | 03 |
| Table D1 | `lp_nr.tex` | 04 |
| Table D2 | `lp_robustness.tex` | 04 |
| Figure 1 | `expectations_intro.pdf` | `expectations_figure.R` |
| Figure 2 | `series_full.pdf` | 04 |
| Figure 3 | `monitor_gap.pdf`, `monitor_f1y10.pdf` | 03 |
| Figure 4 | `lp_cpi_regimes.pdf`, `lp_fomc_regimes.pdf` | 04 |
| Figure 5 | `lp_cpi_nr_regimes.pdf` | 04 |
| Figure A1 | `bms_functioning.pdf` | 04 |
| Figure B1 | `lambda_holdout_rmse.pdf` | 02 |
| Figure B2 | `gap_weights.pdf` | 02 |
| Figure B3 | `gap_lambda_compare.pdf` | 03 |
| Figure C1 | `prewindow.pdf` | 03 |
| Figure C2 | `gap_placebo.pdf` | 02 |
| Figure D1 | `lp_fomc_nr_regimes.pdf` | 04 |

Most tables in the paper were reformatted by hand from these files (layout, selected rows and columns, rounding, significance stars), but the estimates are the same. Numbers in the text that are not in a table are printed in the knitted output of the file that computes them. The files also write some outputs that are not in the paper, such as the BoJ event tests in `04`.

## References

Acosta, Miguel, Andrea Ajello, Michael Bauer, Francesca Loria, and Silvia Miranda-Agrippino. 2025. "Financial Market Effects of FOMC Communication: Evidence from a New Event-Study Database." Federal Reserve Bank of San Francisco Working Paper 2025-30. https://doi.org/10.24148/wp2025-30

Bauer, Michael D., and Eric T. Swanson. 2023. "A Reassessment of Monetary Policy Surprises and High-Frequency Identification." *NBER Macroeconomics Annual* 37: 87–155.
