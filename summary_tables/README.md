<img width="908" height="222" alt="table6_average_ranks_synthetic_datasets" src="https://github.com/user-attachments/assets/12910eb1-b1fa-4643-989f-ca6e4b5d9bf6" /># ALEES-DBSCAN: Summary of Experimental Results

This section presents the comparison of ALEES-DBSCAN with other methods and the overall clustering performance of ALEES-DBSCAN compared with seven baseline clustering algorithms in oracle experiment.

The results are reported separately for 40 synthetic and 15 real-world datasets using five evaluation criteria: Adjusted Rand Index (ARI), Normalized Mutual Information (NMI), Adjusted Mutual Information (AMI), False Noise Rate (FNR), and execution time.

## 0. Comparison With Other Methods

![Difference in clustering methods](table1_comparison.png)

## 1. Synthetic Datasets

Mean evaluation scores and average ranks across the 40 synthetic datasets.

![Mean clustering performance on synthetic datasets](table5_mean_scores_synthetic_datasets.png)
![Average ranks on synthetic datasets](table6_average_ranks_synthetic_datasets.png)

## 2. Real-World Datasets

Mean evaluation scores and average ranks across the 15 real-world datasets.

![Mean clustering performance on real-world datasets](table7_mean_scores_real_datasets.png)
![Average ranks on real world datasets](table8_average_ranks_real_datasets.png)

---

**Note:** Bold values indicate the best results in each column. Higher values are better for ARI, NMI, and AMI, whereas lower values are better for FNR and execution time. FNR is undefined for K-Means and DPC, which do not explicitly detect noise.

---
To assess statistical significance, separate analyses were conducted for the synthetic and real-world datasets. The Friedman test was used to compare all clustering models across datasets for each evaluation metric. Models were ranked per dataset, with rank 1 assigned to the best score and average ranks (midranks) used for ties. The tie-corrected Friedman statistic, Iman–Davenport statistic, and Nemenyi critical difference were calculated.

Pairwise comparisons between ALEESDBSCAN and each competing model were performed using two-sided Wilcoxon signed-rank tests on per-dataset scores. Differences were oriented so that positive values favoured ALEESDBSCAN (higher ARI, AMI, and NMI; lower FNR and execution time). Datasets with identical scores were excluded, and the absolute differences were ranked using average ranks for ties. The sums of positive (\(R^+\)) and negative (\(R^-\)) ranks were then calculated to assess the direction and magnitude of performance differences.

To account for multiple comparisons, p-values were adjusted using the Holm–Bonferroni correction. Statistical significance was assessed at \(\alpha=0.05\). The pairwise comparison results for the synthetic and real-world datasets are presented in Tables below.
## 3. Statistical Analysis on Synthetic Datasets

![Friedman and Iman–Davenport test results on synthetic datasets](table9_statistical_analysis_synthetic_datasets.png)
![Wilcoxon signed-rank test results comparing ALEES-DBSCAN with the competing models on synthetic datasets.](table10_statistical_analysis_synthetic_datasets.png)


---


## 4. Statistical Analysis on Real-World Datasets


![Friedman and Iman–Davenport test results on synthetic datasets](table11_statistical_analysis_real_datasets.png)
![Wilcoxon signed-rank test results comparing ALEES-DBSCAN with the competing models on synthetic datasets.](table12_statistical_analysis_real_datasets.png)

---
## 5 Comparison of ALEES-DBSCAN and 𝜀-aware DBSCAN on five datasets.

![clustering results table on synthetic datasets](table13_ALEESDBSCAN_compared_DBSCAN.png)
![clustering results on synthetic datasets](14_ALEESDBSCAN_compared_DBSCAN.png)


