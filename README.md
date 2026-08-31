# real_estate_predictor
# 🏠 Real Estate Price Prediction System

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/real-estate-predictor/blob/main/real_estate_predictor.ipynb)

## 📊 Project Overview
Complete end-to-end machine learning project for predicting real estate prices using Random Forest with **97% R² accuracy**.

## 🎯 Key Features
- ✅ **Interactive Web Interface** - Beautiful UI for property input
- ✅ **Machine Learning Models** - Random Forest with 97% accuracy
- ✅ **REST API** - JSON endpoints for programmatic access
- ✅ **Feature Engineering** - 13 features for better predictions
- ✅ **Production Ready** - Flask application with error handling

## 📈 Model Performance
| Model | R² Score | RMSE | MAE |
|-------|----------|------|-----|
| Random Forest | **0.9701** | $31,275 | $17,200 |
| Linear Regression | 0.9627 | $34,926 | $26,092 |

## 🛠️ Tech Stack
- Python 3.x
- Flask (Web Framework)
- Scikit-learn (ML)
- Pandas, NumPy
- Google Colab

## 📁 Project Structure
real-estate-predictor/
├── real_estate_predictor.ipynb # Complete Google Colab Notebook
├── README.md # Project Documentation
└── requirements.txt # Dependencies


## 🚀 Quick Start

### Option 1: Run in Google Colab (Recommended)
1. Click the "Open In Colab" badge above
2. Run all cells (Runtime → Run all)
3. Click the link to open the web app

### Option 2: Run Locally
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/real-estate-predictor.git
cd real-estate-predictor

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook real_estate_predictor.ipynb
