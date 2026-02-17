#  Machine Learning Price Optimization & Demand Forecasting

##  Overview
This project builds a **machine-learning driven pricing engine** that predicts product demand and recommends optimal prices to maximize **revenue and profit**. Using real-world retail transaction data, the model captures nonlinear demand patterns and simulates pricing scenarios to support data-driven business decisions.

---

##  Business Objective
- Forecast product demand using machine learning  
- Estimate price elasticity and demand sensitivity  
- Identify **revenue-optimal and profit-optimal prices**  
- Quantify business impact using backtesting  
- Provide safe pricing range for real-world deployment  

---

##  Dataset
**Online Retail Dataset (UK E-commerce transactions)**  

- ~500k transactions  
- Time-series retail purchase behavior  
- Features engineered:
  - Price  
  - Month / Weekday  
  - Trend  
  - Lag demand  
  - Rolling averages  

---

##  Methodology

### 1. Data Processing
- Removed cancellations and invalid records  
- Aggregated daily → monthly demand  
- Built time-series features (lag, rolling mean, trend)  

### 2. Demand Modeling
Model: **Random Forest Regressor**

Why Random Forest:
- Captures nonlinear demand-price relationship  
- Handles noise & seasonality well  
- Robust and interpretable for business use  

---

##  Model Performance

| Metric | Value |
|--------|-------|
| R² | **0.40** |
| RMSE | **97.9** |
| Price Elasticity | **-9.33 (Elastic Demand)** |

---

##  Key Results

### Revenue-Optimal Pricing
- **Optimal Price:** 2.85  
- **Expected Demand:** 212.07  
- **Max Revenue:** 603.52  

### Profit-Optimal Pricing
- **Optimal Price (Profit):** 2.84  
- **Max Profit:** 147.17  

### Safe Pricing Range
**2.77 → 2.84**

---

##  Backtesting Performance

| Metric | Result |
|--------|--------|
| Average Revenue Lift | **+18.9%** |
| Average Profit Lift | **+18.7%** |
| Total Cumulative Revenue Gain | **+9027** |

The ML pricing model consistently outperformed historical pricing decisions.

---

##  Feature Importance (Demand Drivers)

1. **UnitPrice (strongest driver)**  
2. Trend  
3. Weekday  
4. Month  
5. Lag demand / rolling averages  

Price is the dominant factor affecting demand.

---

##  Business Interpretation
- Demand is **highly price-elastic** → small price changes strongly affect sales  
- Slight price reduction improves both **revenue and profit**  
- Model enables **dynamic pricing strategy**  
- Suitable for:
  - Retail pricing  
  - E-commerce optimization  
  - Revenue management  
  - AI pricing engines  

---

##  Real-World Impact
This system simulates how companies like **Amazon, Walmart, and airlines** optimize pricing using machine learning and demand modeling.

---

##  Technologies Used
- Python  
- Pandas / NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  
- Time-Series Feature Engineering  
- Machine Learning (Random Forest)  

---

## Repository Structure

```
Price-Optimization-ML/
│
├── pricing_model.ipynb          # Main notebook: demand modeling + price optimization
│
├── results2/                    # Final outputs (Project 2)
│   ├── final_business_summary.csv
│   ├── monthly_pricing_backtest.csv
│   ├── feature_importance.csv
│   ├── cumulative_revenue_gain.png
│   └── monthly_revenue_lift.png
│
├── data/                        # (Optional) cleaned/processed data if included
│
└── README.md                    # Project documentation
```


---

##  Future Improvements
- Add promotions & holiday effects  
- Use Gradient Boosting / XGBoost  
- Multi-product pricing optimization  
- Real-time pricing API  
- Include inventory & competitor pricing  

---

##  Author
**Himalai Appikatla**  
MSc Quantitative Economics & Econometrics  
Machine Learning • Time Series • Pricing Analytics  

GitHub: https://github.com/Himalai  

---

##  Resume-Ready Project Description

Machine learning-based dynamic pricing system using Random Forest to forecast demand and optimize product pricing. Built a revenue and profit maximization engine with price elasticity estimation, walk-forward backtesting, and pricing simulations. Achieved **~19% average revenue and profit improvement** and identified optimal pricing range using real retail transaction data.
