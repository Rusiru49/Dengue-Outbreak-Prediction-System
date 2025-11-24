 Sri Lanka Dengue Outbreak Prediction System

## Project Structure

```
dengue-outbreak-prediction/
│
├── data/
│   ├── raw/                      # Raw data files
│   │   ├── dengue_cases.csv
│   │   ├── weather_data.csv
│   │   └── district_info.csv
│   ├── processed/                # Processed data
│   │   └── processed_data.csv
│   └── models/                   # Saved models
│       └── lstm_model.h5
│
├── src/
│   ├── __init__.py
│   ├── data_collection.py       # Data gathering scripts
│   ├── preprocessing.py         # Data cleaning & feature engineering
│   ├── model.py                 # LSTM model definition
│   ├── train.py                 # Training pipeline
│   ├── predict.py               # Prediction functions
│   └── utils.py                 # Helper functions
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_training.ipynb
│
├── dashboard/
│   ├── app.py                   # Streamlit/Dash dashboard
│   ├── components.py            # Dashboard components
│   └── assets/                  # CSS, images, etc.
│
├── tests/
│   ├── test_preprocessing.py
│   └── test_model.py
│
├── config/
│   └── config.yaml              # Configuration settings
│
├── requirements.txt
├── setup.py
├── README.md
└── .gitignore
```

## Quick Start

### 1. Installation
```bash
# Clone repository
git clone https://github.com/yourusername/dengue-prediction.git
cd dengue-prediction

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Data Preparation
```bash
# Place your data files in data/raw/
python src/data_collection.py
python src/preprocessing.py
```

### 3. Train Model
```bash
python src/train.py
```

### 4. Run Dashboard
```bash
streamlit run dashboard/app.py
```

## Data Sources

1. **Dengue Cases**: Ministry of Health Sri Lanka / Epidemiology Unit
2. **Weather Data**: Department of Meteorology Sri Lanka
3. **District Information**: Geographic data for 25 districts

## Features

- ✅ Multi-district time series forecasting
- ✅ Weather-based predictive features (rainfall, temperature, humidity)
- ✅ LSTM deep learning model
- ✅ Risk level classification (Low/Medium/High/Critical)
- ✅ Interactive geospatial heatmap
- ✅ 4-week ahead predictions
- ✅ Model performance metrics
- ✅ Alert system for health authorities

## Model Architecture

- **Input**: 12 weeks historical data (dengue cases + weather features)
- **Architecture**: Bidirectional LSTM with dropout
- **Output**: 4 weeks ahead forecast
- **Loss**: MAE (Mean Absolute Error)
- **Metrics**: RMSE, MAPE, R²

## Tech Stack

- **ML/DL**: TensorFlow/Keras, scikit-learn
- **Data**: Pandas, NumPy
- **Visualization**: Plotly, Folium, Matplotlib
- **Dashboard**: Streamlit
- **Geospatial**: Geopandas
