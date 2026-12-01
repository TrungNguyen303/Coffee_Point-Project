# ☕ Coffee_Point Project

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-measures-F97316)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

A **Power BI** report for a small coffee shop. It has six pages: sales overview, product priorities
(**ABC analysis**), customer segments (**FRM / RFM analysis**), sales trends, inventory and customers.

**Files:**
- Report: [`powerbi/Coffee_Point_Dashboard.pbix`](powerbi/Coffee_Point_Dashboard.pbix)
- PDF of every page: [`powerbi/Coffee_Point_Dashboard.pdf`](powerbi/Coffee_Point_Dashboard.pdf)

<p align="center">
  <img src="images/pbi-overview.jpg" alt="Overview page: KPI cards for revenue, orders, average order value, customers and items sold, weekly revenue, revenue by category, top products and average order value by weekday" width="900">
</p>

## Results

**The shop at a glance (sample data, 30 Sep 2024 to 1 Jan 2025):**
- **Sales:** $11K revenue from 94 orders, $121 per order, 20 customers and 432 items sold.
- **Categories:** coffee brings in 53% of revenue, tea 26% and cakes 21%.

### 🏷️ ABC analysis: which products matter most?

Products are ranked by revenue and split where cumulative revenue passes **70%** and **90%**.

| Class | Products | Share of revenue | Action |
|:---:|:---:|:---:|---|
| **A** | 7 | 63% | Protect: never run out, feature in marketing |
| **B** | 4 | 23% | Grow: moderate stock, push towards A |
| **C** | 4 | 14% | Trim: low stock, replace the weakest |

<p align="center"><img src="images/pbi-abc.jpg" alt="ABC Analysis page: class cards, a Pareto chart of revenue per product with the cumulative share line, the product table and advice per class" width="900"></p>

### 👥 FRM analysis: who are the customers?

Each customer gets a 1 to 4 score for **Recency** (days since last order), **Frequency** (orders)
and **Monetary** value (total spend). The scores map to a segment and an action:

| Segment | Customers | Action |
|---|:---:|---|
| **VIPs** | 0 | Exclusive offers, referral programme |
| **Loyal Customers** | 7 | Cross-sell, upsell, loyalty rewards |
| **Potential Loyalists** | 2 | Welcome offers, nurture campaigns |
| **Need Attention** | 3 | Personalised reminders |
| **At Risk** | 3 | Win-back discounts |
| **Lost Customers** | 5 | Re-engage only with strong offers |

A quarter of the customers are already lost, and 3 more are at risk, so win-back campaigns matter
as much as rewarding the 7 loyal ones.

<p align="center"><img src="images/pbi-frm.jpg" alt="FRM Analysis page: segment cards, a customer map of days since last order against total spend, the segment donut, the playbook and the customers in each segment" width="900"></p>

### 📈 Sales trends, 📦 inventory and 🧾 customers

- **Sales trends:** the best day brought in $383, and revenue grew 4.9% on the previous week.
- **Inventory:** 959 units in stock. With the threshold slider at 60 units, 5 products need
  restocking, and Product_6 has the least stock.
- **Customers:** the average customer has spent $476, and the top one $871.

<p align="center">
  <img src="images/pbi-trends.jpg" alt="Sales Trends page: daily revenue with a 7-day average, weekly revenue by category" width="49%">
  <img src="images/pbi-inventory.jpg" alt="Inventory page: low-stock threshold slider, stock cards, stock per product with low-stock bars in red, stock by category and the restock list" width="49%">
</p>
<p align="center"><img src="images/pbi-customers.jpg" alt="Customers page: customer count, average and top spend, spend per customer against the average and latest purchases" width="49%"></p>

## How the report is built

### Data model

[`export_powerbi_data.py`](powerbi/export_powerbi_data.py) turns the raw workbook into
[`coffee_point_powerbi.xlsx`](powerbi/coffee_point_powerbi.xlsx), which has seven tables. The ABC
classes and FRM segments are calculated in Python first. Ranking and running totals are easier to
check there, and the report then only has to display them.

| Table | Role |
|---|---|
| `Orders` | Fact table: one row per order line, with `Sales_Amount` |
| `Products`, `Customers` | Product names, categories and stock; customer spend |
| `ABC`, `FRM` | One row per product or customer with its class or segment |
| `Segment_Playbook` | Rule and action for each segment |
| `Calendar` | Date table, needed for the 7-day average and week-over-week change |

**Relationships:** all one-to-many and single direction:
- `Calendar` → `Orders`
- `Products` → `Orders` and `Products` → `ABC`
- `Segment_Playbook` → `FRM`

**Shared across pages:** a date slicer and a category slicer, synced, plus a page navigator and the
light-orange theme in [`coffee_point_theme.json`](powerbi/coffee_point_theme.json).

### DAX measures and why

The full list, with a comment on each, is in [`measures.dax`](powerbi/measures.dax). The main choices:

| Measure | Why it is written this way |
|---|---|
| `Order Count = DISTINCTCOUNT(Orders[Order_ID])` | An order can have several product lines, so counting rows would overstate orders. |
| `Avg Order Value = DIVIDE([Revenue], [Order Count])` | `DIVIDE` returns blank instead of an error when a filter leaves no orders. |
| `Revenue 7-Day Avg` | `AVERAGEX` over `DATESINPERIOD` with `[Revenue] + 0`, so days without sales count as 0 and the average really covers 7 days. |
| `Revenue WoW %` | Compares `[Revenue]` with the same measure shifted back 7 days with `DATEADD` on the date table. |
| `ABC Revenue Share` | `ALL(ABC)` in the denominator removes the class filter, so each class card shows its share of total revenue. |
| `Segment Customers (0)` | `COALESCE(…, 0)`: the sample has no VIPs, and this keeps the VIPs card at 0 instead of blank. |
| `Low Stock Products`, `Stock Bar Colour` | Compare stock with a what-if parameter, so moving the slider recounts the products and turns their bars red. |
| `Lowest Stock Product` | `CONCATENATEX` names the product with the least stock, and lists every product if several tie. |

## Data

[`Coffee_Point_Data.xlsx`](Coffee_Point_Data.xlsx) is the raw data:

| Sheet | Columns |
|---|---|
| `Orders` | `OrderID`, `Date`, `CustomerID`, `ProductID`, `Quantity`, `Price` |
| `Inventory` | `ProductID`, `ProductName`, `Category`, `Stock` |
| `Customers` | `CustomerID`, `LastPurchaseDate`, `TotalSpent` |

The data is **simulated**: 15 products and 20 customers. To refresh the report with new data,
run `pip install -r requirements.txt`, then `python powerbi/export_powerbi_data.py`. Finally,
click **Refresh** in Power BI.

## Project structure

```
.
├── Coffee_Point_Data.xlsx            # raw sample data
├── powerbi/
│   ├── Coffee_Point_Dashboard.pbix   # the report
│   ├── Coffee_Point_Dashboard.pdf    # every page as PDF
│   ├── measures.dax                  # DAX measures with notes
│   ├── coffee_point_theme.json       # report theme
│   ├── coffee_point_powerbi.xlsx     # model tables (ABC and FRM pre-calculated)
│   └── export_powerbi_data.py        # builds the model tables from the raw data
├── images/                           # README screenshots
└── requirements.txt                  # for the export script
```

## Notes and limitations

- **Random data:** the segments and ABC classes show how the method works, not real customer
  behaviour. With this sample, no customer qualifies as a VIP.
- **Recent but rare customers:** segments depend on Frequency, so a customer who ordered very
  recently but rarely lands in **Lost Customers**. A "New Customers" rule would fix this.
- **Fixed classes:** ABC and FRM are calculated on the full period. The date and category
  slicers change every other visual.
- **FRM is RFM:** FRM is the same idea as the more commonly named **RFM** analysis.
