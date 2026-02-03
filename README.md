# Task-12
KMeans-Customer Segmentation
Mall Customer Segmentation using KMeans
Project Overview:
This project demonstrates customer segmentation using KMeans clustering, an unsupervised machine learning algorithm. The goal is to group mall customers based on their Annual Income and Spending Score, which helps businesses understand customer behavior and target marketing strategies effectively.

Dataset:
Name: Mall Customer Segmentation Dataset
Source: Kaggle
Key Features Used:
Annual Income (k$)
Spending Score (1–100)
Dropped Column: CustomerID (not useful for clustering)

Tools & Technologies:
Python
Pandas, NumPy
Matplotlib
Scikit-learn

Steps Performed:
Loaded the mall customer dataset and inspected relevant features.
Removed the CustomerID column as it does not contribute to clustering.
Applied StandardScaler to normalize features for distance-based clustering.
Trained KMeans for multiple values of K and recorded inertia values.
Used the Elbow Method to identify the optimal number of clusters.
Trained the final KMeans model with the selected K value.
Added cluster labels back to the original dataset.
Visualized customer clusters using a scatter plot
Interpreted clusters and labeled them as different customer types.

Cluster Interpretation:
Cluster 0: Low Income – Low Spending (Careful Customers)
Cluster 1: High Income – Low Spending (Conservative Customers)
Cluster 2: Low Income – High Spending (Impulsive Customers)
Cluster 3: High Income – High Spending (Premium Customers)
Cluster 4: Average Income – Average Spending (Standard Customers)

Results:
Identified meaningful customer segments using unsupervised learning.
Generated elbow plot and cluster visualization.
Produced a segmented dataset useful for business analysis.

Conclusion:
This project shows how KMeans clustering can be applied to real-world business data for customer segmentation. Proper feature scaling and cluster interpretation are crucial for obtaining meaningful insights.
