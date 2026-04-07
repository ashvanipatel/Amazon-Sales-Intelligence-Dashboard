# 📊 Amazon Sales Dashboard (Power BI)
## 🌐 Live Demo  
[Click here to view the project](https://app.powerbi.com/view?r=eyJrIjoiNWRmYzMwOGYtNzJhZi00YTljLWE1Y2ItMTUwZDFiZWUzYjE4IiwidCI6ImUxNGU3M2ViLTUyNTEtNDM4OC04ZDY3LThmOWYyZTJkNWE0NiIsImMiOjEwfQ%3D%3D)



This project is an end-to-end **Amazon E-Commerce Sales Analysis Dashboard** built using **Power BI**, based on thousands of order records from the *Amazon Sale Report* dataset.  
The dashboard visually represents business KPIs, sales patterns, geographic performance, and operational insights for decision-making.

<img width="966" height="498" alt="Screenshot 2025-12-05 160855" src="https://github.com/user-attachments/assets/f4bd76db-52bd-4fe7-b959-8e2f60e1088a" />



---

## 📦 Dataset Overview (Amazon Sale Report)

The dataset contains detailed information about Amazon orders, including:

### **🔹 Order Details**
- Order ID  
- Date  
- Status (Delivered, Shipped, Returned, Cancelled)  
- Sales Channel  
- Fulfilled By (Amazon or Merchant)  

### **🔹 Product Details**
- Style  
- SKU  
- Size  
- ASIN  
- Category  

### **🔹 Customer & Geography**
- Ship City  
- Ship State  
- Ship Postal Code  
- Ship Country  

### **🔹 Transaction Information**
- Qty (Quantity Ordered)  
- Amount (Revenue)  
- Currency (INR)  
- Shipping Service Level  
- Promotion IDs  

This rich dataset helps analyze sales, fulfillment efficiency, and customer location-based performance.

---

## 🚀 Project Objectives

- Analyze overall Amazon sales performance  
- Identify top-performing states and cities  
- Visualize trends in daily, monthly, and quarterly sales  
- Track how many orders were delivered, returned, or cancelled  
- Compare demand across regions using treemaps and bar charts  
- Help businesses understand customer behavior and revenue patterns  

---

## 🧮 Key Business KPIs

The dashboard highlights the most important business metrics:

| KPI | Description |
|-----|-------------|
| **Current Month Sales** | ₹23.43M |
| **Sales in Selected Period** | ₹3.22M |
| **Total Quantity Sold** | 4814 units |
| **Orders Delivered** | 1195 orders |

These KPIs give a quick snapshot of performance.

---

## 📊 Dashboard Features & Visual Insights

### **1️⃣ City-wise Sales (Bar Chart)**
Shows the highest revenue-generating ship-cities:
- Bengaluru  
- Hyderabad  
- New Delhi  
- Chennai  
- Others  

### **2️⃣ Order Status Distribution (Donut Chart)**
Breakdown of:
- Delivered Orders  
- Shipped Orders  
- Returned Orders  
- Cancelled Orders  

Useful for evaluating operational performance.

---

### **3️⃣ Top 10 States by Orders (Treemap)**  
Highlights states with maximum order volume:
- Maharashtra  
- Tamil Nadu  
- Telangana  
- Uttar Pradesh  
- Karnataka  
- Delhi  
- Kerala  
- West Bengal  

---

### **4️⃣ Time-Series Analysis (Line Charts)**

Two separate charts show trends from **April 2022 – June 2022**:

- **Daily Quantity Sold**
- **Daily Sales Amount**

Includes filters for:
- Day  
- Month  
- Year  

---

## 🛠 Tools & Technologies Used

- **Power BI Desktop**
- **Power Query** for data cleaning & transformations
- **DAX (Data Analysis Expressions)** for KPI calculations
- **Data Modeling** for relationships
- **CSV Data Source** (Amazon Sale Report)
- **Visualization Techniques** (bar, treemap, donut, line charts)

---

## 🔧 Data Processing Steps

### **✔ Data Cleaning**
- Removed null values  
- Corrected inconsistent date formats  
- Standardized product size & category fields  
- Fixed blank ship-city/ship-state entries  

### **✔ Data Modeling**
- Created star schema  
- Fact table: *Orders*  
- Dimension tables: *City, State, Date, Product*

### **✔ DAX Measures**
Some example DAX measures used:

- **Total Sales**
- **Total Quantity**
- **Delivered Orders**
- **Sales Selected Period**
- **Monthly Sales Trend**
- **Order Status Count**

---

## 📂 Project Files Included

| File | Description |
|------|-------------|
| `Amazon Sales Dashboard.pbix` | The complete Power BI dashboard |
| `Amazon Sale Report.csv` | The raw dataset used for analysis |
| `README.md` | Project documentation |

---

## 📝 How to Use the Dashboard

1. Download the `.pbix` file  
2. Open it in **Power BI Desktop**  
3. Load or refresh the dataset  
4. Use slicers (Date, Order Status, Region) to explore sales insights  

---

## 💡 Key Insights from the Dashboard

- Bengaluru and Hyderabad are major sales hubs  
- Maharashtra is the top-performing state  
- Significant difference between delivered vs returned orders  
- Sales peak between April–June 2022  
- Clear patterns in city-level customer activity  

---

## ⭐ Conclusion

This project demonstrates:

- Strong **Power BI skills**  
- Proficiency in **data modeling, DAX, and visual analytics**  
- Ability to convert raw datasets into meaningful business insights  
- Expertise in **dashboard design** and storytelling with data  

It is an excellent example of real-world analytics applied to e-commerce data.

---

## 📫 Contact

Feel free to reach out for improvements, collaboration, or dashboard enhancements!

