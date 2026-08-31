# Data source

This analysis uses the CDC's 2021 Behavioral Risk Factor Surveillance
System (BRFSS) survey — a public dataset, not included in this
repository because the full file runs to roughly 440,000 rows.

## To reproduce this analysis

1. Go to the CDC's [2021 BRFSS Survey Data and Documentation](https://www.cdc.gov/brfss/annual_data/annual_2021.html) page.
2. Download the 2021 BRFSS data file (the combined landline/cell
   survey, provided as an ASCII or XPT file depending on the year's
   release format).
3. If needed, convert to CSV and name it `brfss2021.csv`, placed in
   this project's root folder — `analysis.qmd` expects that filename.
4. The accompanying **BRFSS 2021 Codebook**, linked from the same CDC
   page, defines every variable code used in `analysis.qmd`
   (`PRIMINSR`, `INCOME3`, `EMPLOY1`, `EDUCA`).

## Variables used

| Variable | Meaning |
|---|---|
| `PRIMINSR` | Respondent's primary source of health insurance |
| `INCOME3` | Annual household income bracket |
| `EMPLOY1` | Employment status |
| `EDUCA` | Highest level of education completed |

Source: Centers for Disease Control and Prevention, Behavioral Risk
Factor Surveillance System, 2021.
