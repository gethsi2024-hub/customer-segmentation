# Customer Segmentation using K-Means
Completed as part of an online internship 

Grouping customers by age, income and buying behaviour so that marketing can target each group differently.

## Dataset

Source: Kaggle

Dataset: Customer Segmentation : Clustering

Author: Vishakh Dapat

Link: https://www.kaggle.com/datasets/vishakhdapat/customer-segmentation-clustering

The dataset is publicly available on Kaggle.
All preprocessing, exploratory data analysis,
feature engineering and clustering were performed
as part of this project.

## Method
1. Cleaning and feature engineering (age, total children, total spending, campaign acceptance)
2. Exploratory analysis with histograms, box plots and heatmaps
3. Standard scaling of 7 features: age, income, total spending, web purchases, store purchases, monthly web visits, recency
4. Elbow method, then K-Means with 6 clusters

## Segments found
| Cluster | Segment | Customers |
|---|---|---|
| 0 | Low-value, inactive | 381 |
| 1 | Active medium-value | 417 |
| 2 | High-value traditional (older, prefers stores) | 330 |
| 3 | Recently active low-value | 446 |
| 4 | Premium high-value | 328 |
| 5 | Older low-value | 314 |

## How to run
    pip install -r requirements.txt
    jupyter notebook analysis_model.ipynb

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Author
Gethsiya J
