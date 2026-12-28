# Graph Report - .  (2026-12-28)

## Corpus Check
- 14 files · ~801,438 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 668 nodes · 1239 edges · 43 communities (38 shown, 5 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 112 edges (avg confidence: 0.84)
- Token cost: 260,953 input · 0 output

## Community Hubs (Navigation)
- ANOVA Designs & Mixed Models
- Data Best Practices & Audit
- Bayesian Modelling with brms (Lesson 22)
- Structural Equation Modeling
- Simple Hypothesis Tests
- Meta-Analysis
- Model Diagnostics & Data Problems
- Reporting & Reproducibility
- ANOSIM / SIMPER / mvabund
- Causal Thinking & DAGs
- Bayesian Thinking
- Likelihood, AIC & Overfitting
- Sampling Design & Nesting
- ggplot2 Plotting
- Hypothesis Testing & Inference
- Model Averaging & Selection
- Building brms Models
- Statistical Power
- MANOVA & Correlation
- Biodiversity Analysis
- Time Series & ARIMA
- Zero-Inflated Models & GEE
- Factorial & Nested ANOVA
- Spatial Models
- ANOVA Designs (CRD/RBD)
- GLMs & Lesson Map
- GAMs & Seasonal Data
- R Objects Basics
- Linear & Multiple Regression
- Circular Statistics
- Caffe2025 Poster Art
- MCMC & Convergence
- Caffe Espresso Logo
- Lesson-20 Activity Datasets
- CC BY-SA License
- Design Principles & Blocking
- Priors on the Link Scale
- Errors & Power
- MANOVA Heavy-Metals Data
- Statistical Rethinking Citation
- Plot Aesthetics
- Plot Geometries
- Palm Age-Structure Data

## God Nodes (most connected - your core abstractions)
1. `Lesson 22 - Bayesian statistics with brms` - 50 edges
2. `Lesson 23: Structural Equation Modeling (SEM)` - 49 edges
3. `Choosing a Model (theory lesson)` - 46 edges
4. `Model Diagnostics and Data Problems (lesson)` - 44 edges
5. `README - R caffe course index` - 42 edges
6. `Bayesian Thinking (theory lesson)` - 41 edges
7. `Random Effects (theory lesson)` - 37 edges
8. `Causal Thinking (theory lesson)` - 36 edges
9. `Likelihood and AIC (theory lesson)` - 36 edges
10. `Reporting and Reproducibility (theory lesson)` - 36 edges

## Surprising Connections (you probably didn't know these)
- `Bayesian meta-analysis (se() term)` --semantically_similar_to--> `Multilevel meta-analysis (cases nested in papers)`  [INFERRED] [semantically similar]
  22-bayesian_brms.html → 21-meta_analysis.html
- `Shared mistletoe dataset (Tristerix corymbosus, pollinator, seed disperser) used in lessons 11, 15, 22, 23` --references--> `11_mistletoe_data.csv (Dromiciops gliroides visits)`  [INFERRED]
  images/lesson_map.svg → 22-bayesian_brms.html
- `Restricted permutations (strata)` --semantically_similar_to--> `Non-independent effect sizes`  [INFERRED] [semantically similar]
  16-anosim_simper_mvabund.html → 21-meta_analysis.html
- `Testing implied conditional independences` --semantically_similar_to--> `Lesson 23: Structural Equation Modeling (SEM)`  [INFERRED] [semantically similar]
  lessons/English/causal_thinking.html → 23-sem.html
- `Shared mistletoe dataset (Tristerix corymbosus, pollinator, seed disperser) used in lessons 11, 15, 22, 23` --references--> `Mistletoe pollination-dispersal-recruitment network`  [INFERRED]
  images/lesson_map.svg → 23-sem.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Connected theory trilogy: design, inference, power** — lessons_english_sampling_design_lesson, lessons_english_hypothesis_testing_lesson, lessons_english_statistical_power_lesson [EXTRACTED 1.00]
- **Information criteria family for model selection** — 10_model_averaging_aic, 10_model_averaging_aicc, 10_model_averaging_bic, 10_model_averaging_qaic, 10_model_averaging_dredge [EXTRACTED 1.00]
- **Mistletoe visits: non-significant GLM, wide CI, power follow-up** — lessons_english_hypothesis_testing_absence_of_evidence, lessons_english_hypothesis_testing_confidence_intervals, lessons_english_statistical_power_nb_count_power, 22_bayesian_brms_mistletoe_data [INFERRED 0.85]
- **Three basic DAG structures (fork, chain, collider)** — lessons_english_causal_thinking_fork_confounder, lessons_english_causal_thinking_chain_mediator, lessons_english_causal_thinking_collider, lessons_english_causal_thinking_dag [EXTRACTED 1.00]
- **Information criteria and predictive model comparison** — lessons_english_likelihood_aic_aic, lessons_english_likelihood_aic_aicc, lessons_english_likelihood_aic_bic, lessons_english_likelihood_aic_cross_validation, lessons_english_likelihood_aic_waic_psis_loo [EXTRACTED 1.00]
- **Three ways to deal with groups** — lessons_english_random_effects_complete_pooling, lessons_english_random_effects_no_pooling, lessons_english_random_effects_partial_pooling [EXTRACTED 1.00]
- **Theory lesson sequence: choose, compare, random effects, diagnose, report** — lessons_english_choosing_a_model_lesson, lessons_english_likelihood_aic_lesson, lessons_english_random_effects_lesson, lessons_english_model_diagnostics_lesson, lessons_english_reporting_reproducibility_lesson [EXTRACTED 1.00]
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

## Communities (43 total, 5 thin omitted)

### Community 0 - "ANOVA Designs & Mixed Models"
Cohesion: 0.05
Nodes (46): ANCOVA, R package: car, R package: dplyr, R package: emmeans, R package: ez, R package: ggplot2, Lesson 06: ANOVA Designs Part 3 (Repeated Measures & ANCOVA), R package: lme4 (+38 more)

### Community 1 - "Data Best Practices & Audit"
Cohesion: 0.08
Nodes (42): audit_dataset(), 3-2-1 backup rule, Character encoding (UTF-8) in R code, check_dates(), check_double_period(), check_duplicates(), check_elevation(), check_geo_disagreement() (+34 more)

### Community 2 - "Bayesian Modelling with brms (Lesson 22)"
Cohesion: 0.09
Nodes (41): Leave-one-out influence analysis, Bayes' theorem (posterior ∝ likelihood × prior), Bayesian meta-analysis (se() term), Bayesian workflow (7 steps), brm(), Bürkner (2017) brms, J. Stat. Software, Convergence diagnostics (R-hat, ESS, divergences), 95% credible interval / probability of direction (+33 more)

### Community 3 - "Structural Equation Modeling"
Cohesion: 0.11
Nodes (36): Bayesian SEM with brms, Bootstrapped indirect effects, Tests of directed separation, R package: DiagrammeR, Epskamp 2015 (semPlot), Fisher's C statistic, Global fit indices (chi², CFI, RMSEA, SRMR), lavaan::sem() (+28 more)

### Community 4 - "Simple Hypothesis Tests"
Cohesion: 0.08
Nodes (29): One-way ANOVA, Chi-square Test, Fisher Exact Test, Kruskal-Wallis Test, Lesson 03: Simple Hypothesis Tests in R, t-test, R package: vcd, Wilcoxon / Mann-Whitney Test (+21 more)

### Community 5 - "Meta-Analysis"
Cohesion: 0.15
Nodes (28): Baujat plot, Begg's rank correlation test, R package: clubSandwich, Diaz-Siefer et al. 2022 (biological control on crop pests), Meta-analysis Effect Size (Hedges' g, SMD), Egger's regression test, metabias(), metacont() (+20 more)

### Community 6 - "Model Diagnostics & Data Problems"
Cohesion: 0.13
Nodes (28): Collinearity, Cook (1977) influential observations, Cook's distance, Data exploration protocol (entry errors, missing data), DHARMa package, Dormann et al. (2013) collinearity review, Example: Dromiciops gliroides (monito del monte) visits ~ hab250 + crop_size, Dunn & Smyth (1996) randomized quantile residuals (+20 more)

### Community 7 - "Reporting & Reproducibility"
Cohesion: 0.13
Nodes (26): Culina et al. (2020) low code availability in ecology, Decide the analysis in advance / use causal model to choose covariates, Example: negative binomial GLM of Dromiciops visits with rate ratios, Effect sizes first, P-values second, FAIR principles for sharing data and code, Final reporting checklist, Fraser et al. (2018) questionable research practices, Garden of forking paths (+18 more)

### Community 8 - "ANOSIM / SIMPER / mvabund"
Cohesion: 0.14
Nodes (25): Negative Binomial GLM, Random Effects, ANOSIM, Bray-Curtis dissimilarity, R package: corrplot, R package: dplyr, manyglm(), nested_anosim() (+17 more)

### Community 9 - "Causal Thinking & DAGs"
Cohesion: 0.13
Nodes (25): Adjustment set, Arif & MacNeil (2022) Predictive models aren't for causal inference, Backdoor criterion, Chain (mediator), Cinelli, Forney & Pearl (2024) good and bad controls, Collider (common effect), Testing implied conditional independences, Directed acyclic graph (DAG) (+17 more)

### Community 10 - "Bayesian Thinking"
Cohesion: 0.13
Nodes (23): Bayes' theorem as a learning rule, Beta-binomial example: proportion of mistletoe plants with seedlings, Common misconceptions about Bayesian statistics, Credible interval and reading a posterior, Ellison (2004) Bayesian inference in ecology, Gabry et al. (2019) Visualization in Bayesian workflow, Hobbs & Hooten (2015) Bayesian Models primer, Kruschke (2015) Doing Bayesian Data Analysis (+15 more)

### Community 11 - "Likelihood, AIC & Overfitting"
Cohesion: 0.13
Nodes (23): Enzyme activity data (data/08_enzactivity.csv), Akaike Information Criterion (AIC), Rules for using AIC, AICc small-sample correction, Akaike (1973) Information theory and maximum likelihood, Arnold (2010) Uninformative parameters and AIC, Bayesian Information Criterion (BIC), Burnham & Anderson (2002) Model Selection and Multimodel Inference (+15 more)

### Community 12 - "Sampling Design & Nesting"
Cohesion: 0.13
Nodes (22): Infestation Dataset (valley, site, infestation), Labeling trap for nested sites, Before-After-Control-Impact (BACI) design, Bias and precision, Christie et al. (2019) Simple study designs produce inaccurate estimates, Cluster sampling, Convenience sampling bias, Davies & Gray (2015) spurious accusations of pseudoreplication (+14 more)

### Community 13 - "ggplot2 Plotting"
Cohesion: 0.10
Nodes (21): R package: dplyr, R package: gapminder, R package: ggplot2, Grammar of Graphics, R package: ggsci, R package: ggthemes, Lesson 02: Making Plots in R (ggplot2), nMDS Plot (+13 more)

### Community 14 - "Hypothesis Testing & Inference"
Cohesion: 0.13
Nodes (21): Cactus Populations Dataset (Pop1, Pop2, Pop3), Effect size and dependence of significance on sample size, Gelman & Stern (2006) significant vs not significant, Greenland et al. (2016) guide to misinterpretations, Language of evidence for writing results, Hypothesis Testing and Statistical Inference, Muff et al. (2022) language of evidence, One-tailed vs two-tailed tests (+13 more)

### Community 15 - "Model Averaging & Selection"
Cohesion: 0.16
Nodes (20): Akaike Information Criterion (AIC), AICc (small-sample corrected AIC), Akaike weights and relative variable importance (sw), Bayesian Information Criterion (BIC), Burnham & Anderson (2002) Model selection and multimodel inference, Cordero et al. (2020) socioeconomic drivers of vertebrate threat, Predictor correlation matrix (ggcorr), MuMIn dredge all-subsets model selection (+12 more)

### Community 16 - "Building brms Models"
Cohesion: 0.18
Nodes (17): Anatomy of a brms model (formula, family, priors, data -> Stan), Burkner (2017) brms package, Burkner (2018) advanced brms, Burkner & Vuorre (2019) ordinal regression tutorial, Choosing the family, Model 3: cumulative logit ordinal model of leaf damage classes, Distributional regression (predictors for phi/sigma, not only the mean), Do not use the data twice for priors (+9 more)

### Community 17 - "Statistical Power"
Cohesion: 0.20
Nodes (16): Button et al. (2013) Power failure, Choosing the effect size for planning, Cohen (1988) Statistical Power Analysis for the Behavioral Sciences, Four ingredients: effect size, variability, alpha, sample size, Gelman & Carlin (2014) type S and type M errors, Green & MacLeod (2016) SIMR package, Hoenig & Heisey (2001) The abuse of power, Intraclass correlation (ICC) (+8 more)

### Community 18 - "MANOVA & Correlation"
Cohesion: 0.16
Nodes (13): Lesson 07: MANOVA, R package: MVN, Multivariate Normality, R package: vegan, R package: confintr, Correlation, Lesson 08: Linear Regression and Correlation, Shared HTML Footer (+5 more)

### Community 19 - "Biodiversity Analysis"
Cohesion: 0.15
Nodes (13): R package: BiodiversityR, Species Diversity Indices, R package: dplyr, Evenness, R package: ggplot2, R package: ggpubr, R package: ggsci, Lesson 18: Biodiversity Analysis (+5 more)

### Community 20 - "Time Series & ARIMA"
Cohesion: 0.17
Nodes (13): Autocorrelation Function (ACF/PACF), ARIMA Models, R package: astsa, Cross-correlation Function, Time Series Decomposition, R package: dplyr, R package: forecast, Forecasting (+5 more)

### Community 21 - "Zero-Inflated Models & GEE"
Cohesion: 0.21
Nodes (10): Generalized Linear Model (GLM), R package: AER, GEE Correlation Structures, Generalized Estimating Equations (GEE), Lesson 12: Zero-Inflated Models and GEE, Zero-Inflated Negative Binomial (ZINB), Zero-Inflated Poisson (ZIP), Generalized Additive Model (GAM) (+2 more)

### Community 22 - "Factorial & Nested ANOVA"
Cohesion: 0.18
Nodes (11): R package: car, R package: dplyr, Effect Sizes, Factorial ANOVA, R package: ggplot2, Interaction Effects, Lesson 05: ANOVA Designs Part 2 (Nested & Factorial), Nested ANOVA (+3 more)

### Community 23 - "Spatial Models"
Cohesion: 0.18
Nodes (11): Spatial Autocovariate Approach, R package: ggplot2, R package: gstat, Lesson 15: Spatially-Explicit GLM/GAM, R package: mgcv, R package: mpmcorrelogram, R package: ncf, R package: nortest (+3 more)

### Community 24 - "ANOVA Designs (CRD/RBD)"
Cohesion: 0.22
Nodes (10): ANOVA Assumptions, R package: car, Completely Randomized Design, R package: dplyr, R package: emmeans, R package: ggplot2, Lesson 04: ANOVA Designs Part 1 (CRD & RBD), Post-hoc Analysis (+2 more)

### Community 25 - "GLMs & Lesson Map"
Cohesion: 0.22
Nodes (8): R package: AER, Data Distributions in Ecology, Lesson 11: Generalized Linear Models and Data Distributions, R package: lme4, R package: MASS, Lesson map diagram: How the lessons connect (the road to SEM), Learning path to SEM (08 LM -> 11 GLM -> 14 GLMM / 22 brms -> 23 SEM), Shared mistletoe dataset (Tristerix corymbosus, pollinator, seed disperser) used in lessons 11, 15, 22, 23

### Community 26 - "GAMs & Seasonal Data"
Cohesion: 0.20
Nodes (9): R package: ggeffects, R package: ggplot2, R package: gratia, Lesson 13: Generalized Additive Models, R package: mgcv, Bird Monthly Abundance Time Series Dataset, Cyclic smooths s(month, bs = 'cc'), Elaenia albiceps (fio-fio) migratory bird (+1 more)

### Community 27 - "R Objects Basics"
Cohesion: 0.25
Nodes (8): Barplot, Boxplot, Data Frame, Histogram, Lesson 01: Managing and Operating Objects in R, Scatterplot, Variable Transformation, Vector

### Community 28 - "Linear & Multiple Regression"
Cohesion: 0.25
Nodes (8): Linear Regression, R package: confintr, R package: dplyr, R package: ggplot2, R package: gridExtra, Lesson 09: Multiple Linear Regression, Model Goodness-of-fit, Multiple Linear Regression

### Community 29 - "Circular Statistics"
Cohesion: 0.29
Nodes (5): Circular Statistics, Lesson 20: Circular Statistics and Activity Patterns, Activity Overlap Coefficient (dhat5), Rayleigh Test, Rose Diagrams

### Community 30 - "Caffe2025 Poster Art"
Cohesion: 0.53
Nodes (6): White Coffee Cup and Saucer, Coffee Splash Droplet, Coffee-Meets-Data Visual Metaphor, Matrix-Style Digital Code Rain, R Caffe 2025 Promotional Image, R Caffe Course Branding

### Community 31 - "MCMC & Convergence"
Cohesion: 0.33
Nodes (6): Convergence diagnostics (Rhat, ESS), Grid approximation, Markov chain Monte Carlo (MCMC), LOO cross-validation for model comparison, When something goes wrong (R-hat, ESS, divergences, treedepth, Pareto k), Diagnostic workflow table (problem -> first remedies)

### Community 32 - "Caffe Espresso Logo"
Cohesion: 0.50
Nodes (5): Coffee Crema, White Espresso Cup and Saucer, R Caffe Espresso Cup Image, Splashing Coffee Droplet, R Caffe Coffee Theme

### Community 33 - "Lesson-20 Activity Datasets"
Cohesion: 0.50
Nodes (4): Activity Dataset X (Condition, Video, Date, Photo.Time), Activity Dataset Y (Condition, Video, Date, Time), Activity Patterns Dataset (Condition, Video, Date, Photo.Time), Records per Hour Dataset (value, A, B)

### Community 34 - "CC BY-SA License"
Cohesion: 0.50
Nodes (4): License Badge Image, Creative Commons Attribution-ShareAlike (CC BY-SA), Attribution (BY) Term, ShareAlike (SA) Term

### Community 35 - "Design Principles & Blocking"
Cohesion: 0.50
Nodes (4): Control, replication, randomization, and blocking, Randomized block design, Blocks and paired designs: more power for free, Strategies when sample size is fixed

### Community 36 - "Priors on the Link Scale"
Cohesion: 0.67
Nodes (3): Flat is not uninformative (logit-scale vague priors), Prior predictive check (sample_prior = 'only'), Priors on the scale of the link function

### Community 37 - "Errors & Power"
Cohesion: 0.67
Nodes (3): Share of significant results that are false, Type I and type II errors, Statistical power (1 - beta)

## Knowledge Gaps
- **142 isolated node(s):** `R package: car`, `R package: dplyr`, `R package: emmeans`, `R package: ez`, `R package: ggplot2` (+137 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `README - R caffe course index` connect `MANOVA & Correlation` to `ANOVA Designs & Mixed Models`, `Bayesian Modelling with brms (Lesson 22)`, `Structural Equation Modeling`, `Simple Hypothesis Tests`, `Meta-Analysis`, `Model Diagnostics & Data Problems`, `Reporting & Reproducibility`, `ANOSIM / SIMPER / mvabund`, `Causal Thinking & DAGs`, `Bayesian Thinking`, `Likelihood, AIC & Overfitting`, `Sampling Design & Nesting`, `ggplot2 Plotting`, `Hypothesis Testing & Inference`, `Model Averaging & Selection`, `Building brms Models`, `Statistical Power`, `Biodiversity Analysis`, `Time Series & ARIMA`, `Zero-Inflated Models & GEE`, `Factorial & Nested ANOVA`, `Spatial Models`, `ANOVA Designs (CRD/RBD)`, `GLMs & Lesson Map`, `GAMs & Seasonal Data`, `R Objects Basics`, `Linear & Multiple Regression`, `Circular Statistics`?**
  _High betweenness centrality (0.307) - this node is a cross-community bridge._
- **Why does `Reporting and Reproducibility (theory lesson)` connect `Reporting & Reproducibility` to `Data Best Practices & Audit`, `Meta-Analysis`, `Model Diagnostics & Data Problems`, `Causal Thinking & DAGs`, `Hypothesis Testing & Inference`, `Building brms Models`, `MANOVA & Correlation`, `GLMs & Lesson Map`, `GAMs & Seasonal Data`?**
  _High betweenness centrality (0.188) - this node is a cross-community bridge._
- **Why does `Best Practices for Managing and Analyzing Biological Data` connect `Data Best Practices & Audit` to `Reporting & Reproducibility`?**
  _High betweenness centrality (0.114) - this node is a cross-community bridge._
- **What connects `R package: car`, `R package: dplyr`, `R package: emmeans` to the rest of the system?**
  _142 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `ANOVA Designs & Mixed Models` be split into smaller, more focused modules?**
  _Cohesion score 0.05272108843537415 - nodes in this community are weakly interconnected._
- **Should `Data Best Practices & Audit` be split into smaller, more focused modules?**
  _Cohesion score 0.08478513356562137 - nodes in this community are weakly interconnected._
- **Should `Bayesian Modelling with brms (Lesson 22)` be split into smaller, more focused modules?**
  _Cohesion score 0.09390243902439024 - nodes in this community are weakly interconnected._