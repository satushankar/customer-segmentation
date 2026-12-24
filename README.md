# Customer Segmentation (RFM + K-Means)

My first unsupervised learning project. I group the customers of an online shop by how they buy, without any labels.

## Data

UCI "Online Retail" dataset: 541,909 sales of a UK online gift shop, Dec 2010 to Dec 2011 (CC BY 4.0).
The notebook downloads it into `data/` on the first run.

## Steps

1. Clean the sales: remove rows without a customer, cancelled orders, zero prices and duplicates.
2. Build RFM per customer: Recency (days since last order), Frequency (number of orders), Monetary (money spent).
3. Log-transform and scale the RFM values.
4. Choose the number of groups with the elbow method and the silhouette score.
5. Train K-Means with k = 4 and name the groups.
6. Show the groups in 2D with PCA.
7. Put a new customer into a group.

## Results

4,338 customers, 4 segments:

| Segment | Customers | Days since last order | Orders | Money spent (£) |
|---|---|---|---|---|
| Champions | 713 | 12 | 13.8 | 8,088 |
| New customers | 837 | 18 | 2.2 | 557 |
| At risk | 1,166 | 72 | 4.1 | 1,802 |
| Lost | 1,622 | 182 | 1.3 | 341 |

Silhouette score for k = 4: 0.338.

## Run it

```
pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```
