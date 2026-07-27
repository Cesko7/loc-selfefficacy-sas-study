# Analysis Q&A

A guided walkthrough of what this project asks, what it found, and how to read
it. Every number below was computed from the included `data/survey_data.csv`
(N = 2,000) using the scoring in `code/loc_selfefficacy_analysis.sas`.

> **Important context:** the dataset is **synthetic, generated with AI**, for
> the purpose of practicing and demonstrating a SAS analysis workflow. The
> results are therefore illustrative of the *methods*, not evidence about any
> real population. See "Limitations" at the bottom for the specific fingerprints
> of the simulated data.

## Purpose & design

**What question was this project built to answer?**
Whether an intervention improves students' **Locus of Control (LOC)**, the
sense that outcomes are within one's own control, and **Self-Efficacy (SE)**,
confidence in one's ability to succeed, compared with a comparison group that
did not receive the intervention.

**What is the study design?**
A two-group, two-wave design. Every participant is measured at **baseline** and
again at **follow-up**, and each belongs to either the **intervention** group
(n = 977) or the **comparison** group (n = 1,023). The analysis asks whether the
intervention group changes more than the comparison group between the two waves.

**"Did the follow-ups change over the years?"**
Worth clarifying the time structure: this study has **two measurement points
(baseline and follow-up), not a year-by-year series**, so there isn't a
multi-year trend to plot. The equivalent question the data *can* answer is "did
scores change from baseline to follow-up, and did that change differ by group?"
Overall, LOC rose slightly (+0.59 points, paired *p* = .004) and SE fell
(-4.87 points, *p* < .001) from baseline to follow-up, but the meaningful story
is in the group comparison below, not the overall drift.

## The data & measures

**Who is in the sample?**
2,000 participants, evenly constructed: 1,000 male and 1,000 female, ages 18 to
22 (mean 20), evenly spread across four institution types (500 each) and four
class years (about 500 each). The two study groups are almost equal in size.

**Are the scales reliable?**
Yes. Cronbach's alpha, a measure of internal consistency where values above
0.7 are generally considered acceptable, is about **0.85** for both the 10-item
LOC scale and the 5-item Self-Efficacy scale. The reliability analysis also
reports what alpha would become if each item were dropped, which is how you would
spot a weak item.

## What the analysis found

**Were the two groups comparable at baseline?**
Yes, and this is the balance check you always want before claiming an effect. At
baseline the groups did **not** differ significantly on LOC (30.41 vs 30.11,
*p* = .45) or SE (14.93 vs 14.90, *p* = .86). Starting from the same place means
any follow-up gap is easier to attribute to the intervention.

**Did the intervention group do better at follow-up?**
Yes, on both measures. At follow-up the intervention group scored higher than
the comparison group on LOC (31.81 vs 29.94, *p* < .001) and on SE
(10.61 vs 9.50, *p* < .001).

**Did the intervention group actually *change* more?**
Yes, and this is the difference-in-differences view, which nets out each group's
own starting point. The intervention group's LOC rose by +1.40 while the
comparison group's fell by -0.18 (*p* < .001). For SE, both groups declined, but
the intervention group declined less (-4.32 vs -5.39, *p* < .001).

**Does the effect survive statistical controls?**
Yes. In a regression predicting the follow-up score from the intervention
indicator while holding the **baseline score**, sex, and age constant (a
"lagged dependent variable" model), being in the intervention group is worth
about **+1.86 points on LOC** and **+1.11 points on SE**, both *p* < .001. In
other words, two students who started at the same score but differed in
treatment ended up about 1 to 2 points apart.

## Methods questions

**Why are there so many regression models (`GLM`, `SURVEYREG`, `GENMOD`, `REG`)?**
They estimate the same intervention effect under different assumptions, as a
robustness exercise. `PROC REG` is plain ordinary least squares; `PROC GLM` adds
a random effect for institution; `PROC SURVEYREG` treats the design as a complex
survey with clustering and stratification; `PROC GENMOD` fits a GEE model with a
working correlation structure for the clustering. When an effect shows up across
all of them, you can be more confident it isn't an artifact of one modeling
choice.

**Why "cluster by college"?**
Students at the same institution are more like each other than students picked at
random, which violates the independence assumption behind a simple regression and
can understate the true uncertainty. Clustering by `college` widens the standard
errors appropriately so the significance tests stay honest.

**Why reverse-code some LOC items?**
Items 5, 6 and 7 are worded in the opposite direction, so a high raw answer means
*low* locus of control. Recoding them (`6 - score`) flips them to point the same
way as the rest before summing, so the total score is coherent.

## Limitations & honest caveats

**The data is AI-generated.** It was simulated to exercise the analysis, so the
"significant" intervention effect was effectively built into how the data was
created rather than discovered in the world.

**The tell-tale sign:** in real survey data, a person's baseline score strongly
predicts their follow-up score (test-retest correlations of roughly 0.4 to 0.7).
Here that correlation is essentially **zero** (LOC *r* = 0.02, SE *r* = -0.02),
which is characteristic of independently generated draws rather than the same
people measured twice. The follow-up scores are also much less spread out than
baseline (for example, LOC standard deviation shrinks from 8.7 to 3.3), another
simulation artifact.

**What I would do with real data next.** Report standardized effect sizes
(Cohen's *d*) alongside *p*-values; use a mixed-effects model that keeps every
student's two observations linked; check for and handle missing data and
attrition between waves; and pre-register the primary outcome so the many models
above are clearly labeled as sensitivity analyses rather than a search for
significance.

*See [`results/RESULTS.md`](results/RESULTS.md) for the charts and
[`results/analysis_results.html`](results/analysis_results.html) for the complete
SAS output.*
