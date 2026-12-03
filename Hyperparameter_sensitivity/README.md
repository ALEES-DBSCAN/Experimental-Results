
# ALEES-DBSCAN – Hyperparameter Sensitivity Analysis

## Overview

This report investigates the sensitivity of ALEES-DBSCAN to its two hyperparameters, `k` and `min_samples`, across five synthetic datasets:

- 2d-10c
- Aggregation
- Chainlink
- CURE-T1-2000N-2D
- Jain

The objective is to examine how different parameter combinations affect clustering performance and how consistently the algorithm performs across different dataset structures.

## Evaluation and Visualizations

Clustering performance is evaluated using three external metrics:

- **ARI (Adjusted Rand Index)**
- **AMI (Adjusted Mutual Information)**
- **NMI (Normalized Mutual Information)**

The report includes ARI heatmaps showing performance across parameter combinations, alongside line plots illustrating how ARI, AMI, and NMI change when one parameter varies while the other is fixed.

## Main Findings

The analysis reveals two general patterns:

- **More stable performance:** 2d-10c and CURE-T1-2000N-2D show broad regions of high clustering performance across different parameter combinations.
- **Greater parameter sensitivity:** Aggregation, Chainlink, and Jain exhibit more noticeable performance variations, highlighting the interaction between `k` and `min_samples`.

Overall, the results indicate that the effect of each hyperparameter depends on the value of the other and on the structure of the dataset. Increasing either parameter does not necessarily improve clustering performance.

## Conclusion

The sensitivity analysis demonstrates that ALEES-DBSCAN responds differently to parameter changes depending on the dataset. While some datasets maintain strong performance across a wide range of configurations, others require more careful parameter selection.

These findings motivate further investigation into the robustness of ALEES-DBSCAN under different hyperparameter configurations.

---

**Scope:** This report focuses on ARI, AMI, and NMI. It does not analyse FNR or execution time as functions of the hyperparameters.

## Hyperparameter Sensitivity Report

The full report is available below:

[View Hyperparameter Sensitivity Report (PDF)](reports/Hyperparameter_Sensitivity_Report.pdf)

<iframe src="reports/Hyperparameter_Sensitivity_Report.pdf" width="100%" height="600px"></iframe>
