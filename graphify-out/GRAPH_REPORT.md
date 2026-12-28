# Graph Report - .  (2026-12-28)

## Corpus Check
- 60 files · ~801,482 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 669 nodes · 1244 edges · 40 communities (36 shown, 4 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 113 edges (avg confidence: 0.84)
- Token cost: 56,583 input · 0 output

## Community Hubs (Navigation)
- ANOVA Designs & Mixed Models
- Time Series & ARIMA
- Course Index, Regression & Lesson Map
- Linear & Multiple Regression
- Spatial Models
- ANOVA Designs (CRD/RBD)
- Factorial & Nested ANOVA
- R Objects Basics
- Circular Statistics
- GLMs
- Zero-Inflated Models & GEE
- GAMs & Seasonal Data
- ggplot2 Plotting
- Simple Hypothesis Tests
- MANOVA
- Biodiversity Analysis
- ANOSIM / SIMPER / mvabund
- Probability & Theory Lessons Index
- Meta-Analysis
- Caffe2025 Poster Art
- Caffe Espresso Logo
- Lesson-20 Activity Datasets
- CC BY-SA License
- MANOVA Heavy-Metals Data
- Model Averaging & Selection
- Bayesian Thinking
- Plot Aesthetics
- Plot Geometries
- Palm Age-Structure Data
- Hypothesis Testing & Inference
- Sampling Design & Nesting
- Bayesian Modelling with brms (Lesson 22)
- Causal Thinking & DAGs
- Data Best Practices & Audit
- Structural Equation Modeling
- Statistical Power
- Likelihood, AIC & Overfitting
- Reporting & Reproducibility
- Model Assumptions & Missing Data
- DHARMa, Influence & Autocorrelation

## God Nodes (most connected - your core abstractions)
1. `Lesson 22 - Bayesian statistics with brms` - 50 edges
2. `Lesson 23: Structural Equation Modeling (SEM)` - 49 edges
3. `Choosing a Model (theory lesson)` - 47 edges
4. `README - R caffe course index` - 42 edges
5. `Bayesian Thinking (theory lesson)` - 41 edges
6. `Random Effects (theory lesson)` - 38 edges
7. `Causal Thinking (theory lesson)` - 37 edges
8. `Likelihood and AIC (theory lesson)` - 36 edges
9. `Reporting and Reproducibility (theory lesson)` - 36 edges
10. `Lesson 21 - Meta-analysis` - 35 edges

## Surprising Connections (you probably didn't know these)
- `Bayesian meta-analysis (se() term)` --semantically_similar_to--> `Multilevel meta-analysis (cases nested in papers)`  [INFERRED] [semantically similar]
  22-bayesian_brms.html → 21-meta_analysis.html
- `Restricted permutations (strata)` --semantically_similar_to--> `Non-independent effect sizes`  [INFERRED] [semantically similar]
  16-anosim_simper_mvabund.html → 21-meta_analysis.html
- `Lesson 23: Structural Equation Modeling (SEM)` --semantically_similar_to--> `Testing implied conditional independences`  [INFERRED] [semantically similar]
  23-sem.html → lessons/English/causal_thinking.html
- `Lesson 14: Generalized Linear Mixed-Effects Models` --references--> `Learning path to SEM (08 LM -> 11 GLM -> 14 GLMM / 22 brms -> 23 SEM)`  [EXTRACTED]
  14-glmm.html → images/lesson_map.svg
- `Lesson 15: Spatially-Explicit GLM/GAM` --references--> `Shared mistletoe dataset (Tristerix corymbosus, pollinator, seed disperser) used in lessons 11, 15, 22, 23`  [EXTRACTED]
  15-spatexpglm.html → images/lesson_map.svg

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **GLM residual diagnosis: DHARMa simulated residuals detect overdispersion, remedied with negative binomial** — lessons_english_model_diagnostics_dharma, lessons_english_model_diagnostics_simulated_quantile_residuals, lessons_english_model_diagnostics_overdispersion, lessons_english_model_diagnostics_negative_binomial_glm, lessons_english_model_diagnostics_dromiciops_visits_example [EXTRACTED 1.00]
- **Influence diagnosis on UN data via Cook's distance** — lessons_english_model_diagnostics_outliers_leverage_influence, lessons_english_model_diagnostics_cooks_distance, lessons_english_model_diagnostics_un_data, lessons_english_model_diagnostics_qatar_influential_point [EXTRACTED 1.00]
- **Data checking before modelling** — lessons_english_model_diagnostics_data_exploration_protocol, lessons_english_model_diagnostics_cleveland_dot_plot_validity_rules, lessons_english_model_diagnostics_missing_data, lessons_english_model_diagnostics_zuur_et_al_2010, lessons_english_best_practices_audit_dataset [INFERRED 0.85]
- **Connected theory trilogy: design, inference, power** — lessons_english_sampling_design_lesson, lessons_english_hypothesis_testing_lesson, lessons_english_statistical_power_lesson [EXTRACTED 1.00]
- **Information criteria family for model selection** — 10_model_averaging_aic, 10_model_averaging_aicc, 10_model_averaging_bic, 10_model_averaging_qaic, 10_model_averaging_dredge [EXTRACTED 1.00]
- **Mistletoe visits: non-significant GLM, wide CI, power follow-up** — lessons_english_hypothesis_testing_absence_of_evidence, lessons_english_hypothesis_testing_confidence_intervals, lessons_english_statistical_power_nb_count_power, 22_bayesian_brms_mistletoe_data [INFERRED 0.85]
- **Three basic DAG structures (fork, chain, collider)** — lessons_english_causal_thinking_fork_confounder, lessons_english_causal_thinking_chain_mediator, lessons_english_causal_thinking_collider, lessons_english_causal_thinking_dag [EXTRACTED 1.00]
- **Information criteria and predictive model comparison** — lessons_english_likelihood_aic_aic, lessons_english_likelihood_aic_aicc, lessons_english_likelihood_aic_bic, lessons_english_likelihood_aic_cross_validation, lessons_english_likelihood_aic_waic_psis_loo [EXTRACTED 1.00]
- **Three ways to deal with groups** — lessons_english_random_effects_complete_pooling, lessons_english_random_effects_no_pooling, lessons_english_random_effects_partial_pooling [EXTRACTED 1.00]
- **Prior x likelihood -> posterior** — lessons_english_bayesian_thinking_prior, lessons_english_bayesian_thinking_likelihood, lessons_english_bayesian_thinking_posterior, lessons_english_bayesian_thinking_bayes_theorem_learning_rule [EXTRACTED 1.00]
- **Forking paths and questionable research practices** — lessons_english_reporting_reproducibility_garden_of_forking_paths, lessons_english_reporting_reproducibility_gelman_loken_2014, lessons_english_reporting_reproducibility_simmons_et_al_2011, lessons_english_reporting_reproducibility_fraser_et_al_2018 [EXTRACTED 1.00]
- **GLM, GLMM and brms lessons feed into SEM** — 11_glm_lesson, 14_glmm_lesson, 22_bayesian_brms_lesson, 23_sem_lesson [EXTRACTED 1.00]
- **SEM model evaluation tools** — 23_sem_fit_indices, 23_sem_modification_indices, 23_sem_d_sep, 23_sem_fishers_c [EXTRACTED 1.00]
- **Meta-analysis robustness checks** — 21_meta_analysis_egger_test, 21_meta_analysis_pustejovsky_test, 21_meta_analysis_begg_test, 21_meta_analysis_trim_fill, 21_meta_analysis_leave_one_out, 21_meta_analysis_baujat_plot [EXTRACTED 1.00]
- **Dataset audit function suite (EN)** — lessons_english_best_practices_audit_dataset, lessons_english_best_practices_check_duplicates, lessons_english_best_practices_check_dates, lessons_english_best_practices_check_no_geography, lessons_english_best_practices_check_elevation, lessons_english_best_practices_check_geo_disagreement, lessons_english_best_practices_check_nbsp, lessons_english_best_practices_check_double_period, lessons_english_best_practices_check_taxonrank_infra [EXTRACTED 1.00]
- **Bayesian workflow steps in brms lesson** — 22_bayesian_brms_prior_predictive_check, 22_bayesian_brms_convergence_diagnostics, 22_bayesian_brms_credible_interval, 22_bayesian_brms_loo_cv [EXTRACTED 1.00]
- **Suite de funciones de auditoría (ES)** — lessons_spanish_buenas_practicas_auditar_dataset, lessons_spanish_buenas_practicas_check_duplicados, lessons_spanish_buenas_practicas_check_fechas, lessons_spanish_buenas_practicas_check_sin_geografia, lessons_spanish_buenas_practicas_check_elevacion, lessons_spanish_buenas_practicas_check_geo_disagreement, lessons_spanish_buenas_practicas_check_nbsp, lessons_spanish_buenas_practicas_check_doble_punto, lessons_spanish_buenas_practicas_check_taxonrank_infra [EXTRACTED 1.00]
- **Multivariate Community Analysis** — 16_anosim_simper_mvabund_anosim, 16_anosim_simper_mvabund_simper, 17_pca_nmds_pca, 17_pca_nmds_nmds, 18_biodiversity_diversity [INFERRED 0.75]
- **ANOVA Design Family** — 03_simple_hyp_test_anova, 04_anova_des_p1_crd, 04_anova_des_p1_rbd, 05_anova_des_p2_factorial, 06_anova_des_p3_repeated_measures, 06_anova_des_p3_ancova [INFERRED 0.85]
- **GLM Extensions** — 11_glm_glm, 12_zi_gee_gee, 13_gam_gam, 14_glmm_glmm, 15_spatexpglm_spatial_glm [INFERRED 0.85]
- **Lesson 20 Activity Pattern Datasets** — data_20_act_x_dataset, data_20_act_y_dataset, data_20_activity_dataset, data_20_records_hour_dataset [INFERRED 0.85]

## Communities (40 total, 4 thin omitted)

### Community 1 - "ANOVA Designs & Mixed Models"
Cohesion: 0.05
Nodes (46): Lesson 06: ANOVA Designs Part 3 (Repeated Measures & ANCOVA), Lesson 14: Generalized Linear Mixed-Effects Models, R package: car, R package: dplyr, R package: emmeans, R package: ez, R package: ggplot2, R package: lme4 (+38 more)

### Community 17 - "Time Series & ARIMA"
Cohesion: 0.17
Nodes (13): Lesson 19: Time Series Analysis, R package: astsa, R package: dplyr, R package: forecast, R package: ggplot2, R package: tidyr, R package: tseries, Autocorrelation Function (ACF/PACF) (+5 more)

### Community 20 - "Course Index, Regression & Lesson Map"
Cohesion: 0.22
Nodes (10): Lesson 08: Linear Regression and Correlation, R package: confintr, Correlation, Shared HTML Footer, README - R caffe course index, Lesson map: lessons 8, 11, 14, 22 lead to SEM (lesson 23); shared mistletoe dataset, Creative Commons BY-SA license, How to take the most of these lessons (read, run, apply to own data) (+2 more)

### Community 25 - "Linear & Multiple Regression"
Cohesion: 0.25
Nodes (8): Lesson 09: Multiple Linear Regression, R package: confintr, R package: dplyr, R package: ggplot2, R package: gridExtra, Linear Regression, Model Goodness-of-fit, Multiple Linear Regression

### Community 21 - "Spatial Models"
Cohesion: 0.18
Nodes (11): Lesson 15: Spatially-Explicit GLM/GAM, R package: ggplot2, R package: gstat, R package: mgcv, R package: mpmcorrelogram, R package: ncf, R package: nortest, R package: spatstat (+3 more)

### Community 23 - "ANOVA Designs (CRD/RBD)"
Cohesion: 0.22
Nodes (10): Lesson 04: ANOVA Designs Part 1 (CRD & RBD), R package: car, R package: dplyr, R package: emmeans, R package: ggplot2, R package: tidyr, ANOVA Assumptions, Completely Randomized Design (+2 more)

### Community 19 - "Factorial & Nested ANOVA"
Cohesion: 0.18
Nodes (11): Lesson 05: ANOVA Designs Part 2 (Nested & Factorial), R package: car, R package: dplyr, R package: ggplot2, Effect Sizes, Factorial ANOVA, Interaction Effects, Nested ANOVA (+3 more)

### Community 24 - "R Objects Basics"
Cohesion: 0.25
Nodes (8): Lesson 01: Managing and Operating Objects in R, Barplot, Boxplot, Data Frame, Histogram, Scatterplot, Variable Transformation, Vector

### Community 28 - "Circular Statistics"
Cohesion: 0.29
Nodes (5): Lesson 20: Circular Statistics and Activity Patterns, Circular Statistics, Activity Overlap Coefficient (dhat5), Rayleigh Test, Rose Diagrams

### Community 27 - "GLMs"
Cohesion: 0.29
Nodes (5): Lesson 11: Generalized Linear Models and Data Distributions, R package: AER, R package: lme4, R package: MASS, Data Distributions in Ecology

### Community 18 - "Zero-Inflated Models & GEE"
Cohesion: 0.21
Nodes (10): Lesson 12: Zero-Inflated Models and GEE, R package: AER, Generalized Linear Model (GLM), GEE Correlation Structures, Generalized Estimating Equations (GEE), Zero-Inflated Negative Binomial (ZINB), Zero-Inflated Poisson (ZIP), Generalized Additive Model (GAM) (+2 more)

### Community 30 - "GAMs & Seasonal Data"
Cohesion: 0.33
Nodes (5): Lesson 13: Generalized Additive Models, R package: ggeffects, R package: ggplot2, R package: gratia, R package: mgcv

### Community 13 - "ggplot2 Plotting"
Cohesion: 0.10
Nodes (21): Lesson 02: Making Plots in R (ggplot2), Lesson 17: PCA and nMDS, R package: dplyr, R package: gapminder, R package: ggplot2, R package: ggsci, R package: ggthemes, R package: scales (+13 more)

### Community 4 - "Simple Hypothesis Tests"
Cohesion: 0.08
Nodes (29): Lesson 03: Simple Hypothesis Tests in R, R package: vcd, One-way ANOVA, Chi-square Test, Fisher Exact Test, Kruskal-Wallis Test, t-test, Wilcoxon / Mann-Whitney Test (+21 more)

### Community 29 - "MANOVA"
Cohesion: 0.33
Nodes (5): Lesson 07: MANOVA, R package: MVN, R package: vegan, Multivariate Normality, Course structure: Parts 1-4 (basic, advanced, applied, advanced statistics)

### Community 16 - "Biodiversity Analysis"
Cohesion: 0.15
Nodes (13): Lesson 18: Biodiversity Analysis, R package: BiodiversityR, R package: dplyr, R package: ggplot2, R package: ggpubr, R package: ggsci, R package: Rarefy, R package: vegan (+5 more)

### Community 9 - "ANOSIM / SIMPER / mvabund"
Cohesion: 0.13
Nodes (26): Random Effects, Bird Community by Habitat Dataset (species counts), Negative Binomial GLM, Lesson 16: ANOSIM, SIMPER and mvabund, R package: vegan, R package: ggplot2, R package: dplyr, R package: tidyr (+18 more)

### Community 35 - "Probability & Theory Lessons Index"
Cohesion: 0.67
Nodes (4): Probability Distributions (binomial, Poisson), Probability Theory, Distributions and Summary Statistics (English), Teoria de Probabilidad, Distribuciones y Estadigrafos (Spanish), Theory lessons section

### Community 8 - "Meta-Analysis"
Cohesion: 0.15
Nodes (28): Meta-analysis Crop Damage Dataset (Xe, Se, Ne, Xc, Sc, Nc, hedges_d, var), Lesson 21 - Meta-analysis, R package: meta, R package: metafor, R package: clubSandwich, Meta-analysis Effect Size (Hedges' g, SMD), Random-effects meta-analysis (REML, Hartung-Knapp), Prediction interval (+20 more)

### Community 31 - "Caffe2025 Poster Art"
Cohesion: 0.53
Nodes (6): White Coffee Cup and Saucer, Coffee Splash Droplet, Matrix-Style Digital Code Rain, R Caffe Course Branding, R Caffe 2025 Promotional Image, Coffee-Meets-Data Visual Metaphor

### Community 32 - "Caffe Espresso Logo"
Cohesion: 0.50
Nodes (5): Coffee Crema, White Espresso Cup and Saucer, Splashing Coffee Droplet, R Caffe Coffee Theme, R Caffe Espresso Cup Image

### Community 33 - "Lesson-20 Activity Datasets"
Cohesion: 0.50
Nodes (4): Activity Dataset X (Condition, Video, Date, Photo.Time), Activity Dataset Y (Condition, Video, Date, Time), Activity Patterns Dataset (Condition, Video, Date, Photo.Time), Records per Hour Dataset (value, A, B)

### Community 34 - "CC BY-SA License"
Cohesion: 0.50
Nodes (4): Creative Commons Attribution-ShareAlike (CC BY-SA), Attribution (BY) Term, ShareAlike (SA) Term, License Badge Image

### Community 14 - "Model Averaging & Selection"
Cohesion: 0.16
Nodes (20): Species Threat Proportions and Protected Area Metrics, Global Biodiversity Threat Dataset (Country-level conservation metrics), 10 - Model averaging and regression trees, Model averaging, Akaike Information Criterion (AIC), AICc (small-sample corrected AIC), Bayesian Information Criterion (BIC), Quasi-AIC (qAIC) for overdispersion (+12 more)

### Community 0 - "Bayesian Thinking"
Cohesion: 0.06
Nodes (53): Bird Monthly Abundance Time Series Dataset, Cumulative (ordinal) models, Bayesian Thinking (theory lesson), P-value vs probability of hypothesis (two ways of asking), Bayes' theorem as a learning rule, Prior distribution, Likelihood, Posterior distribution (+45 more)

### Community 10 - "Hypothesis Testing & Inference"
Cohesion: 0.12
Nodes (23): Cactus Populations Dataset (Pop1, Pop2, Pop3), Hypothesis Testing and Statistical Inference, Statistical inference, Scientific vs statistical hypotheses, Permutation test / null distribution built by hand, t-test as approximation to the permutation null, One-tailed vs two-tailed tests, P-value: definition and misinterpretations (+15 more)

### Community 11 - "Sampling Design & Nesting"
Cohesion: 0.13
Nodes (23): Infestation Dataset (valley, site, infestation), Sampling and Experimental Design, Independence of replicates, Population, sample, and inference, Experimental, observational and sampling units, Bias and precision, Sampling strategies (simple random, stratified, systematic, cluster, convenience), Stratified sampling estimator (+15 more)

### Community 3 - "Bayesian Modelling with brms (Lesson 22)"
Cohesion: 0.10
Nodes (37): brm(), get_prior(), bayesplot package, brms package, loo package, MASS package (glm.nb), posterior package, Stan / rstan / cmdstanr backend (+29 more)

### Community 6 - "Causal Thinking & DAGs"
Cohesion: 0.10
Nodes (33): 11_mistletoe_data.csv (Dromiciops gliroides visits), Fontúrbel et al. (2015) J. Ecology mistletoe study, Mistletoe pollination-dispersal-recruitment network, Causal Thinking (theory lesson), Directed acyclic graph (DAG), Prediction vs. causal explanation, Fork (confounder), Chain (mediator) (+25 more)

### Community 2 - "Data Best Practices & Audit"
Cohesion: 0.08
Nodes (44): audit_dataset(), check_dates(), check_double_period(), check_duplicates(), check_elevation(), check_geo_disagreement(), check_nbsp(), check_no_geography() (+36 more)

### Community 5 - "Structural Equation Modeling"
Cohesion: 0.12
Nodes (34): Lesson 23: Structural Equation Modeling (SEM), R package: lavaan, R package: sem, R package: semPlot, R package: piecewiseSEM, R package: DiagrammeR, R package: MASS, R package: lme4 (+26 more)

### Community 15 - "Statistical Power"
Cohesion: 0.16
Nodes (20): Distributing effort: sites vs plants per site under cost constraints, Statistical Power and Sample Size, Four ingredients: effect size, variability, alpha, sample size, Choosing the effect size for planning, Power analysis by simulation, power_sim() simulation function, Power for negative binomial counts (mistletoe visits), power_sites() sites vs plants with ICC (+12 more)

### Community 12 - "Likelihood, AIC & Overfitting"
Cohesion: 0.13
Nodes (23): Enzyme activity data (data/08_enzactivity.csv), Likelihood and AIC (theory lesson), Likelihood, Log-likelihood and maximum likelihood, Likelihood ratio test for nested models, Overfitting, Akaike Information Criterion (AIC), AICc small-sample correction (+15 more)

### Community 7 - "Reporting & Reproducibility"
Cohesion: 0.11
Nodes (30): Reporting and Reproducibility (theory lesson), Reproducibility as the minimum standard, Reporting the methods (vague vs complete methods text), Effect sizes first, P-values second, Reporting a non-significant result, Inline R code in R Markdown (let R write the numbers), Example: negative binomial GLM of Dromiciops visits with rate ratios, UN data (data/13_UN_data.csv): science score ~ income index (+22 more)

### Community 26 - "Model Assumptions & Missing Data"
Cohesion: 0.29
Nodes (8): Model Diagnostics and Data Problems (lesson), Model assumptions ranked by importance (Gelman & Hill), Residual plots for linear models, Formal normality tests (Shapiro-Wilk simulation), Missing data (MCAR, MAR, MNAR), Schielzeth et al. (2020) robustness of LMMs, Knief & Forstmeier (2021) normality lesser of two evils, Nakagawa & Freckleton (2008) missing data

### Community 22 - "DHARMa, Influence & Autocorrelation"
Cohesion: 0.22
Nodes (11): DHARMa package, Overdispersion, Negative binomial GLM, Monito del monte (Dromiciops gliroides) visits example, Outliers, leverage, and influence, Cook's distance, Residual autocorrelation (space, time, groups), Moran's I (+3 more)

## Knowledge Gaps
- **149 isolated node(s):** `R package: car`, `R package: dplyr`, `R package: emmeans`, `R package: ez`, `R package: ggplot2` (+144 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `README - R caffe course index` connect `Course Index, Regression & Lesson Map` to `Bayesian Thinking`, `ANOVA Designs & Mixed Models`, `Bayesian Modelling with brms (Lesson 22)`, `Simple Hypothesis Tests`, `Structural Equation Modeling`, `Causal Thinking & DAGs`, `Reporting & Reproducibility`, `Meta-Analysis`, `ANOSIM / SIMPER / mvabund`, `Hypothesis Testing & Inference`, `Sampling Design & Nesting`, `Likelihood, AIC & Overfitting`, `ggplot2 Plotting`, `Model Averaging & Selection`, `Statistical Power`, `Biodiversity Analysis`, `Time Series & ARIMA`, `Zero-Inflated Models & GEE`, `Factorial & Nested ANOVA`, `Spatial Models`, `ANOVA Designs (CRD/RBD)`, `R Objects Basics`, `Linear & Multiple Regression`, `Model Assumptions & Missing Data`, `GLMs`, `Circular Statistics`, `MANOVA`, `GAMs & Seasonal Data`, `Probability & Theory Lessons Index`?**
  _High betweenness centrality (0.290) - this node is a cross-community bridge._
- **Why does `Model Diagnostics and Data Problems (lesson)` connect `Model Assumptions & Missing Data` to `Bayesian Thinking`, `ANOVA Designs & Mixed Models`, `Data Best Practices & Audit`, `Probability & Theory Lessons Index`, `Simple Hypothesis Tests`, `Bayesian Modelling with brms (Lesson 22)`, `Causal Thinking & DAGs`, `Reporting & Reproducibility`, `Sampling Design & Nesting`, `Likelihood, AIC & Overfitting`, `ggplot2 Plotting`, `Time Series & ARIMA`, `Zero-Inflated Models & GEE`, `Course Index, Regression & Lesson Map`, `Spatial Models`, `DHARMa, Influence & Autocorrelation`, `GLMs`, `GAMs & Seasonal Data`?**
  _High betweenness centrality (0.132) - this node is a cross-community bridge._
- **Why does `Choosing a Model (theory lesson)` connect `Simple Hypothesis Tests` to `Bayesian Thinking`, `ANOVA Designs & Mixed Models`, `Bayesian Modelling with brms (Lesson 22)`, `Structural Equation Modeling`, `Causal Thinking & DAGs`, `Hypothesis Testing & Inference`, `Sampling Design & Nesting`, `Likelihood, AIC & Overfitting`, `Model Averaging & Selection`, `Zero-Inflated Models & GEE`, `Factorial & Nested ANOVA`, `Course Index, Regression & Lesson Map`, `DHARMa, Influence & Autocorrelation`, `ANOVA Designs (CRD/RBD)`, `Linear & Multiple Regression`, `Model Assumptions & Missing Data`, `GLMs`, `GAMs & Seasonal Data`, `Probability & Theory Lessons Index`?**
  _High betweenness centrality (0.116) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Bayesian Thinking (theory lesson)` (e.g. with `Hypothesis Testing and Statistical Inference` and `Partial pooling (shrinkage)`) actually correct?**
  _`Bayesian Thinking (theory lesson)` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `R package: car`, `R package: dplyr`, `R package: emmeans` to the rest of the system?**
  _149 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `ANOVA Designs & Mixed Models` be split into smaller, more focused modules?**
  _Cohesion score 0.05272108843537415 - nodes in this community are weakly interconnected._
- **Should `ggplot2 Plotting` be split into smaller, more focused modules?**
  _Cohesion score 0.10476190476190476 - nodes in this community are weakly interconnected._