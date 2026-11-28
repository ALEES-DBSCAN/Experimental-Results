# Experimental-Results
This repository contains the clustering results of ALEES-DBSCAN and seven baseline clustering algorithms evaluated on synthetic and real-world datasets.

The results were obtained using an oracle grid search based on the Adjusted Rand Index (ARI) to select the best-performing hyperparameter configuration for each algorithm. Ground-truth labels were not used by any of the clustering algorithms during model fitting or clustering; they were used exclusively for evaluating the results.

The reported evaluation metrics include:

Adjusted Rand Index (ARI)

Normalized Mutual Information (NMI)

Adjusted Mutual Information (AMI)

False Noise Ratio (FNR)

Execution Time


# Dataset

The experimental results reported in our study are available on Zenodo:

Dataset: Clustering Results of ALEES-DBSCAN and Seven Baseline Models on 40 Synthetic and 15 Real-World Datasets

DOI: 10.5281/zenodo.24623843

The dataset contains the clustering evaluation results obtained from 40 synthetic and 15 real-world datasets, comparing ALEES-DBSCAN with seven baseline models.

# Citation

If you use this dataset in your research, please cite it as follows:

Mousavijad, L., & Mousavijad, A. (2026). Clustering Results of ALEES-DBSCAN and Seven Baseline Models on 40 Synthetic and 15 Real-World Datasets. Zenodo. https://doi.org/10.5281/zenodo.24623843
