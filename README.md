# Locus of Control & Self-Efficacy Intervention Study

![SAS](https://img.shields.io/badge/SAS-OnDemand%20for%20Academics-0766D1)
![Data](https://img.shields.io/badge/data-synthetic-orange)
![License](https://img.shields.io/badge/license-MIT-green)

Does an intervention improve students' **Locus of Control (LOC)** and
**Self-Efficacy (SE)**? An end-to-end SAS analysis comparing intervention
(n = 977) and comparison (n = 1,023) groups at baseline and follow-up.

> The dataset is **synthetic (AI-generated)**. Results demonstrate the methods
> and are not evidence about real students.

## Key results

| Mean change, baseline to follow-up | Intervention | Comparison | Difference |
|---|---:|---:|---:|
| Locus of Control | +1.40 | -0.18 | **+1.58** |
| Self-Efficacy | -4.32 | -5.39 | **+1.07** |

LOC rose in the intervention group. SE fell in both groups, but less with the
intervention.

**Explore:** [Analysis Q&A](ANALYSIS_QA.md) | [Charts](results/RESULTS.md) | [SAS code](code/loc_selfefficacy_analysis.sas)

## Repository layout

```
code/      SAS program
data/      synthetic survey data (CSV)
results/   charts (RESULTS.md) and full SAS output (HTML)
```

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
- Regression models with the intervention indicator as a predictor:
  - `PROC REG` and `PROC GENMOD` (GEE, clustered on `college`) model the
    follow-up score while controlling for the baseline score.
  - `PROC GLM` adds a random `college` effect, without a baseline control.
  - `PROC SURVEYREG` (clustered and stratified) models the baseline LOC score,
    which serves as a balance check.

## Results

**[View the charts and diagnostics](results/RESULTS.md)**: histograms, Q-Q
plots, and regression diagnostic panels, rendered inline so they display right
here on GitHub.

The complete SAS output (every numeric table plus the charts) is in
[`results/analysis_results.html`](results/analysis_results.html). GitHub shows
`.html` files as raw source, so download it and open it in a browser to see the
fully rendered report, or browse the charts in
[`results/RESULTS.md`](results/RESULTS.md) without downloading anything.

## Reproducing the analysis

1. Open `code/loc_selfefficacy_analysis.sas` in SAS (SAS Studio / SAS OnDemand
   for Academics, or a licensed SAS install).
2. Upload `data/survey_data.csv` to your SAS server and update the
   `datafile=` path at the top of the program to point to it.
3. Run the full program. The output will match `results/analysis_results.html`.

## License

Released under the [MIT License](LICENSE).
