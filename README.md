# ☕ Coffee Point Project
A Power BI project for a small coffee shop that shows which products and customers drive sales, and when stock needs refilling.

<p align="center">
  <img src="images/pbi-overview.jpg" alt="Coffee Point overview dashboard" width="800"/>
</p>

## 📌 Project Overview
A small coffee shop had no clear view of its sales. Which products matter most? Which customers are loyal, and which are drifting away? What needs restocking?

Using **Python and Power BI**, I turned the shop's order, product and customer data (30 Sep 2024 – 1 Jan 2025) into a six-page report covering:
- Sales overview and trends
- Product priorities (**ABC analysis**)
- Customer segments (**RFM analysis**)
- Inventory and restocking

---

## ⚙️ Tools & Technologies
- **Python (Pandas)**: data preparation, ABC classes and RFM scores
- **Power BI**: data model, report and interactive filters
- **DAX**: KPIs, time intelligence and stock alerts

---

## 🔄 Project Workflow

1. **Data Preparation (Python)**
   - Cleaned the raw orders, products and customers
   - Ranked products into **A / B / C** classes by revenue
   - Scored customers 1–4 on Recency, Frequency and Monetary value and assigned each to a segment

2. **Data Model (Power BI)**
   - Built a model with an orders table, products, customers, a calendar and the ABC/RFM tables

3. **Visualization (Power BI)**
   - Built six pages with KPI cards, trends, a Pareto chart and a customer map
   - Wrote DAX measures (`CALCULATE`, `DIVIDE`, `DATESINPERIOD`, `DATEADD`, `AVERAGEX`) for revenue, average order value, the 7-day average and week-over-week change
   - Added a **what-if slider** that flags products below a chosen stock level
   - Added date and category slicers shared across pages

---

## 📊 Key Insights

- 💰 **Sales**
  **$11K revenue** from **94 orders** ($121 per order). Coffee brings in **53%** of revenue, tea 26% and cakes 21%

- 🏷️ **Top Products (ABC)**
  **7 of 15 products** generate **63% of revenue**. These should never run out of stock

- 👥 **Customer Segments (RFM)**
  **7** loyal customers, but **5** are already lost and **3** are at risk. A quarter of customers have stopped buying, so win-back offers matter

- 📦 **Inventory**
  **5 products** are below a 60-unit stock level and need restocking

- 📈 **Trend**
  Revenue grew **4.9%** on the previous week

---

## 📈 Dashboard Preview

<p align="center">
  <img src="images/pbi-abc.jpg" alt="ABC analysis page" width="49%"/>
  <img src="images/pbi-frm.jpg" alt="Customer segments page" width="49%"/>
</p>
<p align="center">
  <img src="images/pbi-trends.jpg" alt="Sales trends page" width="49%"/>
  <img src="images/pbi-inventory.jpg" alt="Inventory page" width="49%"/>
</p>

---

## 🧮 Data Model & DAX

**Model:** one fact table (`Orders`, one row per order line) with `Products`, `Customers` and `Calendar` dimensions, plus `ABC` and `FRM` (RFM segment) tables pre-calculated in Python. All relationships are one-to-many and single direction:
- `Calendar` → `Orders`
- `Products` → `Orders` and `Products` → `ABC`
- `Segment_Playbook` → `FRM`

**Key measures and why they're written this way** (full list in [`measures.dax`](powerbi/measures.dax)):

| Measure | Why |
|---|---|
| `Order Count = DISTINCTCOUNT(Orders[Order_ID])` | An order can have several product lines, so counting rows would overstate orders |
| `Avg Order Value = DIVIDE([Revenue], [Order Count])` | `DIVIDE` returns blank instead of an error when a filter leaves no orders |
| `Revenue 7-Day Avg` | `AVERAGEX` over `DATESINPERIOD` with `[Revenue] + 0`, so days without sales count as 0 and the average really covers 7 days |
| `Revenue WoW %` | Compares revenue with the same measure shifted back 7 days using `DATEADD` on the calendar table |
| `ABC Revenue Share` | `ALL(ABC)` removes the class filter in the denominator, so each class shows its share of total revenue |
| `Low Stock Products` | Compares stock with a what-if parameter, so moving the slider recounts low-stock products and turns their bars red |

---

**Files:** report [`powerbi/Coffee_Point_Dashboard.pbix`](powerbi/Coffee_Point_Dashboard.pbix) · PDF [`powerbi/Coffee_Point_Dashboard.pdf`](powerbi/Coffee_Point_Dashboard.pdf) · DAX [`powerbi/measures.dax`](powerbi/measures.dax)

**Data:** simulated sample data (15 products, 20 customers) in [`Coffee_Point_Data.xlsx`](Coffee_Point_Data.xlsx).
