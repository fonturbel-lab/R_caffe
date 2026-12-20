# Graph Report - .  (2026-12-20)

## Corpus Check
- 49 files · ~471,583 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 418 nodes · 624 edges · 27 communities (19 shown, 8 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 60 edges (avg confidence: 0.84)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Course Index & Core Lessons
- Data Best Practices & Audit
- Bayesian Modelling with brms
- GLM / GAM / Zero-Inflated / Spatial
- Structural Equation Modeling
- Meta-Analysis
- Mixed Models & Repeated Measures
- ANOSIM / SIMPER / mvabund
- ggplot2 Plotting & Ordination
- Model Averaging & Selection
- Simple Hypothesis Tests & MANOVA
- brms Overview & Extensions
- Time Series & ARIMA
- ANOVA Designs (CRD/RBD)
- Factorial & Nested ANOVA
- Caffe2025 Poster Art
- Caffe Espresso Logo
- Lesson-20 Activity Datasets
- CC BY-SA License
- ANCOVA/Repeated Datasets
- MANOVA Heavy-Metals Data
- Threat/Biodiversity Data
- Plot Aesthetics
- Plot Geometries
- Palm Age-Structure Data
- Cactus Populations Data
- Infestation Data

## God Nodes (most connected - your core abstractions)
1. `Lesson 22 - Bayesian statistics with brms` - 39 edges
2. `Lesson 23: Structural Equation Modeling (SEM)` - 38 edges
3. `Lesson 21 - Meta-analysis` - 30 edges
4. `Best Practices for Managing and Analyzing Biological Data` - 26 edges
5. `R caffe Course README / Index` - 25 edges
6. `Lesson 16: ANOSIM, SIMPER and mvabund` - 23 edges
7. `Lesson 10: Model Averaging and Regression Trees` - 22 edges
8. `brms overview for ecological research` - 19 edges
9. `Lesson 14: Generalized Linear Mixed-Effects Models` - 16 edges
10. `Buenas prácticas de gestión y análisis de datos biológicos` - 16 edges

## Surprising Connections (you probably didn't know these)
- `brms (Bayesian Regression Models using Stan)` --semantically_similar_to--> `brms package`  [INFERRED] [semantically similar]
  lessons/English/brms_overview.md → 22-bayesian_brms.html
- `cmdstanr backend` --semantically_similar_to--> `Stan / rstan / cmdstanr backend`  [INFERRED] [semantically similar]
  lessons/English/brms_overview.md → 22-bayesian_brms.html
- `Multilevel meta-analysis (cases nested in papers)` --semantically_similar_to--> `Bayesian meta-analysis (se() term)`  [INFERRED] [semantically similar]
  21-meta_analysis.html → 22-bayesian_brms.html
- `Zero-inflated / hurdle negative binomial families` --semantically_similar_to--> `Zero-inflated negative binomial family`  [INFERRED] [semantically similar]
  lessons/English/brms_overview.md → 22-bayesian_brms.html
- `Weakly informative priors for small/unbalanced field data` --semantically_similar_to--> `Weakly informative priors`  [INFERRED] [semantically similar]
  lessons/English/brms_overview.md → 22-bayesian_brms.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **SEM model evaluation tools** — 23_sem_fit_indices, 23_sem_modification_indices, 23_sem_d_sep, 23_sem_fishers_c [EXTRACTED 1.00]
- **Meta-analysis robustness checks** — 21_meta_analysis_egger_test, 21_meta_analysis_pustejovsky_test, 21_meta_analysis_begg_test, 21_meta_analysis_trim_fill, 21_meta_analysis_leave_one_out, 21_meta_analysis_baujat_plot [EXTRACTED 1.00]
- **Dataset audit function suite (EN)** — lessons_english_best_practices_audit_dataset, lessons_english_best_practices_check_duplicates, lessons_english_best_practices_check_dates, lessons_english_best_practices_check_no_geography, lessons_english_best_practices_check_elevation, lessons_english_best_practices_check_geo_disagreement, lessons_english_best_practices_check_nbsp, lessons_english_best_practices_check_double_period, lessons_english_best_practices_check_taxonrank_infra [EXTRACTED 1.00]
- **Bayesian workflow steps in brms lesson** — 22_bayesian_brms_prior_predictive_check, 22_bayesian_brms_convergence_diagnostics, 22_bayesian_brms_posterior_predictive_check, 22_bayesian_brms_credible_interval, 22_bayesian_brms_loo_cv [EXTRACTED 1.00]
- **Suite de funciones de auditoría (ES)** — lessons_spanish_buenas_practicas_auditar_dataset, lessons_spanish_buenas_practicas_check_duplicados, lessons_spanish_buenas_practicas_check_fechas, lessons_spanish_buenas_practicas_check_sin_geografia, lessons_spanish_buenas_practicas_check_elevacion, lessons_spanish_buenas_practicas_check_geo_disagreement, lessons_spanish_buenas_practicas_check_nbsp, lessons_spanish_buenas_practicas_check_doble_punto, lessons_spanish_buenas_practicas_check_taxonrank_infra [EXTRACTED 1.00]
- **Multivariate Community Analysis** — 16_anosim_simper_mvabund_anosim, 16_anosim_simper_mvabund_simper, 17_pca_nmds_pca, 17_pca_nmds_nmds, 18_biodiversity_diversity [INFERRED 0.75]
- **ANOVA Design Family** — 03_simple_hyp_test_anova, 04_anova_des_p1_crd, 04_anova_des_p1_rbd, 05_anova_des_p2_factorial, 06_anova_des_p3_repeated_measures, 06_anova_des_p3_ancova [INFERRED 0.85]
- **GLM Extensions** — 11_glm_glm, 12_zi_gee_gee, 13_gam_gam, 14_glmm_glmm, 15_spatexpglm_spatial_glm [INFERRED 0.85]
- **Lesson 20 Activity Pattern Datasets** — data_20_act_x_dataset, data_20_act_y_dataset, data_20_activity_dataset, data_20_records_hour_dataset [INFERRED 0.85]

## Communities (27 total, 8 thin omitted)

### Community 0 - "Course Index & Core Lessons"
Cohesion: 0.05
Nodes (43): Barplot, Boxplot, Data Frame, Histogram, Lesson 01: Managing and Operating Objects in R, Scatterplot, Variable Transformation, Vector (+35 more)

### Community 1 - "Data Best Practices & Audit"
Cohesion: 0.08
Nodes (42): audit_dataset(), 3-2-1 backup rule, Character encoding (UTF-8) in R code, check_dates(), check_double_period(), check_duplicates(), check_elevation(), check_geo_disagreement() (+34 more)

### Community 2 - "Bayesian Modelling with brms"
Cohesion: 0.10
Nodes (38): Leave-one-out influence analysis, Bayes' theorem (posterior ∝ likelihood × prior), Bayesian meta-analysis (se() term), Bayesian workflow (7 steps), brm(), Bürkner (2017) brms, J. Stat. Software, Convergence diagnostics (R-hat, ESS, divergences), 95% credible interval / probability of direction (+30 more)

### Community 3 - "GLM / GAM / Zero-Inflated / Spatial"
Cohesion: 0.06
Nodes (30): R package: AER, Data Distributions in Ecology, Generalized Linear Model (GLM), Lesson 11: Generalized Linear Models and Data Distributions, R package: lme4, R package: MASS, R package: AER, GEE Correlation Structures (+22 more)

### Community 4 - "Structural Equation Modeling"
Cohesion: 0.12
Nodes (33): Bayesian SEM with brms, Bootstrapped indirect effects, Tests of directed separation, R package: DiagrammeR, Epskamp 2015 (semPlot), Fisher's C statistic, Global fit indices (chi², CFI, RMSEA, SRMR), lavaan::sem() (+25 more)

### Community 5 - "Meta-Analysis"
Cohesion: 0.15
Nodes (28): Baujat plot, Begg's rank correlation test, R package: clubSandwich, Diaz-Siefer et al. 2022 (biological control on crop pests), Meta-analysis Effect Size (Hedges' g, SMD), Egger's regression test, metabias(), metacont() (+20 more)

### Community 6 - "Mixed Models & Repeated Measures"
Cohesion: 0.07
Nodes (24): ANCOVA, R package: car, R package: dplyr, R package: emmeans, R package: ez, R package: ggplot2, Lesson 06: ANOVA Designs Part 3 (Repeated Measures & ANCOVA), R package: lme4 (+16 more)

### Community 7 - "ANOSIM / SIMPER / mvabund"
Cohesion: 0.12
Nodes (27): Negative Binomial GLM, Random Effects, ANOSIM, Bray-Curtis dissimilarity, R package: corrplot, R package: dplyr, manyglm(), nested_anosim() (+19 more)

### Community 8 - "ggplot2 Plotting & Ordination"
Cohesion: 0.10
Nodes (21): R package: dplyr, R package: gapminder, R package: ggplot2, Grammar of Graphics, R package: ggsci, R package: ggthemes, Lesson 02: Making Plots in R (ggplot2), nMDS Plot (+13 more)

### Community 9 - "Model Averaging & Selection"
Cohesion: 0.10
Nodes (21): Akaike Information Criterion (AIC), R package: corrplot, R package: GGally, R package: ggplot2, R package: ggpubr, R package: gt, Lesson 10: Model Averaging and Regression Trees, R package: lme4 (+13 more)

### Community 10 - "Simple Hypothesis Tests & MANOVA"
Cohesion: 0.12
Nodes (13): One-way ANOVA, Chi-square Test, Fisher Exact Test, Kruskal-Wallis Test, Lesson 03: Simple Hypothesis Tests in R, t-test, R package: vcd, Wilcoxon / Mann-Whitney Test (+5 more)

### Community 11 - "brms Overview & Extensions"
Cohesion: 0.22
Nodes (18): McElreath (2020) Statistical Rethinking, brms (Bayesian Regression Models using Stan), Bürkner (2018) Advanced Bayesian multilevel modeling, R Journal, cmdstanr backend, Distributional regression (bf(y ~ x, phi ~ x)), brms overview for ecological research, hypothesis(), LOO, Bayes factors, tidybayes, emmeans, marginaleffects (+10 more)

### Community 12 - "Time Series & ARIMA"
Cohesion: 0.17
Nodes (13): Autocorrelation Function (ACF/PACF), ARIMA Models, R package: astsa, Cross-correlation Function, Time Series Decomposition, R package: dplyr, R package: forecast, Forecasting (+5 more)

### Community 13 - "ANOVA Designs (CRD/RBD)"
Cohesion: 0.22
Nodes (10): ANOVA Assumptions, R package: car, Completely Randomized Design, R package: dplyr, R package: emmeans, R package: ggplot2, Lesson 04: ANOVA Designs Part 1 (CRD & RBD), Post-hoc Analysis (+2 more)

### Community 14 - "Factorial & Nested ANOVA"
Cohesion: 0.22
Nodes (9): R package: car, R package: dplyr, Effect Sizes, Factorial ANOVA, R package: ggplot2, Interaction Effects, Lesson 05: ANOVA Designs Part 2 (Nested & Factorial), Nested ANOVA (+1 more)

### Community 15 - "Caffe2025 Poster Art"
Cohesion: 0.53
Nodes (6): White Coffee Cup and Saucer, Coffee Splash Droplet, Coffee-Meets-Data Visual Metaphor, Matrix-Style Digital Code Rain, R Caffe 2025 Promotional Image, R Caffe Course Branding

### Community 16 - "Caffe Espresso Logo"
Cohesion: 0.50
Nodes (5): Coffee Crema, White Espresso Cup and Saucer, R Caffe Espresso Cup Image, Splashing Coffee Droplet, R Caffe Coffee Theme

### Community 17 - "Lesson-20 Activity Datasets"
Cohesion: 0.50
Nodes (4): Activity Dataset X (Condition, Video, Date, Photo.Time), Activity Dataset Y (Condition, Video, Date, Time), Activity Patterns Dataset (Condition, Video, Date, Photo.Time), Records per Hour Dataset (value, A, B)

### Community 18 - "CC BY-SA License"
Cohesion: 0.50
Nodes (4): License Badge Image, Creative Commons Attribution-ShareAlike (CC BY-SA), Attribution (BY) Term, ShareAlike (SA) Term

## Knowledge Gaps
- **126 isolated node(s):** `R package: car`, `R package: dplyr`, `R package: emmeans`, `R package: ez`, `R package: ggplot2` (+121 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **8 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `R caffe Course README / Index` connect `Course Index & Core Lessons` to `Bayesian Modelling with brms`, `GLM / GAM / Zero-Inflated / Spatial`, `Structural Equation Modeling`, `Meta-Analysis`, `Mixed Models & Repeated Measures`, `ANOSIM / SIMPER / mvabund`, `ggplot2 Plotting & Ordination`, `Model Averaging & Selection`, `Simple Hypothesis Tests & MANOVA`, `Time Series & ARIMA`, `ANOVA Designs (CRD/RBD)`, `Factorial & Nested ANOVA`?**
  _High betweenness centrality (0.571) - this node is a cross-community bridge._
- **Why does `Lesson 22 - Bayesian statistics with brms` connect `Bayesian Modelling with brms` to `Course Index & Core Lessons`, `brms Overview & Extensions`, `Structural Equation Modeling`?**
  _High betweenness centrality (0.179) - this node is a cross-community bridge._
- **Why does `Lesson 23: Structural Equation Modeling (SEM)` connect `Structural Equation Modeling` to `Course Index & Core Lessons`, `Bayesian Modelling with brms`, `GLM / GAM / Zero-Inflated / Spatial`, `ANOSIM / SIMPER / mvabund`?**
  _High betweenness centrality (0.130) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Lesson 22 - Bayesian statistics with brms` (e.g. with `brms overview for ecological research` and `Special terms: s(), t2(), gp(), ar(), car(), me(), mi()`) actually correct?**
  _`Lesson 22 - Bayesian statistics with brms` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `R package: car`, `R package: dplyr`, `R package: emmeans` to the rest of the system?**
  _126 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Course Index & Core Lessons` be split into smaller, more focused modules?**
  _Cohesion score 0.04541062801932367 - nodes in this community are weakly interconnected._
- **Should `Data Best Practices & Audit` be split into smaller, more focused modules?**
  _Cohesion score 0.08478513356562137 - nodes in this community are weakly interconnected._