# 02_notebooks: find the customer groups

One job: turn sales into one row per customer, then group the customers with K-Means.

## Inputs
- `../01_data/online_retail.csv` (made by the first cell from the downloaded Excel file)

## Steps in [customer_segmentation.ipynb](customer_segmentation.ipynb)
1. Get the data
2. Look at the data: missing customers, cancellations, bad rows, duplicates
3. Clean: 541,909 rows to 392,692 rows
4. Build RFM per customer (Recency, Frequency, Monetary)
5. Look at RFM: very skewed
6. Log transform and scale
7. Choose k with the elbow method and the silhouette score
8. Train K-Means (k = 4) and name the groups
9. Show the groups in 2D with PCA
10. Read the learned centres in real units
11. Put a new customer into a group

## Outputs
Saved inside the notebook. The charts are also in [`../03_results/figures/`](../03_results/figures/).

## Check
Run all cells from top to bottom. The silhouette score for k = 4 should be `0.338`.
