# Mapping the Anaemia Burden in India
### A District-Level Spatial Analysis Using NFHS-5 Data (2019–2021)

## Overview

This project explores the geographical distribution of anaemia among children aged 6–59 months across India using district-level data from the fifth National Family Health Survey (NFHS-5).

The study examines variations in child anaemia prevalence across Indian districts, identifies statistically significant geographical clusters, and investigates whether districts with high child anaemia prevalence also experience higher levels of other nutritional and women's health challenges.

This is an independent exploratory public-health data analysis project.

## Research Objectives

The project aims to:

- Examine the distribution of child anaemia prevalence across 707 Indian districts.
- Compare anaemia prevalence across states and union territories.
- Identify geographical patterns and spatial clusters of high and low child anaemia prevalence.
- Investigate associations between child anaemia, child stunting, child underweight, and women's anaemia indicators.

## Dataset and Source

**Source:** National Family Health Survey (NFHS-5), 2019–2021  
**Publisher:** Ministry of Health and Family Welfare, Government of India  
**Data provider:** International Institute for Population Sciences (IIPS)

The analysis uses district-level factsheet indicators covering child anaemia, women's anaemia, child stunting, and child underweight.

[Access the NFHS-5 District Factsheets Dataset](https://data.gov.in/resource/india-districts-factsheets-national-family-health-survey-nfhs-5-2019-2021-provisional)

## Methodology

The analysis was conducted using the following stages:

1. **Data preparation:** Loading, cleaning, validating and preparing the district-level dataset.
2. **Exploratory data analysis:** Examining distributions, descriptive statistics and state-level differences.
3. **Correlation and regression:** Exploring relationships between selected nutritional and anaemia indicators.
4. **Geographical visualisation:** Creating district-level choropleth maps using geographical boundary data.
5. **Global spatial autocorrelation:** Applying Global Moran's I to investigate whether similar anaemia prevalence values cluster geographically.
6. **Local spatial autocorrelation:** Using Local Indicators of Spatial Association (LISA) to identify High–High, Low–Low and spatial outlier districts.
7. **Cross-indicator comparison:** Comparing High–High and Low–Low clusters using Mann–Whitney U tests, rank-biserial effect sizes and Benjamini–Hochberg correction.

## Key Findings

- Mean district-level child anaemia prevalence was approximately **65.82%**.
- Global Moran's I was **0.5758**, with a permutation p-value of **0.001**, indicating significant positive spatial autocorrelation among the 703 connected districts analysed.
- The final LISA analysis identified **41 High–High districts** and **54 Low–Low districts**.
- High–High districts had higher average child stunting and underweight prevalence than Low–Low districts.
- Comparisons across five additional health indicators showed statistically significant differences between High–High and Low–Low districts after multiple-testing correction.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib
- GeoPandas
- PySAL (libpysal and esda)
- SciPy
- Statsmodels

## Repository Contents

The repository contains the Jupyter Notebook documenting the data preparation, analysis, visualisations and statistical findings.

Additional project documentation and research outputs may be added as the project develops.

## Limitations

- The study uses secondary, district-level survey data rather than individual-level observations.
- District-level associations should not be interpreted as individual-level relationships or causal effects.
- Some estimates, particularly for pregnant women, were suppressed because of insufficient unweighted sample sizes.
- District-level averages calculated in this project are not substitutes for official state-level survey estimates.
- Spatial analysis depends on the geographical boundary definitions and contiguity assumptions used.
- The findings are exploratory and do not constitute a validated predictive model.

## Conclusion

This project explores child anaemia in India through a geographical and statistical perspective. By combining public-health indicators with spatial analysis, it investigates how anaemia prevalence varies across districts and how high-prevalence clusters relate to broader nutritional and women's health challenges.

The analysis highlights the importance of examining geographical patterns when studying public-health inequalities.

---

**Project Type:** Independent Exploratory Research Project  
**Domain:** Public Health Analytics | Spatial Epidemiology | Data Science
