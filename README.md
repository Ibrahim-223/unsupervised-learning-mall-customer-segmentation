# Mall Customer Segmentation using Unsupervised Learning

## Project Overview
This project focuses on grouping mall customers based on their Annual Income and Spending Score using Unsupervised Machine Learning.

The main goal is to understand customer behaviour and help mall management create better marketing strategies.

## Dataset
- **Dataset:** Mall Customer Segmentation
- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **Total Records:** 200 customers
- **Features:** Gender, Age, Annual Income, Spending Score

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook

## Project Workflow

1. **Data Loading:** Loaded the customer dataset using Pandas.
2. **Data Cleaning:** Checked missing values and dataset information.
3. **Exploratory Data Analysis (EDA):** Used histograms, pairplots and heatmaps to understand the data.
4. **Feature Scaling:** Applied StandardScaler to scale numerical features.
5. **Elbow Method:** Used to find a suitable number of clusters for K-Means.
6. **Silhouette Score:** Evaluated clustering performance.
7. **K-Means Clustering:** Grouped customers into different segments.
8. **Hierarchical Clustering:** Used a dendrogram and Agglomerative Clustering.
9. **DBSCAN Clustering:** Identified dense customer groups and noise points.
10. **Model Comparison:** Compared all three algorithms using Silhouette Score.

## Algorithms Used

- **K-Means:** Groups customers into a predefined number of clusters.
- **Hierarchical Clustering:** Creates customer groups using a hierarchical tree structure.
- **DBSCAN:** Groups customers based on data density and identifies noise points.

## Business Insights

Customer segmentation can help mall management:

- Provide loyalty rewards to high-spending customers.
- Offer premium deals to high-income customers.
- Provide budget promotions to price-sensitive customers.
- Improve marketing strategies using customer behaviour.

## Conclusion

This project helped me understand Unsupervised Learning and different clustering techniques.

I compared K-Means, Hierarchical Clustering and DBSCAN to identify meaningful customer segments.

K-Means is recommended for this project because its customer groups are easy to understand and useful for business decisions.

## Author
**Ibrahim Ansari**

GitHub: [Ibrahim-223](https://github.com/Ibrahim-223)
