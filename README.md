# 📱 Mobile Sales Dashboard — Power BI

An interactive Power BI dashboard built on a mobile phone sales dataset (2021–2024), covering brand-wise performance, revenue trends, customer demographics, ratings, and payment behavior.

![Sales](https://img.shields.io/badge/Power%20BI-Dashboard-yellow) ![Data](https://img.shields.io/badge/Rows-3835-blue) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📊 Overview

This project analyzes ~3,800 mobile phone sales transactions to uncover sales trends, top-performing brands and models, customer preferences, and regional demand across Indian cities. The dashboard is built in Power BI and backed by an Excel source dataset.

## 📁 Repository Contents

| File | Description |
|---|---|
| `Dashboard.pbix` | Power BI report file containing the full interactive dashboard |
| `Mobile_Sales_Data.xlsx` | Source dataset used to build the report |
| `/images` | Icons used in the dashboard visuals (sales, transactions, average, filter, quantity, phone) |

## 🗂️ Dataset

The dataset (`Mobile_Sales_Data.xlsx`) contains **3,835 transactions** with the following fields:

- `Transaction ID`, `Day`, `Month`, `Year`, `Day Name`
- `Brand`, `Mobile Model`
- `Units Sold`, `Price Per Unit`
- `Customer Name`, `Customer Age`, `City`
- `Payment Method`, `Customer Ratings`

**Key attributes:**
- **Brands covered:** Samsung, Apple, Vivo, Xiaomi, OnePlus
- **Mobile models:** 15 unique models
- **Cities:** 19 cities across India
- **Payment methods:** UPI, Credit Card, Debit Card, Cash
- **Time period:** 2021 – 2024

## 📈 Dashboard Features

The report includes a single interactive **DashBoard** page with:

- **KPI Cards** – quick-glance totals (e.g. total sales, transactions, average metrics)
- **Map Visual** – geographic distribution of sales across cities
- **Line Chart** – sales trend over time
- **Clustered Column Chart** – Total Sales by Mobile Model
- **Pie Chart** – brand-wise sales split
- **Funnel Chart** – Customer Ratings distribution
- **Area Chart** – sales pattern visualization
- **Detail Table** – transaction-level breakdown
- **Slicers** – filter by Brand, City, Payment Method, and Date
- Custom icons for Sales, Transactions, Average, Quantity, and Filters

## 🛠️ Tools Used

- **Power BI Desktop** – data modeling, DAX measures, and dashboard design
- **Microsoft Excel** – source data storage

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. If prompted, update the data source path to point to `Mobile_Sales_Data.xlsx` on your local machine.
4. Explore the dashboard using the slicers and cross-filtering visuals.

## 📌 Key Insights (example use cases)

- Identify best-selling mobile brands and models
- Track sales trends across months/years
- Compare customer ratings across brands
- Understand preferred payment methods by region
- Spot high-performing cities for targeted marketing

## 📄 License

This project is open for educational and portfolio use. Feel free to fork and adapt.

---

*Built with Power BI as part of a data analytics practice project.*
