# Shinchan-dashboard-bi
🧸 Shinchan Toy Shop Power BI Dashboard
📌 Project Overview

This project presents a comprehensive sales and performance dashboard for the Shinchan Toy Shop, a retail business selling toys inspired by characters from the Shinchan cartoon universe.

The goal of this dashboard is to help business stakeholders analyze sales trends, track profits, identify top-performing products and customers, and make data-driven decisions.

🎯 Business Objectives

Understand monthly sales trends across stores and regions

Identify top-performing products and characters

Analyze store and regional performance

Find top 5 customers based on total purchases

Examine payment mode preferences

Study the impact of discounts on profits

Improve decision-making using clear, interactive visuals

🧠 Key Insights

📈 Total Sales Trend: Visualized monthly sales growth

🧸 Top Products: Identified most profitable and best-selling Shinchan-themed toys

🏬 Store Performance: Compared sales across Delhi, Maharashtra, Karnataka stores

👨‍👩‍👧‍👦 Top 5 Customers: Highlighted loyal customers contributing highest revenue

💳 Payment Analysis: Revealed most used payment methods (UPI, Card, Cash)

💰 Profitability: Evaluated discount impact on profit margins

🌍 Regional Insights: Segmented performance by North, West, and South India

📊 Dashboard Features

Interactive filters and slicers (City,Age Group,Category,store performance,payment mode)

Dynamic Cards for Total Profit,Total Transaction, Discount %

Line charts for monthly trends

Bar & Column charts for Top Products, Month by Month Sales, Highest selling product

Pie charts for Discount comparison

Line and stacked column chart for total sales and total quantity

Tables with detailed Top 5 customer,total sales,total profit

🧾 Dataset Details

Dataset Name: Shinchan_Toy_Shop_Data_1000_Realistic.xlsx
Rows: 1,000 Sales Records
Tables:

Sales_Data – Transaction-level data (Date, Product_ID, Net_Sales, Profit, etc.)

Product_Master – Product details (Product_Name, Character_Name, Unit Price)

Customer_Master – Customer info (Name, City, Region)

Store_Master – Store details (Store_Name, Region)

📷 Screenshots
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/overview.png">Overview</a>
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/shinchan.png">Shinchan</a>
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/action%20kamen.png">Action Kamen</a>
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/kantam%20robot.png">Kantam Robot</a>
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/shiro.png">Shiro</a>
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/nene.png">Nene</a>
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/buriburizaemon.png">Buriburizaemon</a>
<a href = "https://github.com/Kartik-456/Shinchan-dashboard-bi/blob/main/himawari.png">Himawari</a>

🧮 DAX Measures Used

Some of the main measures created:

shin gross = CALCULATE(SUM(Sales_Data[Gross_Sales]),Product_Master[Character_Name]="Shinchan")
shin qty = CALCULATE(SUM(Sales_Data[Quantity]),Product_Master[Character_Name]="Shinchan")
shin sales = CALCULATE(SUM(Sales_Data[Net_Sales]),Product_Master[Character_Name]="Shinchan")
shin txn = CALCULATE(COUNTROWS(Sales_Data),Product_Master[Character_Name]="Shinchan") **txn means Transaction**
Shinchan profit = CALCULATE(SUM(Sales_Data[Profit]),Product_Master[Character_Name]="Shinchan")
shin with/out diff = [shin gross] - [shin sales] **difference between gross and net sales**

**this measures are created for each charachter name**


