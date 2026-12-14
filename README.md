# 📊 TNMT Revenue Dashboard | Power BI

> An interactive Power BI dashboard that turns raw sales data into clear answers: **how much we earn, where it comes from, who drives it, and which products win.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 🖼️ Dashboard Preview

![TNMT Revenue Dashboard](images/TNMT_DASHBOARD.png)

---

## 📌 Project Overview

TNMT is a company selling a range of home and lifestyle products across multiple U.S. states through a dedicated sales team. Leadership needs a single, easy-to-read view of business performance.

This project delivers a **one-page executive dashboard** that consolidates revenue, profit, product, sales-team, and geographic performance, with an interactive **Product Category slicer** so stakeholders can drill into any category in one click.

## 🎯 Business Objectives

- Track **overall revenue and profit** at a glance
- Identify **monthly revenue trends** and spot dips or growth periods
- Rank the **top-performing products** by revenue
- Recognize the **top-performing sales representatives**
- Understand **geographic revenue distribution** across states
- Enable **self-service filtering** by product category

---

## 📈 Key Metrics (KPIs)

| KPI | Value |
|---|---|
| 💰 **Total Revenue** | **$13.32M** |
| 📦 **Total Profit** | **$3.80M** |
| 📊 **Profit Margin** *(Profit ÷ Revenue)* | **≈ 28.5%** |
| 🛍️ **Total Number of Products** | **14** |
| 👥 **Total Number of Sales Team Members** | **28** |

---

## 🔍 Key Insights

| Area | Insight |
|---|---|
| **Monthly trend** | Revenue stays in a tight band of roughly **$2.55M–$2.75M per month**, with a dip in February, recovery in March, and a strong upswing at the end of the period. April revenue came in at about **$2.59M**. |
| **Top products** | **Vases (~$1.06M)** and **Ornaments (~$1.02M)** lead the top-ten ranking, and the rest of the top ten sit close behind at roughly $0.93M–$0.99M each. |
| **Sales team** | The top three performers are **Shawn Cook, Chris Armstrong (~$0.56M each)** and **Donald Reynolds (~$0.55M)**, a very tight race at the top. |
| **Geography** | **California** is the clear leader at roughly **$2.8M**, nearly double second-place **Texas (~$1.45M)**. Illinois, Florida, and New York complete the top five. |

> 💡 **Business takeaway:** Revenue is heavily concentrated in a few states, with California alone contributing roughly one-fifth of total revenue. This points to both a strength to protect and an opportunity to grow in lower-performing states.

---

## 🧩 Dashboard Components

1. **KPI Cards**: Total Revenue, Total Profit, Number of Products, Number of Sales Team Members
2. **Total Revenue by Month** (line chart): trend analysis with hover tooltips
3. **Top Ten Products by Revenue** (bar chart): best-selling products
4. **Top Three Performing Sales Team** (bar chart): leading sales representatives
5. **State by Revenue** (bar chart): revenue by state, enriched with median income and population data
6. **Product Category Slicer**: Accessories, Beddings, Collections, Decoratives, Drinkware, Electronics, Furniture, Kitchenery, and more

---

## 🛠️ Tools & Skills Demonstrated

| Skill | Application in this project |
|---|---|
| **Power BI Desktop** | Report design, visuals, interactivity |
| **Data Modeling** | Relating sales, product, sales-team, and state/demographic tables |
| **DAX** | Measures for revenue, profit, and ranking logic |
| **Power Query** | Data cleaning and transformation |
| **Data Visualization** | Choosing the right chart for each question |
| **Dashboard UX** | Clean layout, KPI cards, slicers, tooltips |
| **Business Storytelling** | Turning numbers into actionable insights |

### Example DAX Measures

```DAX
Total Revenue = SUM(Sales[Revenue])

Total Profit = SUM(Sales[Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

Total Products = DISTINCTCOUNT(Sales[Product])

Total Sales Team = DISTINCTCOUNT(Sales[Sales Team])
```

> *Table and column names above are illustrative; adjust them to match the `.pbix` file.*

---

## 📂 Repository Structure

```
├── 📁 images/
│   └── TNMT_DASHBOARD.png      # Dashboard screenshot
├── 📄 TNMT_Dashboard.pbix      # Power BI report file
├── 📁 data/                    # Source dataset(s)
└── 📄 README.md                # Project documentation
```

---

## 🚀 How to Use

1. **Clone** this repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open **`TNMT_Dashboard.pbix`** in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the **Product Category slicer** to filter every visual on the page
4. **Hover** over charts for detailed tooltips

---

## 🔭 Future Improvements

- Add year-over-year and month-over-month growth comparisons
- Include a profit-by-category and profit-margin breakdown
- Add a drill-through page for individual sales reps
- Build a geographic map visual with revenue per capita using the median income and population data
- Publish to Power BI Service with scheduled data refresh

---

## 👤 About the Author

**Your Name**
Data Analyst | Power BI | DAX | SQL | Excel

📧 your.email@example.com
💼 [LinkedIn](https://www.linkedin.com/in/your-profile)
🌐 [Portfolio](https://your-portfolio-link.com)

---

⭐ *If you found this project useful or interesting, please consider giving it a star!*
