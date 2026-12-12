# Frequency Thresholds in ClinicalTrials.gov Adverse Event Tables from Multi-Arm Randomized Trials

**Status:** Working Manuscript · Pre-submission Meta-research (Pharmacovigilance Methodology)  
**Author:** Ziyi Lu (Single Author, International College of Pharmaceutical Innovation, Soochow University)  
**Author Profile:** [github.com/luziyi123448-gif](https://github.com/luziyi123448-gif)

> **Pre-submission Disclosure & Code Availability Note**  
> Because this manuscript is currently in preparation for peer-reviewed submission, **only the public project overview, abstract, methodological framework, and selected preview figures (`Figure 1`–`Figure 2`) are hosted here**. The full manuscript text, frozen cohort tables, and reproducible Python analysis/plotting package will be released openly upon submission/publication.  
> AI-assisted tools supported statistical implementation and vector figure scripting; study conception, two-way eligibility adjudication, and full manuscript verification were led and checked by the author.

---

## Abstract

- **Background:** ClinicalTrials.gov permits frequency cutoffs of up to 5% in its Other Adverse Events tables. In multi-arm trials, a third arm crossing the cutoff can disclose counts for two arms that remain below it.
- **Methods:** We audited masked trials with two active arms and shared placebo across eight posting years (2015–2025). We quantified third-arm-only disclosure in stated 5% tables, replayed a strict >5% rule in 0% tables using Newcombe and conservative Clopper–Pearson risk-difference intervals, and examined meta-analysis and zero imputation.
- **Results:** Among eligible three-arm trials, 260 used stated 5% tables and 84 used 0% tables (3,426 vs 2,875 raw queries). In 5% tables, only the third arm exceeded 5% in 869/5,662 comparisons (trial-weighted 15.90%, 95% CI 14.55%–17.40%); hypothetical focal-arm filtering would discard 997/5,662 (17.61%). In 0% replays, a 5% cutoff hid 91.2% of comparisons (only 1,274/14,474 visible under any-arm >5%), and any-arm extraction recovered 158/14,474 (1.09% overall; 12.40% of visible; 637 rows). Upper risk-difference bounds fell >=2 percentage points in 60.1% (95/158, both methods) when placebo was known, and 85.4% (Newcombe) and 66.5% (conservative) under unlisted rows; only five and one newly fell below +2 percentage points. Complete 0% tables added 834 conservative classifications (16 trials). Zero-imputation mean absolute errors were 0.44–0.95 percentage points.
- **Conclusions:** Reviewers should extract published focal counts regardless of which arm crossed the cutoff, avoid zero imputation, and account for censoring and selection. Complete arm-level reporting addresses missingness at its source.

---

## Methodological Overview

1. **Snapshot Extraction & Two-Way Registry Adjudication:** Retrieved 6,301 candidate records from public ClinicalTrials.gov API v2 snapshots across eight posting years (2015–2025), adjudicated eligibility and arm-regrouping against 31 pre-specified criteria, and finalized 260 stated-5% trials and 84 complete-0% trials with zero unresolved screening windows.
2. **Interval & Counterfactual Replay Modelling:** Combined exact conservative Clopper–Pearson and Newcombe 95% risk-difference bounds, counterfactual censoring replays, post-truncation conditional inference, sponsor-clustered bootstrap CIs, multivariate hypergeometric null benchmarks, and MOVER cross-trial pooling.
3. **Reproducible Vector Graphics:** Generated 5 publication-ready figures directly from frozen summary tables using a colorblind-safe Python pipeline.

---

## Selected Preview Figures

### Figure 1 — Third-arm-only disclosure in stated 5% tables
![Figure 1](figures/figure1.png)

### Figure 2 — Upper-bound reductions and attainability across +2, +5, and +10 pp references
![Figure 2](figures/figure2.png)

---

## Data Source
All underlying trial records originate exclusively from the public [ClinicalTrials.gov](https://clinicaltrials.gov/) registry (API v2). No proprietary or confidential clinical datasets are used.
