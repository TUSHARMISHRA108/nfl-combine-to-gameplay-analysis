# From Combine Measurements to NFL Gameplay
### Evaluating the Relationship Between Standardized Athletic Testing and Real-Game Movement Performance Using NFL Player Tracking Data

## Overview

Do traditional NFL Combine measurements accurately reflect how players move during actual NFL games?

This project investigates the relationship between standardized NFL Combine athletic testing and gameplay-derived movement characteristics using NFL player tracking, Combine, and career data from the 2023–2025 draft classes.

Rather than evaluating players using Combine results alone, this project develops position-specific movement profiles from actual gameplay tracking data and examines whether conventional athletic measurements capture the movement characteristics demonstrated on the field.

The analysis covers **320 eligible NFL players across 11 positions** and combines statistical analysis, machine learning, clustering, stability assessment, and exploratory career-usage analysis.

## Research Objectives

1. **Combine vs Gameplay:** Determine whether traditional athletic measurements correspond to movement characteristics observed during actual NFL gameplay.
2. **Position-Specific Movement:** Identify differences in gameplay movement profiles across NFL positions.
3. **Feature Stability:** Evaluate the consistency of tracking-derived movement characteristics across data splits and seasons.
4. **Movement Clustering:** Explore potential movement subgroups within individual positions.
5. **Career Usage:** Investigate associations between gameplay movement characteristics and career participation rates.

## Dataset

The project integrates three major data sources:

- **NFL Combine Data:** Athletic testing measurements, including 40-yard dash, 10-yard split, vertical jump, broad jump, and other available measurements.
- **NFL Player Tracking Data:** Player-level gameplay movement observations.
- **NFL Career Data:** Career participation statistics, including total snaps, active games, and games started.

**Analytical cohort:**
- Draft classes: 2023, 2024, and 2025
- Eligible players: 320
- Football positions: 11
- Movement features: 6

## Gameplay Movement Features

Six principal features were developed to characterize player movement:

| Feature | Description |
|---|---|
| Median Speed | Typical observed movement speed |
| P90 Speed | 90th-percentile observed movement speed |
| Mean Absolute Longitudinal Velocity | Average magnitude of movement along the field's longitudinal axis |
| Mean Lateral Speed | Average lateral movement speed |
| P90 Acceleration | 90th-percentile tracking-derived acceleration magnitude |
| Straightness Ratio | Summary of movement straightness |

These features provide complementary descriptions of movement intensity, direction, and trajectory characteristics.

## Methodology

The project uses the following analytical approaches:

- Data cleaning, integration, and player-level feature engineering.
- Position-specific percentile calculations.
- Spearman rank correlation analysis.
- Benjamini–Hochberg false-discovery-rate correction.
- Five-fold cross-validated regression with baseline comparison.
- Split-half feature stability analysis.
- Cross-season/window consistency analysis.
- K-means and Ward hierarchical clustering.
- Silhouette score and Adjusted Rand Index evaluation.
- Draft-adjusted career-usage association analysis.
- Bootstrap confidence intervals for selected associations.

## Key Findings

- Traditional Combine measurements generally showed weak relationships with selected gameplay movement characteristics.
- The evaluated regression models did not meaningfully outperform simple mean-prediction baselines.
- Gameplay movement characteristics varied across football positions, supporting position-specific analysis.
- Speed-related and longitudinal movement features generally showed stronger split-half stability than lateral speed and straightness.
- Exploratory clustering identified potential within-position movement variation, although cluster separation was generally modest.
- Selected position- and draft-cohort-specific movement characteristics showed associations with career usage rates. These findings remain exploratory due to small sample sizes.

## Visual Results

The project includes five analytical visualizations:

1. Position-specific gameplay movement profiles.
2. Combine measurements versus gameplay movement relationships.
3. Movement feature stability analysis.
4. Position-specific clustering quality.
5. Gameplay movement and career usage associations.

## Technology Stack

- Python
- Pandas
- NumPy
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook / Kaggle

## Research Contribution

This project provides a structured framework for comparing standardized athletic testing with movement observed during professional football gameplay.

Its central idea is that **Combine measurements and gameplay tracking offer complementary perspectives on player performance**. By developing position-specific movement profiles and examining their statistical relationships with traditional athletic tests, the project explores how tracking data can contribute additional descriptive information to NFL player evaluation.

The findings do not establish a validated scouting or career-prediction system. Instead, they provide a foundation for further research using larger player cohorts, richer tactical context, and independent validation.

## Author

**Tushar Kumar Mishra**

B.S. Applied AI & Data Science  
Indian Institute of Technology Jodhpur

## Project Status

Research and analytical development completed for the current 2023–2025 player cohort. Further validation and expansion to additional seasons are potential future directions.
