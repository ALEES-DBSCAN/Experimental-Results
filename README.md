# Experimental-Results
This repository contains the clustering results of ALEES-DBSCAN and seven baseline clustering algorithms evaluated on synthetic and real-world datasets.

The results were obtained using an oracle grid search based on the Adjusted Rand Index (ARI) to select the best-performing hyperparameter configuration for each algorithm. Ground-truth labels were not used by any of the clustering algorithms during model fitting or clustering; they were used exclusively for evaluating the results.

The reported evaluation metrics include:

Adjusted Rand Index (ARI)

Normalized Mutual Information (NMI)

Adjusted Mutual Information (AMI)

False Noise Ratio (FNR)

Execution Time
