# ALEES-DBSCAN: Summary of Experimental Results

This section presents the overall clustering performance of ALEES-DBSCAN compared with seven baseline clustering algorithms in oracle experiment.

The results are reported separately for 40 synthetic and 15 real-world datasets using five evaluation criteria: Adjusted Rand Index (ARI), Normalized Mutual Information (NMI), Adjusted Mutual Information (AMI), False Noise Rate (FNR), and execution time.

## 1. Synthetic Datasets

Mean evaluation scores across the 40 synthetic datasets.

![Mean clustering performance on synthetic datasets](synthetic_summary.png)

## 2. Real-World Datasets

Mean evaluation scores across the 15 real-world datasets.

![Mean clustering performance on real-world datasets](real_world_summary.png)

---

**Note:** Bold values indicate the best results in each column. Higher values are better for ARI, NMI, and AMI, whereas lower values are better for FNR and execution time. FNR is undefined for K-Means and DPC, which do not explicitly detect noise.

---
To assess statistical significance, separate analyses were conducted for the synthetic and real-world datasets. The Friedman test was used to compare all clustering models across datasets for each evaluation metric. Models were ranked per dataset, with rank 1 assigned to the best score and average ranks (midranks) used for ties. The tie-corrected Friedman statistic, Iman–Davenport statistic, and Nemenyi critical difference were calculated.

Pairwise comparisons between ALEESDBSCAN and each competing model were performed using two-sided Wilcoxon signed-rank tests on per-dataset scores. Differences were oriented so that positive values favoured ALEESDBSCAN (higher ARI, AMI, and NMI; lower FNR and execution time). Datasets with identical scores were excluded, and the absolute differences were ranked using average ranks for ties. The sums of positive (\(R^+\)) and negative (\(R^-\)) ranks were then calculated to assess the direction and magnitude of performance differences.

To account for multiple comparisons, p-values were adjusted using the Holm–Bonferroni correction. Statistical significance was assessed at \(\alpha=0.05\). The pairwise comparison results for the synthetic and real-world datasets are presented in Tables 1 and 2, respectively.
## 3. Statistical Analysis on Synthetic Datasets

Mean evaluation scores across the 15 real-world datasets.

![Mean clustering performance on real-world datasets](statistical_analysis_synthetic_datasets.png)

---


## 4. Statistical Analysis on Real-World Datasets

Mean evaluation scores across the 15 real-world datasets.

![Mean clustering performance on real-world datasets](statistical_analysis_real_datasets.png)

