# Who Falls Through the Insurance Gap? A Look at Employment, Income, and Health Coverage in the U.S.

**Jessica Kiesel** · Analysis of 2021 CDC BRFSS data (~330,000 respondents) · R (tidyverse, logistic regression)

## The headline

Among people who are unemployed and earn below the median income, **1 in 5 (18.7%) have no health insurance at all.** Among people who are permanently out of the labor force — mostly retirees and people with disabilities — that number is **0.4%**, near-universal coverage.

The gap between those two numbers isn't really about income. It's about which kind of "not working" you are, and whether that status comes with a coverage pathway attached.

## The question

Public health researchers, insurers, and policymakers all want to know the same thing: who is going without health insurance, and why? The easy assumption is "the poor are uninsured, the better-off aren't." This analysis tests that assumption against a nationally representative sample and finds it's incomplete — **employment status predicts insurance access more strongly than income does.**

Using the CDC's 2021 Behavioral Risk Factor Surveillance System (BRFSS) survey, I modeled the probability of being uninsured as a function of employment status, income relative to the median, and education level.

## What the data shows

**Coverage in the sample skews secure, but a real gap persists.** 41.4% of respondents have employer-sponsored insurance and 29.4% are on Medicare — but 5.3% report no coverage of any kind, and that group isn't evenly spread across the population.

**Employment type matters more than employment status alone.** People who are unemployed are almost 3x as likely to be uninsured as people who are employed (odds ratio 2.97). But "permanently unemployed" — retirees and people unable to work — are actually *80% less likely* to be uninsured than employed people (odds ratio 0.20). The reason is structural, not personal: this group has a built-in pathway to coverage (Medicare, disability insurance) that working-age unemployed people don't.

**Income only tells part of the story on its own.** Adding income to the model dropped the AIC from 129,627 to 124,038 — a meaningful improvement — but the interaction between employment and income turned out to be the real story:

| Employment status | Above-median income | Below-median income |
|---|---|---|
| Employed | 2.8% uninsured | 10.6% uninsured |
| Unemployed | 10.1% uninsured | **18.7% uninsured** |
| Flexible (student/homemaker) | 3.9% uninsured | 11.3% uninsured |
| Permanently unemployed (retired/disabled) | 0.4% uninsured | 1.7% uninsured |

Notice that an unemployed person earning *above* the median (10.1%) is barely better off than an employed person earning *below* it (10.6%). Income alone doesn't explain the gap — the type of employment status you hold does, because it determines whether an insurance pathway even exists for you.

**Education reinforces the same pattern.** Uninsured risk falls steadily as education rises — from roughly 4x the odds of an HS graduate for someone with less than a high school education, down to 67% *lower* odds for a college graduate — even after controlling for income. This isn't just an income proxy; more education tracks with more stable, benefits-eligible employment.

## The model

Three logistic regressions were built, each adding a layer of nuance:

1. Employment status alone (AIC 129,627)
2. Employment status × income relative to the median (AIC 124,038 — the best-fitting model)
3. Income × education level (AIC 127,501)

The winning model — employment status interacting with income — had the strongest fit (lowest AIC, largest deviance reduction from the null model) and produced the most policy-relevant finding: **the highest-risk group is unemployed people earning below the median income, at an 18.7% chance of being uninsured**, while the lowest-risk group is protected almost entirely by structural program eligibility, not personal financial resources.

## So what?

The practical implication: policy aimed only at income thresholds (subsidize insurance below $X) will miss part of this gap, because employment *type* — not just income — determines who has a coverage pathway at all. Working-age adults with unstable, part-time, or informal employment are the group most likely to be both ineligible for employer coverage and above the income cutoffs for public programs. Closing this gap likely requires addressing eligibility structure, not income alone.

## Limitations

- Income is modeled as a binary above/below-median split, which loses nuance — the lowest income brackets likely have sharper internal differences than this model captures.
- Employment categories are broad; "unemployed less than a year" and "unemployed more than a year" may behave differently but aren't distinguished in the final model.
- The model doesn't include state of residence, race, or age, all of which plausibly affect both employment and insurance access.
- 2021 data was collected in the immediate aftermath of COVID-19 disruptions to employment; results may not generalize cleanly to a more typical year.
- These are point estimates from `predict()` without confidence intervals, so the precision implied by numbers like "0.4%" should be read cautiously, particularly for the smaller employment subgroups.

## Data and reproducibility

Data: [CDC BRFSS 2021 Survey Data and Documentation](https://www.cdc.gov/brfss/annual_data/annual_2021.html) (public). The raw CSV (~400,000 rows) is not included in this repository — see `DATA.md` for download instructions. Analysis code is in `analysis.qmd` (R / Quarto); rendering it reproduces every figure and table above.
