---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

*Last updated December 2026.*

Economist and quantitative researcher specializing in causal inference on large administrative and market data. Doctoral research spans housing finance and fair lending, local public finance, and the capitalization of public goods and infrastructure into housing wealth, built on reproducible data pipelines (Python, DuckDB, HPC). Trained in physics, with three years of technology-policy analysis for the White House Office of Science and Technology Policy, including U.S.--China comparisons of government AI R&D investment.

Education
======
* **PhD in Social and Engineering Systems**, Massachusetts Institute of Technology, 2022 -- expected January 2028
  * Institute for Data, Systems, and Society. Advisor: Anette (Peko) Hosoi. MIT Presidential Fellow (2022).
  * Graduate coursework: Fundamentals of Probability; Fundamentals of Statistics; Non-Asymptotic Statistics; Introduction to Mathematical Programming (6.251).
* **BS in Physics; Minor in Statistics and Data Science**, Massachusetts Institute of Technology, 2019
  * Undergraduate research, MIT Neutrino and Dark Matter Group (advisor: Kerstin Perez), 2017--2019: software and laboratory characterization of semiconductor-detector resolution and capacitance for the GAPS antiparticle experiment.
  * MIT--Imperial College London Summer Research Exchange, 2018: software predicting T2K neutrino-detector event rates and uncertainty in oscillation parameters.

Doctoral research
======
**Graduate Researcher**, MIT Institute for Data, Systems, and Society (IDSS), Cambridge, MA, August 2022 -- present

* **Mortgage supervision and lending outcomes.** Compare denial and pricing outcomes for lenders on either side of the CFPB's <span class="tex2jax_ignore">$10 billion</span> supervision threshold, using loan-level HMDA data linked to FDIC bank records (2007--2014) in race-specific event-study and difference-in-discontinuities designs, with inverse-probability weighting for sample selection. Built a reproducible pipeline; reconciled estimates across 521 specifications.
* **Local public expenditure and housing capitalization.** Estimate dynamic house-price responses to local government spending and their heterogeneity by race, income, and the Black--white homeownership gap, using a 2000--2022 county panel of house prices, demographics, labor markets, and government finance. Methods: interactive fixed effects, low-rank matrix completion, multivariate singular spectrum analysis, and double machine learning.
* **Infrastructure access and housing wealth.** Examine how uneven historical access to electricity, telecommunications, and broadband was capitalized into housing values and shaped economic opportunity across U.S. communities.

Applied modeling and software
======
* **Garden: Multiverse and Specification-Curve Toolkit.** Developer.
  * Toolkit organizing analyses across many defensible specifications with checkpointed runs; in development: caching, parallel execution, and curve-level inference for specifications that share data. Also a testbed for research-agent evaluation.
* **Prediction-Market Calibration and Efficiency.** Independent research, 2026 -- present.
  * Designed an ingestion and analytics pipeline for Kalshi exchange data (REST client with retry/backoff, DuckDB schema, historical backfill, live polling) and calibration diagnostics: Brier scores with Murphy decomposition, reliability diagrams, martingale tests of price efficiency, and internal-consistency checks across mutually exclusive contracts.
* **SIAM Graduate Student Mathematical Modeling Camp.** Infectious Disease Modeling Team, June 9--12, 2026.
  * Built the Python parameter-sweep framework for a spatial kinetic Monte Carlo SIRV epidemic model, with parallelized, seed-controlled reproducible runs; added stochastic recovery and immunity-loss transitions and an Euler--Lotka estimator of the effective reproduction number. Code: [github.com/tbabou/GSMMC-Infectious-Diseases](https://github.com/tbabou/GSMMC-Infectious-Diseases). Archived on Zenodo (v1.0.2): [doi:10.5281/zenodo.21043257](https://doi.org/10.5281/zenodo.21043257).
* **Mathematical Problems in Industry Workshop.** Team member, industry problem from Vironix, June 14--18, 2026.
  * Led simulation of the permanent-structural-damage and damage-to-disease-activity feedback components of a mechanistic model of chronic gastrointestinal disease.

Professional experience
======
**Science Policy Fellow**, IDA Science and Technology Policy Institute (STPI), Washington, D.C., July 2019 -- July 2022

* Produced analytical reports for the White House Office of Science and Technology Policy and other federal science agencies; co-developed a framework for comparing U.S. and Chinese government expenditures on AI R&D.
* Supported the National Science and Technology Council Subcommittee on Lab-to-Market on whole-of-government technology-transfer and commercialization strategy.
* Supported OSTP and the National Security Council on electrical-grid resilience to high-altitude electromagnetic pulse and space weather.

Technical skills
======
* **Causal inference:** event studies, difference-in-differences and difference-in-discontinuities, inverse-probability weighting, dynamic panels and GMM, interactive fixed effects, matrix completion, double ML, HAC and Driscoll--Kraay inference
* **Time series:** ARIMA/GARCH, ARX/SARIMAX, VECM, unit-root testing, multivariate singular spectrum analysis, forecast calibration and scoring
* **Optimization:** linear and integer programming (Julia/JuMP, Gurobi)
* **Languages and data:** Python (pandas, Polars, statsmodels, linearmodels, pyfixest, scikit-learn, GeoPandas), R, Julia, MATLAB, SQL, DuckDB, Parquet, Git, LaTeX, Slurm/HPC

Policy reports
======
Institute for Defense Analyses, Science and Technology Policy Institute. Links are on the [Publications]({{ base_path }}/publications/) page.

* Babou, T. F., Pe&ntilde;a, V. I., Dacus, L. A., Olszewski, T. D., and Panko, P. 2021. *Lessons Learned: Implementation of a Federal Prize Competition on Inclusive Innovation Ecosystems.*
* Pe&ntilde;a, V. I., Mandelbaum, J., Babou, T. F., and Cavanaugh, C. P. 2020. *Opportunities to Advance Department of Defense Technology Transfer with Partnership Intermediary Agreements.*
* Colvin, T. J., Liu, I., Babou, T. F., and Wong, G. J. 2020. *A Brief Examination of Chinese Government Expenditures on Artificial Intelligence R&D.*
* Colvin, T. J., Babou, T. F., Crane, K. W., Liu, I., and Wong, G. J. 2019. *A Tentative Framework for Examining U.S. and Chinese Expenditures for Research and Development on Artificial Intelligence.*

Leadership and mentoring
======
* **Research Mentor**, MIT Undergraduate Research Opportunities Program (UROP), Cambridge, MA
  * Mentor an undergraduate researcher on the county-panel project, including a 2026 reproducibility audit.
* **Housing Challenge Director**, MIT Policy Hackathon, Cambridge, MA, Fall 2023
  * Co-designed an eviction-data challenge with Princeton's Eviction Lab; coordinated 50+ participants across 12 teams.
