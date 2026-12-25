# Machine Learning Workbench (earlier version)

An educational Streamlit application for exploring tabular data and comparing supervised and unsupervised machine learning techniques.

## Features

- Load CSV, Excel and JSON datasets.
- Choose numerical features, handle missing values and apply scaling.
- Compare K-Means, Gaussian mixtures, hierarchical, spectral and density-based clustering.
- Explore 2D/3D visualizations, outliers and cluster metrics.
- Evaluate classification and regression models with cross-validation.

## Run locally

Python 3.10+ is recommended. Install dependencies in a virtual environment:

```bash
python -m pip install streamlit scikit-learn pandas numpy plotly scipy openpyxl
streamlit run Clusters.py
```

HDBSCAN is optional. This repository contains an earlier implementation; installation was not retested as part of this documentation update.

For the more developed, documented version, see **[SINCUP](https://github.com/FernielDannando/SINCUP)**.
