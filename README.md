# Sales Forecasting with Neural Networks

This project implements a deep learning model for time series forecasting of total sales using advanced feature engineering and neural networks. The system processes raw transactional data, builds meaningful temporal features, and predicts future sales performance.

## 🚀 Features

- End-to-end data pipeline (data loading, processing, training, evaluation)
- Time series forecasting using neural networks
- Advanced feature engineering (lags, moving averages, seasonality)
- Model evaluation with multiple metrics (MAE, RMSE, R², MAPE)
- Future sales prediction
- Model export with metadata and reusable components

## 🛠️ Technologies Used

- Python
- Pandas, NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib, Seaborn


1. Clone the repository:

```bash
git clone https://github.com/TU_USUARIO/sales-forecasting-neural-network.git
cd sales-forecasting-neural-network
```

2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

3. Add your dataset:

Place your CSV or ZIP files inside:

```
/data/
```

Files should follow naming pattern:
```
sales_detail_*.csv
```
or
```
sales_detail_*.zip
```

## ▶️ Usage

Run the script:

```bash
python 1totalsalesprediction.py
```

The pipeline will:

1. Load and merge data files
2. Aggregate data into monthly sales
3. Create temporal and statistical features
4. Train a neural network model
5. Evaluate model performance
6. Predict future sales

## 📊 Model Details

### Input Features

- Temporal features (Month, Quarter, cyclic encoding)
- Lag features (previous sales)
- Moving averages (3, 6 months)
- Business metrics (customers, orders, products, discounts)

### Model Architecture

- Fully connected neural network
- Batch normalization and dropout
- Early stopping and learning rate reduction
- Optimized for regression tasks

## 📈 Evaluation Metrics

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score
- MAPE (Mean Absolute Percentage Error)

