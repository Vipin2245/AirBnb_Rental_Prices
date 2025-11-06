# 🏠 AirBnB Rental Prices Prediction
*An end-to-end data science project to predict Airbnb rental prices based on listing features.*

---

## 📌 Project Overview
This project aims to predict Airbnb rental prices using a comprehensive machine learning pipeline. It includes **data preprocessing**, **visualization**, **feature engineering**, **model building**, and **evaluation**.  
The goal is to identify key factors that influence the price of Airbnb listings and create a model that can estimate rental prices accurately.

---

## 💡 Key Objectives
- Perform detailed **exploratory data analysis (EDA)** to understand patterns and relationships.
- Build multiple **machine learning models** to predict prices.
- Identify **important features** affecting price.
- Present actionable **insights** for hosts and travelers.

---

## 🧠 Skills & Tools Used
- **Languages:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **Techniques:** Data cleaning, encoding, feature engineering, model comparison, visualization  
- **IDE:** Jupyter Notebook  

---

## 📂 Dataset
- Dataset: `dataSP23.csv`  
- Key Columns:  
  - `neighbourhood`  
  - `room_type`  
  - `accommodates`  
  - `minimum_nights`  
  - `number_of_reviews`  
  - `availability_365`  
  - `price` (Target Variable)

---

## 🔧 Project Workflow

### 1️⃣ Data Preprocessing
- Handled missing values  
- Encoded categorical variables  
- Scaled numerical features  
- Created new features (like total amenities count)

### 2️⃣ Exploratory Data Analysis (EDA)
- Visualized price distributions  
- Compared average price across room types and neighborhoods  
- Correlation heatmap to find key influencers  
- Outlier detection and removal

### 3️⃣ Feature Engineering
- Created `amenities_count` and other derived variables  
- Transformed skewed columns  
- Removed redundant or highly correlated columns

### 4️⃣ Model Building
Trained and compared:
- Linear Regression  
- Random Forest Regressor  
- Gradient Boosting Regressor  
- XGBoost (if applicable)

### 5️⃣ Model Evaluation
- Metrics used: **R²**, **RMSE**, **MAE**  
- Visualized predicted vs. actual prices  
- Identified top features using model feature importances

---

## 📊 Key Insights
- Room type and location are the most significant factors affecting price.  
- Superhost status and number of reviews have a positive impact on price.  
- Listings with shorter minimum stay tend to attract higher average prices.  
- Best performing model achieved **R² ≈ 0.85** and **RMSE ≈ 12.4** (update with your actual results).

---

