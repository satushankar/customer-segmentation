<p align="center">
  <img src="_assets/banner.svg" alt="Customer Segmentation: RFM features and K-Means, 4 segments" width="100%">
</p>

# Customer Segmentation (RFM + K-Means)

Can we split the customers of an online shop into useful groups, without any labels? This is my first unsupervised learning project. There is no answer column: K-Means finds the groups by itself, and I read the groups and decide what they mean for the business.

**Open the notebook:** [02_notebooks/customer_segmentation.ipynb](02_notebooks/customer_segmentation.ipynb)

## How it works

```mermaid
flowchart LR
    A[541,909 sales rows] --> B[Clean<br/>392,692 rows]
    B --> C[RFM per customer<br/>4,338 rows]
    C --> D[Log + scale]
    D --> E[Choose k<br/>elbow + silhouette]
    E --> F[K-Means, k = 4]
    F --> G[Name the segments]
```

**RFM** turns many sales rows into 3 numbers per customer:
- **Recency:** days since the last order (small is good)
- **Frequency:** number of orders (big is good)
- **Monetary:** total money spent (big is good)

The values are very skewed (one customer spent £280,206, the middle customer £669), so I log-transform and scale them before K-Means. K-Means works with distances, and without scaling the money column would decide everything.

<p align="center">
  <img src="03_results/figures/rfm_histograms.png" alt="RFM before log and scaling" width="100%">
  <img src="03_results/figures/rfm_after_log_scale.png" alt="RFM after log and scaling" width="100%">
</p>

## Choosing the number of groups

<p align="center">
  <img src="03_results/figures/choose_k.png" alt="Elbow curve and silhouette score for k = 2 to 10" width="100%">
</p>

k = 2 has the best silhouette score (0.433), but "good vs bad customers" is too simple to act on. k = 4 sits at the elbow, scores slightly better than k = 3 (0.338 vs 0.337), and gives groups a shop can use.

## Results

<p align="center">
  <img src="03_results/figures/segments_pca.png" alt="Customers in 2D with PCA, coloured by segment" width="560">
</p>

| Segment | Customers | Days since last order | Orders | Money spent (£) | What the shop can do |
|---|---|---|---|---|---|
| Champions | 713 | 12 | 13.8 | 8,088 | reward them, early access, ask for reviews |
| New customers | 837 | 18 | 2.2 | 557 | welcome emails, a second-order offer |
| At risk | 1,166 | 72 | 4.1 | 1,802 | win-back emails before they leave |
| Lost | 1,622 | 182 | 1.3 | 341 | one cheap campaign, then stop spending |

The 2D picture (PCA) keeps 93.9% of the spread, so it is an honest view of the 3D data. The trained model is only 4 centres (12 numbers). It does not store the customers.

All numbers: [03_results/README.md](03_results/README.md)

## Project structure

```
customer-segmentation/
├── 01_data/          raw sales (downloaded by the notebook, not in git)
├── 02_notebooks/     the notebook, step by step
├── 03_results/       tables and figures
├── _assets/          README banner
└── requirements.txt
```

The numbers show the order: data, then the notebook, then the results. Each folder has its own README with its inputs, steps, outputs and a check.

## Run it

```bash
git clone https://github.com/satushankar/customer-segmentation.git
cd customer-segmentation
pip install -r requirements.txt
jupyter notebook 02_notebooks/customer_segmentation.ipynb
```

The first cell downloads the data (about 23 MB) and reads the Excel file once. The first run can take a few minutes.

## Data

[Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail), UCI Machine Learning Repository, CC BY 4.0. Chen, Sain and Guo, 2012.

## My ML projects

1. [Sentiment Analysis](https://github.com/satushankar/sentiment-analysis): text, supervised
2. [Online Shoppers Intention](https://github.com/satushankar/online-shoppers-intention): tabular, supervised, imbalanced classes
3. **Customer Segmentation** (this one): unsupervised, K-Means
4. [Digit Recognition](https://github.com/satushankar/digit-recognition): computer vision, deep learning, CNN
