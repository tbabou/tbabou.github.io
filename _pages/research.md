---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

My research uses causal inference on large administrative and market data to study housing finance and fair lending, local public finance, and the capitalization of public goods and infrastructure into housing wealth.

## Doctoral research

Graduate Researcher, MIT Institute for Data, Systems, and Society (IDSS), August 2022 -- present.

### Mortgage supervision and lending outcomes

I compare denial and pricing outcomes for lenders on either side of the CFPB's <span class="tex2jax_ignore">$10 billion</span> supervision threshold. The data are loan-level HMDA records linked to FDIC bank records for 2007--2014. The designs are race-specific event studies and difference-in-discontinuities, with inverse-probability weighting for sample selection. I built a reproducible pipeline for the analysis and reconciled estimates across 521 specifications.

### Local public expenditure and housing capitalization

I estimate dynamic house-price responses to local government spending, and how those responses vary by race, income, and the Black--white homeownership gap. The data are a 2000--2022 county panel of house prices, demographics, labor markets, and government finance. The methods are interactive fixed effects, low-rank matrix completion, multivariate singular spectrum analysis, and double machine learning.

### Infrastructure access and housing wealth

I examine how uneven historical access to electricity, telecommunications, and broadband was capitalized into housing values and shaped economic opportunity across U.S. communities.

## Applied modeling and software

### Garden: multiverse and specification-curve toolkit

Garden is a toolkit that organizes analyses across many defensible specifications, with checkpointed runs. Caching, parallel execution, and curve-level inference for specifications that share data are in development. The toolkit is also a testbed for research-agent evaluation.

### Prediction-market calibration and efficiency

Independent research, 2026 -- present.

I designed an ingestion and analytics pipeline for Kalshi exchange data: a REST client with retry and backoff, a DuckDB schema, historical backfill, and live polling. The calibration diagnostics are Brier scores with Murphy decomposition, reliability diagrams, martingale tests of price efficiency, and internal-consistency checks across mutually exclusive contracts.

### Spatial epidemic modeling

SIAM Graduate Student Mathematical Modeling Camp, Infectious Disease Modeling Team, June 9--12, 2026.

I built the Python parameter-sweep framework for a spatial kinetic Monte Carlo SIRV epidemic model, with parallelized, seed-controlled reproducible runs. I also added stochastic recovery and immunity-loss transitions and an Euler--Lotka estimator of the effective reproduction number. Code: [github.com/tbabou/GSMMC-Infectious-Diseases](https://github.com/tbabou/GSMMC-Infectious-Diseases). Archived on Zenodo (v1.0.2): [doi:10.5281/zenodo.21043257](https://doi.org/10.5281/zenodo.21043257).

### Mechanistic model of chronic gastrointestinal disease

Mathematical Problems in Industry Workshop, industry problem from Vironix, June 14--18, 2026.

I led simulation of the permanent-structural-damage and damage-to-disease-activity feedback components of a mechanistic model of chronic gastrointestinal disease.
