# Distinguishing Harmful Algal Bloom Advisory Conditions in Oregon Waterbodies Using Sentinel-2 Imagery

[![View Report](https://img.shields.io/badge/View-Full%20Report-blue?style=for-the-badge&logo=github)](https://dustinlit.github.io/google-earth-engine-hab-advisory-oregon-sentinel2/)

**Author:** Dustin Littlefield  
**Project Type:** `Remote Sensing` `Water Quality` `Machine Learning`  
**Technologies:** `Google Earth Engine` `Python` `Sentinel-2` `Random Forest` `Scikit-learn`

## Project Overview

This project investigates the potential of satellite-based remote sensing and machine learning to identify conditions associated with harmful algal bloom (HAB) advisories in Oregon waterbodies.

Using Google Earth Engine, Sentinel-2 imagery was processed to extract spectral characteristics associated with chlorophyll-a using the Two-Band Difference Algorithm (2BDA). These features were used to train a Random Forest classification model to distinguish between advisory and non-advisory conditions across five Oregon waterbodies.

## Key Results

- **Overall Accuracy:** 81.71%
- **Advisory Recall:** 88%
- **Advisory Precision:** 77%
- **Most Important Predictor:** Mean 2BDA

The results demonstrate the potential of satellite-derived spectral features to identify conditions associated with HAB advisories.

## Applications

This approach is intended as a screening tool rather than a method for directly detecting cyanotoxins or confirming harmful algal blooms. Potential applications include identifying waterbodies requiring further investigation, supporting monitoring programs, and prioritizing field sampling.

## Project Documentation

The repository contains the research report, supporting Python notebooks, and Google Earth Engine analysis.

## Author

**Dustin Littlefield**  
[GitHub Portfolio](https://github.com/dustinlit)