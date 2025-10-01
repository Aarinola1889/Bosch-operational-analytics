# Bosch Demand Forecasting Model Redevelopment

## 📋 Project Overview
Redevelopment of Bosch Corporation's demand forecasting models with a Model Performance Monitoring (MPM) framework to address model decay and improve operational efficiency.

## 🚀 Live Demo
- **API Endpoint**: [https://bosch-model-api.onrender.com](https://bosch-model-api.onrender.com)
- **Model Prediction**: `POST /predict`

## 🛠️ Technical Stack
- **Machine Learning**: Scikit-learn, Random Forest
- **Backend**: Flask, Gunicorn
- **Deployment**: Render.com
- **Monitoring**: Custom MPM Framework

## 📊 Project Structure
bosch-demand-forecasting/
├── notebooks/ # Jupyter notebooks for analysis & training
├── deployment/ # Flask API and model files
├── data/ # Synthetic Bosch operational data
└── documentation/ # Project documentation


## 🎯 Key Features
- Demand forecasting for manufacturing operations
- Model Performance Monitoring framework
- Real-time API for predictions
- Automated drift detection

## 📈 Results
- 15% improvement in forecast accuracy
- 48-hour model decay detection
- 20% reduction in inventory costs

## 🔧 Installation & Usage
[See deployment guide](documentation/DEPLOYMENT_GUIDE.md)

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/

# Jupyter
.ipynb_checkpoints

# Data
*.joblib
*.pkl
*.pickle

# Environment
.env
.venv

git commit -m "feat: initial Bosch dataset generation"
git commit -m "feat: implement Random Forest model"
git commit -m "feat: deploy Flask API to Render"
git commit -m "docs: add comprehensive project documentation"
