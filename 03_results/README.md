# 03_results: the customer groups

Copied from the notebook outputs. 4,338 customers, k = 4, silhouette 0.338.

| Segment | Customers | Days since last order | Orders | Money spent (£) |
|---|---|---|---|---|
| Champions | 713 | 12 | 13.8 | 8,088 |
| New customers | 837 | 18 | 2.2 | 557 |
| At risk | 1,166 | 72 | 4.1 | 1,802 |
| Lost | 1,622 | 182 | 1.3 | 341 |

| k | Inertia | Silhouette |
|---|---|---|
| 2 | 6484 | 0.433 |
| 3 | 4869 | 0.337 |
| **4** | **3939** | **0.338** |
| 5 | 3297 | 0.316 |
| 6 | 2856 | 0.312 |

## Figures
| File | Shows |
|---|---|
| [rfm_histograms.png](figures/rfm_histograms.png) | raw RFM values, very skewed |
| [rfm_after_log_scale.png](figures/rfm_after_log_scale.png) | the same values after log and scaling |
| [choose_k.png](figures/choose_k.png) | elbow curve and silhouette score for k = 2 to 10 |
| [segments_pca.png](figures/segments_pca.png) | all customers in 2D, coloured by segment |
