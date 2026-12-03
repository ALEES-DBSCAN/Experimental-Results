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

## 3. Statistical Analysis on Synthetic Datasets

Mean evaluation scores across the 15 real-world datasets.

![Mean clustering performance on real-world datasets](statistical_analysis_synthetic_datasets.png)

---


## 4. Statistical Analysis on Real-World Datasets

Mean evaluation scores across the 15 real-world datasets.

![Mean clustering performance on real-world datasets](statistical_analysis_real_datasets.png)

