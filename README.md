# ⚡ Predicting Hourly Building Electricity Use

**ISE-291 Introduction to Data Science · Term 261 · Team: The Triple Phase**

## 📌 Overview
This project predicts the hourly electricity consumption (kWh) of buildings using weather and time features. We compare three linear regression models: **OLS**, **Ridge**, and **LASSO**.

## 📊 Dataset
- File: `electricity.csv` (from the Building Data Genome 2 project)
- Size: 43,680 hourly records × 21 columns
- Features: weather (temperature, humidity, etc.) and time (hour, day, month)

## 🔧 Workflow
1. Data understanding and cleaning (missing values, outliers, types)
2. Exploratory data analysis (histograms, heatmaps, pairplots, daily profiles)
3. Feature engineering and scaling
4. Model training: OLS, Ridge, LASSO
5. Evaluation on a held-out test set

## 🏆 Results
| Metric | Value |
|---|---|
| Test RMSE | **12.71 kWh** |
| Test R² | **0.9935** |

## ▶️ How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook ISE291_Final_Report.ipynb
```

## 📁 Files
| `Presentation.pdf` | Project presentation slides |
| File | Description |
|---|---|
| `ISE291_Final_Report.ipynb` | Full analysis notebook |
| `electricity.csv` | Dataset |

## 👥 Team
-  Abdullah Alanazi
-  Fahad Al-Duwairah
- Naser Alsalman
