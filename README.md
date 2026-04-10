# 🚕 Ride-Share Price Surge Analysis

**Author:** Rocelyn Young  
**Course:** CIV_ENV 374 – Data Science in Urban Systems  
**Project Type:** Data Analysis + Machine Learning + Fairness Evaluation  

---

## 📌 Overview

This project analyzes ride-hailing pricing patterns in Chicago to:

- Predict ride-share price surges using external factors (weather, time, location)
- Evaluate whether pricing differs across neighborhoods (fairness / equity)

The analysis uses **1M+ ride records** combined with **NOAA weather data** to model pricing behavior and investigate spatial disparities in cost.

---

## 🎯 Objectives

- Identify key factors influencing ride-share pricing  
- Build predictive models for price per mile (proxy for surge pricing)  
- Evaluate geographic disparities across Chicago neighborhoods  

---

## 📊 Dataset

### 🚗 Ride Data
- **Source:** Chicago Transportation Network Providers (TNP)  
- ~1,000,000 sampled trips (original dataset: 174M+)  
- Features include:
  - Trip duration, distance, cost  
  - Pickup & dropoff community areas (77 neighborhoods)  
  - Timestamp  

### 🌦️ Weather Data
- **Source:** NOAA (O’Hare station)  
- Features:
  - Temperature (TAVG, TMAX, TMIN)  
  - Precipitation, snowfall, wind speed  

### 🔗 Data Integration
- Merged by trip date  
- Added temporal + environmental context to each trip  

---

## 🧹 Data Preprocessing

**Key steps:**

- Removed rows with missing values in:
  - `trip_total`, `fare`, `tip`, `trip_seconds`  
- Removed invalid records (e.g., trips with cost = 0 but nonzero distance)  
- Converted timestamps → datetime  
- Treated community areas as categorical variables  

---

## 🛠 Feature Engineering

**Created:**

### Time-based:
- Hour of day  
- Day of week  
- Weekend indicator  
- Rush hour (7–9 AM, 4–7 PM)  
- Night indicator  
- Holiday indicator  

### Cost metrics:
- Cost per mile (target variable)  
- Cost per minute  

### External features:
- Weather (daily)  
- Traffic (hourly proxy)  

---

## 📈 Exploratory Data Analysis

### Key Findings:

- Most trips are short-distance urban rides (<50 miles)  
- Pricing is right-skewed (few expensive trips)  

**Strong relationships:**
- Distance ↑ → Cost ↑  
- Duration ↑ → Cost ↑  

**Demand concentrated in:**
- Near North Side  
- Loop  
- Tourist-heavy areas  

### 🌡️ Weather Insights:

- Temperature shows stronger relationship with pricing than snow/rain  
- Warmer weather → higher demand → higher prices  

---

## 🤖 Modeling

### Models Used

#### 1. Linear Regression
- Baseline model  
- Interpretable coefficients  

#### 2. Random Forest
- Captures nonlinear relationships  
- Higher predictive performance  

---

## 📊 Results

| Model              | R² Score     | Notes                         |
|------------------|-------------|------------------------------|
| Linear Regression | ~0.31       | Captures general trends       |
| Random Forest     | ~0.74–0.76  | Strong predictive performance |

### 🔑 Key Drivers of Price

- Trip distance (most important)  
- Trip duration  
- Location (community area)  
- Time of day (rush hour)  

Weather had smaller but noticeable effects  

---

## ⚖️ Fairness & Spatial Analysis

- Calculated average cost per mile per neighborhood  
- Found a price disparity of ~5.76 across Chicago community areas  

### Interpretation:
- Pricing varies significantly by location  
- Likely driven by:
  - Demand patterns  
  - Traffic conditions  

- Cannot conclusively determine systemic bias (requires more demographic data)  

---

## ⚠️ Limitations

- No direct data on:
  - Real-time demand  
  - Driver availability  
  - Surge multipliers  

- Neighborhood used as proxy for demographics  
- Linear model assumptions may not fully hold  
  

---

## 🚀 Future Work

- Incorporate demographic data (income, age, etc.)  
- Add real-time traffic congestion data  
- Improve fairness metrics beyond geographic grouping  
- Explore causal inference for pricing disparities  

---

## 🛠 Tech Stack

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib / Visualization tools  
