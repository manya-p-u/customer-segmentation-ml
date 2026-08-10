
# Customer Segmentation using Machine Learning

A beginner-friendly project that groups customers into segments based on
their age, income, and shopping behaviour, using K-Means Clustering.

## What this project does

- Cleans and explores customer data (age, income, spending score, purchase
  frequency, etc.)
- Uses K-Means Clustering to group customers into 5 segments
- Finds the best number of segments using the Elbow Method and Silhouette
  Score
- Visualizes and names each segment (e.g. High-Value Customers, Budget
  Shoppers, Occasional Customers)
- Gives simple marketing suggestions for each segment

## Tools used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Joblib

## Files in this repo

- `Customer_Segmentation_using_Machine_Learning.ipynb` — the main notebook
  (open in Google Colab or Jupyter)
- `customers_dataset.csv` — the dataset used
- `customer_segments.csv` — final result: each customer with their assigned segment
- `kmeans_customer_segmentation_model.joblib` — the trained model
- `feature_scaler.joblib` — used to scale new data the same way

## Segments found

1. **High-Value Customers** — high income, spend a lot, buy often
2. **High-Income, Low-Spending Customers** — earn well but don't spend much
3. **Average Customers** — moderate income and spending
4. **Budget, Frequent Shoppers** — buy often but spend small amounts
5. **Occasional Customers** — rarely buy, low spending

