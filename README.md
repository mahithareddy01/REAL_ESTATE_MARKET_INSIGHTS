# 🏠 Real Estate Market Insights

## Overview
Analysis of Bengaluru real estate data to explore housing trends, pricing, correlations, and top locations.  
Covers **data cleaning, missing values, outlier handling, univariate & bivariate analysis, and visualizations**.

---

## 1️⃣ Data Loading & Inspection
- Imported `pandas`, `numpy`, `seaborn`, `matplotlib`.  
- Loaded dataset: `Bengaluru_House_Data.csv`.  
- Previewed first & last rows using `df.head()` and `df.tail()`.  
- Checked dataset shape: `(13320, 9)`.  
- Examined data types and info with `df.info()`.

---

## 2️⃣ Missing Values & Cleaning
- Missing values identified:
  - `society` (5502), `balcony` (609), `bath` (73), `size` (16), `location` (1).  
- Dropped `society` and `availability` columns.  
- Imputed missing values:
  - `size` → mode  
  - `bath` & `balcony` → mean  
  - `location` → dropped row with missing value  
- Converted `total_sqft` ranges to numeric averages.  
- Removed duplicates and reset index.

---

## 3️⃣ Exploratory Analysis

### 🔹 Univariate Analysis
- Price distribution with histogram + KDE.  
- Bathrooms distribution vs price using boxplots.  
- Top 10 most expensive locations identified with average price.

### 🔹 Bivariate Analysis
- Scatter plot: `total_sqft` vs `price` → moderate positive correlation (0.57).  
- Correlation heatmap for numeric columns: `total_sqft`, `bath`, `balcony`, `price`.  

---

## 4️⃣ Insights
- Larger houses generally cost more, but size alone doesn't guarantee higher price.  
- Top 10 locations by average price include **Cubbon Road, Ashok Nagar, Defence Colony**.  
- Moderate correlation between `total_sqft` and `price` → other factors also influence pricing.

---

## 5️⃣ Output
- Cleaned dataset saved as:  
  `Bengaluru_House_Data_Cleaned.csv`  
- Dataset now has **no missing values** and is ready for modeling or further analysis.

---

## 📊 Visualizations
- Price distribution histogram + KDE  
- Scatter plot: Area vs Price  
- Boxplot: Bathrooms vs Price  
- Correlation heatmap for numeric features  

---

## 💡 Tools & Libraries
- Python 3.x  
- pandas, numpy, seaborn, matplotlib
