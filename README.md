# StockRec

Stock Market Recommendation System

# 📈 Stock Market Recommendation System

## 📌 Overview

The **Stock Market Recommendation System** is a machine learning–based application that analyzes historical stock market data and generates **Buy / Sell / Hold** recommendations.

The goal of this project is to assist users in making informed trading decisions by leveraging data-driven insights.

---

## 🎯 Objectives

- Analyze historical stock price data
- Compare multiple machine learning models
- Predict actionable stock recommendations (Buy / Sell /Hold)
- Provide a simple and understandable decision-support system

---

## 🧠 Machine Learning Models Used

The following models were evaluated:

- Linear Regression
- Random Forest
- XGBoost

After comparison, **XGBoost** was selected as the best-performing model, achieving approximately **81% accuracy** in stock recommendation predictions.

---

## ⚙️ Features

- Historical stock data analysis
- Machine learning-based prediction
- Buy / Sell / Hold recommendation output
- Pre-trained models for multiple stocks
- News sentiment analysis support
- Easy-to-run Python application

---

## 🛠️ Tools & Technologies Used

- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost
- **Development Environment:** Jupyter Notebook, Python Scripts
- **Data Storage:** CSV files
- **Operating System:** Windows / Linux

---

## 📂 Project Structure

```text
StockRec/
│
├── app.py
├── main.py
├── news_sentiment.py
├── requirements.txt
│
├── models/
│   ├── *_model.pkl
│   └── *_scaler.pkl
│
├── stock_data/
│   ├── *.csv
│   └── Untitled.ipynb
│
└── frontend.html
🚀 How to Run the Project
Clone the repository:
git clone https://github.com/Umeshahnn/StockRecommendation.git
Navigate to the project directory:
cd StockRecommendation
Install the required dependencies:
pip install -r requirements.txt
Run the application:
python main.py
📊 Dataset
Historical stock price data collected in CSV format.
Includes multiple stocks from the Indian stock market.
Data used for training, testing, and prediction.
📈 Results
XGBoost model achieved approximately 81% accuracy.
Outperformed Linear Regression and Random Forest.
Generated consistent Buy / Sell / Hold recommendations.
🔮 Future Enhancements
Real-time stock price integration
Interactive web interface
Advanced news sentiment analysis using APIs
Risk analysis and portfolio recommendations
Improved accuracy using deep learning models
👨‍💻 Author

Umesha H N

Computer Science & Engineering Student | Machine Learning Enthusiast | Aspiring Software Engineer

📄 Disclaimer

This project is developed for educational and research purposes only. The generated predictions should not be considered financial advice. Always conduct your own research before making investment decisions.

