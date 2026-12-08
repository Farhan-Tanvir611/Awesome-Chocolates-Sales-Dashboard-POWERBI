# Awesome Chocolates Sales & Shipment Analytics Dashboard (Power BI)

## 📌 Project Overview
An interactive end-to-end Power BI dashboard analyzing **34.0M in total sales**, **2M boxes sold**, **6K shipments**, and **$21M in total profit** across multiple product categories, countries, and sales representatives.

---

## 📊 Dashboard Preview
![Awesome Chocolates Dashboard](dashboard-preview.png)
*(Note: Replace `dashboard-preview.png` with the exact filename of your uploaded screenshot)*

---

## 💡 Key Business Insights
* **Overall Performance:** Achieved **$34.0M** in sales and **$21M** in profit, maintaining a **60.3%** overall profit margin against the **60.0%** target.
* **Salesperson Leaderboard:** Tracked individual sales, profit, profit margin data bars, and low-box shipment percentages (`LBS %`), with **Husein Augar** leading total sales at **1,473.1K**.
* **Shipment Distribution:** Analyzed total shipments across binned box quantities, identifying an overall **10.21%** low-box shipment rate against a **10.00%** benchmark.
* **Category & Regional Filtering:** Interactive left-panel slicers enable instant filtering across product types (*Bars, Bites, Other*) and six key markets (*Australia, Canada, India, New Zealand, UK, USA*).

---

## 🛠️ DAX Functions & Technical Skills Applied

### DAX Functions Learned
* **Time Intelligence:** `LASTDATE`, `FIRSTDATE`, `EDATE` (used for month-over-month comparisons and dynamic date tracking)
* **Filter & Context Modification:** `CALCULATE`, `RELATED`
* **Logical & Safe Math Functions:** `IF`, `DIVIDE`
* **Code Optimization:** `VAR` + `RETURN` for clean, readable, and efficient measure calculations

### Power BI Features & Visual Techniques
* **Dynamic Measure Selector:** Built field parameters and dynamic visuals driven by slicers (*Sales, Boxes, Shipments, Costs, Profit*).
* **Bookmark & Selection Pane Navigation:** Created seamless interactive view switches using bookmarks and selection groups.
* **Modern KPI Cards & Gauges:** Designed new KPI cards with reference values (MoM % change) and custom formatting, alongside target-driven gauge visuals.
* **Advanced Table Formatting:** Embedded salesperson profile images directly into tables, applied conditional data bars for `Profit %`, and created custom status icons driven by an `IF`-based performance indicator column.
* **Data Grouping & Exploration:** Created custom data bins for shipment distribution analysis, added zoom sliders on charts for granular exploration, and designed custom report tooltips.
* **Data Modeling & UI Design:** Imported and modeled multiple relational tables from a single Excel workbook and designed a clean, high-contrast left navigation panel with custom icons and slicers.

---

## 🚀 How to Use This Project
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop** (free download from Microsoft).
3. Use the left-hand category/country slicers and the top **Measure Selector** buttons to explore the metrics interactively.
