🌀 Task 8: K-Means Clustering
📌 Objective

The goal of this task is to apply unsupervised learning using K-Means clustering, determine the optimal number of clusters using the Elbow Method, and evaluate the results with the Silhouette Score.

🔧 Tools & Libraries

Python 3

Scikit-learn (KMeans, PCA, silhouette_score)

Pandas, NumPy

Matplotlib (visualization)

📊 Steps
1. Load & Preprocess Data

Used the Iris dataset (can be replaced with any dataset).

Features were standardized using StandardScaler.

2. Dimensionality Reduction (Optional)

Applied PCA to reduce the dataset to 2D for visualization.

3. Apply K-Means & Find Optimal K

Fitted KMeans for different values of k.

Used the Elbow Method (plotting WCSS/Inertia vs K) to choose the best number of clusters.

4. Train Final K-Means Model

Selected k=3 (for Iris dataset).

Assigned cluster labels to each data point.

5. Visualize Clusters

Plotted data points in PCA-reduced space with color-coded clusters.

Plotted centroids (after PCA transformation) as red "X".

6. Evaluate Model

Computed the Silhouette Score to assess clustering quality.

Higher score = better clustering.

📈 Results

Optimal K (Elbow Method): ~3

Silhouette Score: ~0.55 (moderately good clustering for Iris dataset)

Cluster Visualization: Shows clear separation between clusters.

📷 Sample Visualizations

Elbow Method Curve

K-Means Clusters with Centroids (PCA space)

✅ Summary

This task demonstrated how to:

Perform clustering with K-Means.

Use the Elbow Method to select the best K.

Visualize clusters in 2D using PCA.

Evaluate clustering using the Silhouette Score.
