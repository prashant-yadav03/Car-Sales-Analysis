# 🚗 Car Sales Analysis using Python  

## 📌 Project Overview  
This project focuses on analyzing a real-world **used car sales dataset** to gain business insights, identify trends, and perform exploratory data analysis (EDA). Using **Python (Pandas, Matplotlib, Seaborn)**, the project covers **data ingestion, cleaning, wrangling, querying, and visualization**.  

The dataset includes details such as **price, brand, year, condition, mileage, fuel type, and location**, making it suitable for market analysis, price prediction, and consumer behavior insights.  

---

## 🎯 Objectives  
- **Data analysis using Pandas and Numpy**.  
- Perform **data wrangling**: loading, cleaning, filtering, grouping, and summarizing.  
- Extract **meaningful business insights** from car sales data.  
- Visualize trends for better understanding and storytelling.  

---

## 🛠️ Tools & Libraries  
- **Pandas** – Data handling & wrangling  
- **Matplotlib & Seaborn** – Visualization  
- **NumPy** – Numerical operations  
- **Jupyter Notebook / VS Code** – Development environment  

---

## 📂 Project Structure 
📁 Car-Sales-Analysis

│── 📄 car_prices.csv         # Dataset  
│── 📄 Car_Sales_Analysis.ipynb # Main Jupyter notebook with code & analysis  
│── 📄 README.md              # Project documentation  

---

## 📊 Key Analysis & Tasks  

### 🔹 Data Ingestion & Cleaning  
- Loaded dataset (`car_prices.csv`)  
- Checked shape, datatypes, and missing values  
- Handled null values, duplicates, and anomalies  

### 🔹 Data Exploration (Queries)  
- Average, min, and max car price  
- Unique brands, models, and colors  
- Top 5 most frequently sold models  
- Average selling price by brand and year  
- State-wise car sales & price patterns  
- Created new feature: **Car Age (2025 - Model Year)**  

### 🔹 Data Visualization & Insights  
- Correlation heatmap of numerical features  
- Selling price trends by **year** (bar/scatter)  
- Relationship between **odometer & price**  
- State-wise distribution of car sales (top 3 states identified)  
- Average selling price by **condition score ranges**  
- Box plots for price distribution by **car color** (with outlier handling)  

---

## 📈 Sample Visualizations  
- 📊 **Correlation Heatmap** – To identify relationships between features
<img width="714" height="576" alt="image" src="https://github.com/user-attachments/assets/8f406e82-71ca-4deb-a55a-ef539afc0646" />


- 📉 **Price vs Odometer Scatterplot** – Trend analysis
<img width="766" height="724" alt="image" src="https://github.com/user-attachments/assets/dd1b38fc-75b6-42e9-8323-e6bd775aa884" />


- 📦 **Boxplots by Car Color** – Price distribution & outlier detection
<img width="883" height="706" alt="image" src="https://github.com/user-attachments/assets/d9ab9bcd-bd9e-476d-9c01-4bd3840680a4" />


- 📍 **State-wise Bar Graph** – Top selling states  
<img width="943" height="531" alt="image" src="https://github.com/user-attachments/assets/562be0e2-de9e-402e-adb7-6ff796e1d152" />

---

## 💡 Insights Gained  
- Cars in **better condition & lower mileage** command higher selling prices.  
- Certain **brands and colors** retain higher market value.  
- **Newer cars (after 2013)** in specific states consistently sell at higher prices.  
- Identified **value-for-money makes** with excellent condition but lower average prices.  

---


