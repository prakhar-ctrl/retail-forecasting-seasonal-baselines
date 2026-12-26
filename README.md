# When Do Machine Learning Models Beat Seasonal Baselines?
### Evidence from Two Retail Datasets

This repository contains the experimental notebook and supporting resources for a research study comparing machine learning models with traditional seasonal forecasting methods on two retail datasets.

## Research Objective

To investigate whether machine learning models consistently outperform traditional seasonal forecasting baselines and how their performance varies across retail datasets.

## Datasets

### 1. Walmart Store Sales Dataset

Historical weekly sales data from Walmart stores.

- [Download Walmart Dataset – Kaggle](https://www.kaggle.com/competitions/walmart-recruiting-store-sales-forecasting/data)

### 2. Corporación Favorita Grocery Sales Dataset

Historical grocery sales data from Corporación Favorita, Ecuador.

- [Download Favorita Dataset – Kaggle](https://www.kaggle.com/competitions/favorita-grocery-sales-forecasting/data)

**Note:** Dataset files are not included in this repository. Users must download them from Kaggle and comply with the respective competition terms.

## Models and Methods

- Seasonal Naive
- Adjusted Seasonal Naive
- Seasonal Exponential Smoothing
- SARIMA
- Decision Tree
- Random Forest
- XGBoost
- LightGBM
- Ensemble Models

## Evaluation Metrics and Statistical Analysis

- Weighted Mean Absolute Percentage Error (WMAPE)
- Rolling-origin evaluation
- Diebold-Mariano tests
- Holm multiple-comparison correction
- Moving-block bootstrap
- SHAP explainability analysis

## Repository Structure

```text
retail-forecasting-seasonal-baselines/
│
├── retail_forecasting_experiments.ipynb
├── README.md
├── requirements.txt
└── results/
```

## Main Findings

The experiments indicate that machine learning does not universally outperform seasonal forecasting baselines.

- On Walmart, adjusted seasonal naive and seasonal exponential smoothing achieved competitive performance.
- On Favorita, machine learning models achieved better forecasting performance than the evaluated seasonal baselines.
- Cross-dataset training improved some results but did not establish universal superiority over retailer-specific training.

## Reproducibility

1. Clone or download this repository.
2. Install dependencies listed in `requirements.txt`.
3. Download both datasets using the links above.
4. Configure the dataset paths in the notebook.
5. Execute the notebook cells in sequence.

## Author

**Prakhar Nautiyal**

Department of Computer Science and Engineering (AI & ML)  
Chandigarh University, Punjab, India.

## License

This repository is intended for academic and research purposes. Dataset ownership and licensing remain with their respective providers.
