# Marketing Statistical Analysis with NumPy

A Python/Jupyter Notebook project analyzing synthetic e-commerce customer behavior using NumPy, Pandas, Matplotlib, and Seaborn.

The analysis covers:

- User visit and browsing activity
- Purchase values and average tickets
- High-value customer segmentation
- Visitors who make no purchases
- Correlation between visits, browsing time, cart items, and purchase value
- Business conclusions and marketing recommendations

## Dataset

The notebook generates **500 synthetic users** using `np.random.seed(42)` for reproducible results. Each user contains:

- `Visits`: Monthly website visits
- `Time on Site`: Total browsing time in minutes
- `Cart Items`: Number of items added to the cart
- `Purchase Value`: Total purchase value in R$

## Main Findings

- Average visits: approximately **25.86** per month
- Average browsing time: approximately **32.78 minutes**
- Average cart size: approximately **7.20 items**
- Average purchase value: approximately **R$252.70**
- High-value customers recorded approximately **33.29 visits** and **37.11 minutes** on the website
- Cart items and purchase value have a correlation of **1.00**
- Time on site and purchase value have a correlation of approximately **0.59**

Correlation does not imply causation.

## Requirements

- Python 3.9 or later
## Requirements

- Python 3.9 or later
- `watermark`
- `numpy==2.3.2`
- `seaborn==0.13.2`
- `matplotlib==3.10.0`
- `pandas==2.3.1`
- Jupyter Notebook or JupyterLab
- Jupyter `watermark` extension

## Installation

Clone the repository:

```bash
git clone https://github.com/cesarmonteiro09/marketing-statistical-analysis-numpy.git
cd marketing-statistical-analysis-numpy
```

## Visualizations

### Purchase Value Distribution

![Purchase value distribution](images/purchase-distribution.png)

The histogram shows the distribution of purchase values, together with the mean and median.

### Correlation Matrix

![Correlation matrix](images/correlation-matrix.png)

The heatmap summarizes the linear relationships between visits, browsing time, cart items, and purchase value.
