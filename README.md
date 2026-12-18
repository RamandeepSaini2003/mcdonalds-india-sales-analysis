# 🍔 McDonald's India Sales Analysis

**End-to-end data analytics project: cleaning messy sales data with Python, loading it into MySQL, and building an interactive Power BI dashboard.**

![Dashboard Preview](images/dashboard_preview.png)

---

## 📌 Project Overview

This project takes a raw, messy McDonald's India sales export (~50.9K rows) and turns it into clean, analysis-ready data and a business dashboard. It covers the full analyst workflow:

1. **Data Cleaning** – fix inconsistent text, formats, missing values and duplicates using Python (pandas)
2. **Data Storage** – load the cleaned data into a MySQL database using SQLAlchemy
3. **Data Visualization** – build an interactive Power BI dashboard to surface sales insights

## 📊 Dashboard Highlights

| KPI | Value |
|---|---|
| Total Sales | ₹14.50M |
| Total Orders | 50.32K |
| Average Order Value | ₹288.14 |
| Total Items Sold | 110.94K |

**Visuals included:**
- Sales trend over time (monthly)
- Sales by food type (Veg vs Non-Veg)
- Sales by city
- Sales by food category
- Sales by order channel (Delivery, Dine-in, Drive-thru, Takeaway)
- Sales by payment method (UPI, Cash, Card, Wallet, Credit Card, Debit Card)
- Slicers for **Month**, **Quarter** and **City**

## 🧹 Data Cleaning Summary

The notebook `Cleaning.ipynb` performs the following steps:

- **Removed** fully empty rows, duplicate records and "Training Outlet" test rows
- **Standardized text columns**: trimmed whitespace and fixed casing/spelling variants in
  `branch_name`, `city` (e.g. *Bombay → Mumbai*, *Bangalore → Bengaluru*), `product_name`, `category`, `veg_nonveg`, `payment_mode` (e.g. *GPay/Paytm/PhonePe → UPI*), `order_channel`, `customer_gender`, `day_of_week`, `branch_type`, `order_status`
- **Fixed data types**: converted dates, times and numeric columns (e.g. stripped `"Rs. "` from `net_amount_inr`)
- **Handled missing values** using business logic:
  - Group-based fill (e.g. category from product name, branch type from branch + city)
  - Mode fill for categorical fields (payment mode, gender)
  - Recalculated values from formulas (quantity, total amount, discount amount, GST amount)
- **Feature engineering**: created `overall_bill_inr = net_amount_inr − refund_amount_inr`
- **Reduced columns** from 45 raw columns to the 28 analysis-relevant columns, plus the derived `overall_bill_inr` (29 total)

## 🗂️ Repository Structure

```
mcdonalds-india-sales-analysis/
│
├── data/
│   ├── mcdonalds_india_sales_messy.csv     # Raw data
│   └── Cleaned_McDonalds_Data.csv          # Cleaned data
│
├── images/
│   └── dashboard_preview.png               # Dashboard screenshot
│
├── Cleaning.ipynb                          # Data cleaning in Python
├── Data_Importing_In_SQL.ipynb             # Load cleaned data into MySQL
├── McDonalds_Sales_Dashboard.pbix          # Power BI dashboard
├── requirements.txt
└── README.md
```

## 🛠️ Tools & Technologies

- **Python** – pandas
- **Jupyter Notebook**
- **MySQL** – via SQLAlchemy + PyMySQL
- **Power BI Desktop** – dashboard and DAX measures

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/RamandeepSaini2003/mcdonalds-india-sales-analysis.git
cd mcdonalds-india-sales-analysis
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the cleaning notebook
Open `Cleaning.ipynb` in Jupyter and run all cells. It reads the raw CSV from the `data/` folder and saves `Cleaned_McDonalds_Data.csv` back into it.

### 4. (Optional) Load the data into MySQL
1. Create a database named `mcdonalds` in MySQL:
   ```sql
   CREATE DATABASE mcdonalds;
   ```
2. Open `Data_Importing_In_SQL.ipynb` and replace the `username` and `password` placeholders with your own MySQL credentials.
3. Run all cells. The data is loaded into the table `mcdonalds_sales_data`.

### 5. Explore the dashboard
Open `McDonalds_Sales_Dashboard.pbix` in **Power BI Desktop** (Windows). If the data source path is broken, go to *Transform data → Data source settings* and point it to `data/Cleaned_McDonalds_Data.csv`.

## 📁 Dataset

The dataset (`mcdonalds_india_sales_messy.csv`) contains order-level sales records across Indian cities and branches, with details on products, categories, payment modes, order channels, discounts, GST, add-ons and order status.

## 👤 Author

**Ramandeep Saini**
- GitHub: https://github.com/RamandeepSaini2003

## ⚠️ Disclaimer

This project is for learning and portfolio purposes only. It is not affiliated with or endorsed by McDonald's.
