# 01_data: raw sales

The notebook downloads the dataset here on its first run. The data files are not in git, only this README.

## Source
- [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail), UCI Machine Learning Repository
- Chen, Sain and Guo, Journal of Database Marketing and Customer Strategy Management, 2012
- Licence: CC BY 4.0

## What lands here
| Path | What it is |
|---|---|
| `online_retail.zip` | the downloaded archive |
| `Online Retail.xlsx` | the original Excel file (slow to read) |
| `online_retail.csv` | a CSV copy, so later runs load fast |

All sales of a UK online gift shop from Dec 2010 to Dec 2011. One row = one product line on one invoice.

## Check
The first notebook cell prints `(541909, 8)`.
