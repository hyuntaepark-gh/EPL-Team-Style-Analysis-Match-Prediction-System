# EPL Team Style Analysis & Match Prediction System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![K-Means](https://img.shields.io/badge/K--Means-Clustering-2563EB?style=flat-square)
![PCA](https://img.shields.io/badge/PCA-Dimensionality%20Reduction-7C3AED?style=flat-square)
![Sports Analytics](https://img.shields.io/badge/Sports-Analytics-15803D?style=flat-square)
![Statistical Analysis](https://img.shields.io/badge/Statistical-Analysis-475569?style=flat-square)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-DC2626?style=flat-square)

## Project Overview

A football analytics project designed to identify English Premier League team playing styles through statistical analysis, unsupervised machine learning, and dimensionality reduction.

The project explores how team-level performance indicators can be transformed into interpretable tactical profiles.

## Research Objectives

- Identify distinct Premier League team playing styles
- Compare multidimensional team performance indicators
- Apply unsupervised machine learning to team segmentation
- Visualize relationships between tactical profiles
- Establish a foundation for future match outcome prediction

## Analytical Methodology

1. Team-level data preparation
2. Performance feature selection
3. Feature standardization
4. K-Means clustering
5. Principal Component Analysis
6. Cluster interpretation and visualization

## Team Style Clustering

The clustering analysis identifies four reported team-style groups:

| Cluster | Tactical Interpretation |
|---|---|
| Attacking | Attack-oriented performance profile |
| Balanced | Relatively balanced team characteristics |
| Aggressive | Aggressive playing-style indicators |
| Struggling / Passive | Lower-performing or passive characteristics |

These labels represent analytical interpretations of the observed clusters rather than official tactical classifications.

## Principal Component Analysis

![PCA Team Styles](screenshot/epl_pca_team_styles.png)

The reported PCA analysis retains approximately 87% of the variance within the selected components, providing a lower-dimensional representation of team performance characteristics.

## Applications

- Football team performance benchmarking
- Tactical profile comparison
- Opponent analysis
- Sports data visualization
- Analytical scouting support

## Project Scope

The current documented analysis focuses on team-style clustering and dimensionality reduction.

Match outcome prediction represents a proposed extension of this analytical framework and should not be interpreted as a fully validated predictive system.

## Future Development

- Historical match-level feature engineering
- Time-aware predictive model validation
- Match outcome probability estimation
- Comparison against baseline prediction methods

## Author

Hyuntae Park

[Professional Portfolio](https://hyuntaepark-gh.github.io/)
