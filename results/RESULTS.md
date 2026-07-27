# Results — Charts & Diagnostics

This page shows the plots produced by the SAS analysis so they render directly
on GitHub. The complete numeric output (every table, plus these charts) is in
[`analysis_results.html`](analysis_results.html) — download it and open in a
browser to view the full self-contained report.

---

## Distribution & normality diagnostics

`PROC UNIVARIATE` was used to check whether the four total scores are
approximately normally distributed. For each score there is a summary panel, a
histogram with a fitted normal curve, and a normal quantile–quantile (Q–Q) plot.

### Locus of Control — Baseline

![Summary panel, LOC baseline](figures/01_summary_panel_for_loc_baseline_total.png)
![Histogram, LOC baseline](figures/09_histogram_for_loc_baseline_total.png)
![Q-Q plot, LOC baseline](figures/02_q_q_plots_for_loc_baseline_total.png)

### Locus of Control — Follow-up

![Summary panel, LOC follow-up](figures/05_summary_panel_for_loc_followup_total.png)
![Histogram, LOC follow-up](figures/10_histogram_for_loc_followup_total.png)
![Q-Q plot, LOC follow-up](figures/06_q_q_plots_for_loc_followup_total.png)

### Self-Efficacy — Baseline

![Summary panel, SE baseline](figures/03_summary_panel_for_se_baseline_total.png)
![Histogram, SE baseline](figures/11_histogram_for_se_baseline_total.png)
![Q-Q plot, SE baseline](figures/04_q_q_plots_for_se_baseline_total.png)

### Self-Efficacy — Follow-up

![Summary panel, SE follow-up](figures/07_summary_panel_for_se_followup_total.png)
![Histogram, SE follow-up](figures/12_histogram_for_se_followup_total.png)
![Q-Q plot, SE follow-up](figures/08_q_q_plots_for_se_followup_total.png)

---

## Regression diagnostics

`PROC REG` produced fit-diagnostic panels and residual-by-regressor plots for the
follow-up score models. These check the OLS assumptions (linearity, constant
variance, normal residuals, influential observations).

### LOC follow-up model (intervention + baseline + covariates)

![Fit diagnostics, LOC follow-up](figures/13_panel_of_fit_diagnostics_for_loc_followup_total.png)
![Residuals by regressors, LOC follow-up (1)](figures/14_panel_of_scatterplots_of_residuals_by_regressors_for_loc_followup_total.png)
![Residuals by regressors, LOC follow-up (2)](figures/15_panel_of_scatterplots_of_residuals_by_regressors_for_loc_followup_total.png)

### Self-Efficacy follow-up model (intervention + baseline + covariates)

![Fit diagnostics, SE follow-up](figures/16_panel_of_fit_diagnostics_for_se_followup_total.png)
![Residuals by regressors, SE follow-up (1)](figures/17_panel_of_scatterplots_of_residuals_by_regressors_for_se_followup_total.png)
![Residuals by regressors, SE follow-up (2)](figures/18_panel_of_scatterplots_of_residuals_by_regressors_for_se_followup_total.png)

### LOC follow-up model (intervention + baseline only)

![Fit diagnostics, LOC follow-up simple](figures/19_panel_of_fit_diagnostics_for_loc_followup_total.png)
![Residuals by regressors, LOC follow-up simple](figures/20_panel_of_scatterplots_of_residuals_by_regressors_for_loc_followup_total.png)
