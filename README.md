# Pokémon Clustering using K-Means

This project demonstrates the application of centroid-based clustering techniques to analyze and group Pokémon based on their battle statistics. The primary objective is to identify natural patterns among Pokémon without using predefined class labels by implementing the K-Means clustering algorithm.

The project begins with data loading and exploratory data analysis to understand the dataset's structure, identify missing values, and examine the distribution of important numerical features such as HP, Attack, Defense, Special Attack, Special Defense, and Speed. Appropriate preprocessing steps, including handling missing values and feature standardization using StandardScaler, are performed to ensure that all variables contribute equally during clustering.

To determine the optimal number of clusters, both the Elbow Method and Silhouette Score are used. These evaluation techniques help identify a suitable value of K before training the final K-Means model. Once the model is fitted, each Pokémon is assigned to a cluster, and the cluster centroids are analyzed to understand the common characteristics shared by Pokémon within the same group.

Principal Component Analysis (PCA) is applied to reduce the dataset to two dimensions, allowing the resulting clusters to be visualized through clear and informative scatter plots. Additional visualizations, including average statistics for each cluster, provide further insights into the differences between groups.

The final stage of the project focuses on interpreting the clustering results by examining Pokémon types, generations, and Legendary status across different clusters. These findings help explain the underlying patterns discovered by the clustering algorithm. As a bonus, Mini-Batch K-Means and the Davies–Bouldin Index are included to compare clustering performance with the standard K-Means approach.

This project was developed using Python, Pandas, NumPy, Scikit-learn, Matplotlib, and Seaborn, following clean coding practices and reproducible machine learning workflows. It serves as a practical demonstration of unsupervised learning, data preprocessing, dimensionality reduction, cluster evaluation, and data visualization techniques.
