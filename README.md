# README: Clustering Techniques Using Wine Dataset

## Purpose of the Lab
The purpose of this lab is to explore and compare two clustering algorithms — **K-Means** and **K-Medoids** — using the Wine Dataset from the `sklearn` library. The objective is to understand the fundamental differences between these clustering methods, evaluate their performance using metrics such as **Silhouette Score** and **Adjusted Rand Index (ARI)**, and visualize the resulting cluster structures.

## Key Insights from Results
- **K-Means** tends to perform efficiently and produces compact, spherical clusters when data is well-scaled and continuous.  
- **K-Medoids** (PAM) is more robust to outliers and can handle non-spherical clusters, as it uses actual data points as cluster representatives instead of means.  
- The **Silhouette Score** indicates how distinct and well-separated the clusters are.  
- The **Adjusted Rand Index (ARI)** measures how closely the clusters align with the true class labels in the dataset.  
- On the Wine dataset, both algorithms usually produce strong results, but **K-Medoids may show slightly lower Silhouette but better robustness to anomalies**.

## Challenges and Decisions Made
- Implementing **K-Medoids (PAM)** required a custom function, as it is not included in the core `sklearn` library. The algorithm was built using pairwise Euclidean distances and iterative medoid swaps.  
- Ensuring fair comparison required **standardizing the data** via z-score normalization, since both algorithms are distance-based and sensitive to scale.  
- **PCA** was used for visualization purposes only, to reduce high-dimensional data into 2D for clear interpretation of cluster separation.  
- Deciding **evaluation metrics** like Silhouette and ARI helped in quantitatively comparing clustering quality and alignment with true labels.

## Conclusion
This lab provided practical experience in applying unsupervised learning methods to real-world datasets, interpreting clustering performance, and understanding when to prefer **K-Means** (for speed and simplicity) or **K-Medoids** (for robustness and interpretability).

