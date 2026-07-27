# Locus of Control & Self-Efficacy Intervention Study (SAS)

A SAS analysis of a survey-based intervention study measuring the effect of an
intervention on students' **Locus of Control (LOC)** and **Self-Efficacy (SE)**,
comparing an intervention group against a comparison group at baseline and
follow-up. The project was developed in SAS OnDemand for Academics (SAS Studio).

This repository showcases an end-to-end statistical workflow in SAS: importing
raw survey data, building an analysis-ready dataset (scale scoring, reverse
coding, dummy variables, change scores), checking scale reliability and
distributional assumptions, and fitting a series of models to estimate the
intervention effect while accounting for the study's clustered design.

> **New to the project?** Start with the **[Analysis Q&A](ANALYSIS_QA.md)**. It
> answers, in plain language and with the actual numbers, what the study asks,
> what it found, and how to read the methods. (Note: the dataset is
> AI-generated/synthetic, used to demonstrate the workflow.)

## Data

The file `data/survey_data.csv` is a **synthetic** survey dataset of 2,000
participants. Because the data is simulated, it can be shared openly and used to
reproduce every result in this repository.

Each row is one participant. The columns include:

- `id`, `intervention` (1 = intervention, 0 = comparison), `sex`, `age`,
  `college` (values 1 to 4), `year` (1 = freshman up to 4 = senior)
- `loc_1_bl` through `loc_10_bl` and `loc_1_fu` through `loc_10_fu`, the ten
  Locus of Control items at baseline and follow-up
- `eff_1_bl` through `eff_5_bl` and `eff_1_fu` through `eff_5_fu`, the five
  Self-Efficacy items at baseline and follow-up

## What the analysis does

The full program is in [`code/loc_selfefficacy_analysis.sas`](code/loc_selfefficacy_analysis.sas).
Its steps:

**Data preparation**
- Imports the CSV with `PROC IMPORT` and labels every variable.
- Reverse-codes LOC items 5, 6 and 7 at both time points.
- Creates dummy variables for institution type (state/private college/university)
  and for class year.
- Builds total and average scale scores for LOC and SE at baseline and
  follow-up, plus baseline-to-follow-up change scores, using `SUM`/`MEAN` so
  that missing items are handled correctly.

**Reliability and assumptions**
- `PROC CORR ALPHA` for scale reliability. Cronbach's alpha is about **0.85** for
  both the LOC and Self-Efficacy scales, indicating good internal consistency.
- `PROC UNIVARIATE` with normal overlays and skewness/kurtosis insets to check
  the distribution of the total scores.

**Group comparison and modeling**
- `PROC MEANS` for summary statistics of the total scores.
- `PROC TTEST` comparing intervention vs. comparison groups on LOC and SE at
  baseline and at follow-up.
- A suite of regression models estimating the follow-up score from the
  intervention indicator while controlling for the baseline score and
  covariates (a lagged dependent-variable specification):
  - `PROC GLM` with `RANDOM college` to account for clustering by institution.
  - `PROC SURVEYREG` with `CLUSTER college` and `STRATA year` for the
    complex-survey design.
  - `PROC GENMOD` with `REPEATED SUBJECT=college` (AR(1) and exchangeable
    working correlation structures) for a GEE approach to the clustering.
  - `PROC REG` ordinary-least-squares models as a comparison baseline.

## Results

**[View the charts and diagnostics](results/RESULTS.md)**: histograms, Q-Q
plots, and regression diagnostic panels, rendered inline so they display right
here on GitHub.

The complete SAS output (every numeric table plus the charts) is in
[`results/analysis_results.html`](results/analysis_results.html). GitHub shows
`.html` files as raw source, so download it and open it in a browser to see the
fully rendered report, or browse the charts in
[`results/RESULTS.md`](results/RESULTS.md) without downloading anything.

## Techniques demonstrated

Data import and labeling, scale construction and reverse coding, dummy-variable
creation, reliability analysis (Cronbach's alpha), distributional/normality
checking, independent-samples t-tests, lagged dependent-variable regression, and
clustered / complex-survey modeling (`GLM`, `SURVEYREG`, `GENMOD`/GEE, `REG`).

## Reproducing the analysis

1. Open `code/loc_selfefficacy_analysis.sas` in SAS (SAS Studio / SAS OnDemand
   for Academics, or a licensed SAS install).
2. Upload `data/survey_data.csv` to your SAS server and update the
   `datafile=` path at the top of the program to point to it.
3. Run the full program. The output will match `results/analysis_results.html`.

## License

Released under the [MIT License](LICENSE).
