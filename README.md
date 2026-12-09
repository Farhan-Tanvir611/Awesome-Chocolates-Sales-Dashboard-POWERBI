# Awesome Chocolates Sales & Shipment Dashboard (Power BI)

## 📌 Project Overview
An interactive Power BI data visualization project built using the **Awesome Chocolates** dataset (sourced from Chandoo.org). The dashboard allows users to dynamically explore sales, profit, costs, box volume, and shipment counts across product categories, geographic regions, and individual sales representatives.

---

## 📊 Dashboard Preview
![Awesome Chocolates Dashboard](dashboard-preview.png)
*(Replace `dashboard-preview.png` with the exact filename of the screenshot you upload to GitHub)*

---

## 🗂️ Dataset & Data Model (Star Schema)
Imported multiple structured Excel tables in one go from a single workbook to build a clean **Star Schema** data model:

* **Fact Table (`shipments`):** Contains transactional records including `Sales Person`, `Geography`, `Product`, `Date`, `Sales`, and `Boxes`.
* **Dimension Tables:**
  * `products`: `Product`, `Category` (*Bars, Bites, Other*), and `Cost per box`.
  * `locations`: `Geo` (Country) and `Region` (*APAC, Americas, Europe*).
  * `people`: `Sales person`, `Team` (*Yummies, Delish, Jucies, Tempo*), and profile `Picture` URLs.
  * `calendar`: Continuous date table for time-intelligence calculations.
* **Dedicated Calculation & Parameter Tables:**
  * `_Measures`: Centralized measure table holding 19 custom DAX measures (`Total Sales`, `Total Profit`, `Total Costs`, `Total Boxes`, `Total Shipments`, `Profit %`, `Profit Target`, `LBS %`, `Latest Date`, MoM comparisons, etc.).
  * `Measure Selector`: Field parameter table enabling dynamic metric switching across visuals.

---

## 🛠️ DAX Functions Learned & Used
* **Time Intelligence:** `LASTDATE`, `FIRSTDATE`, `EDATE` (used to calculate `Latest Date`, previous month metrics, and Month-over-Month percentage changes)
* **Filter & Relationship Context:** `CALCULATE`, `RELATED` (used to pull `Cost per box` from the `products` table into shipment calculations)
* **Logical & Safe Math:** `IF`, `DIVIDE` (used for `Profit %`, `LBS %`, and dynamic target indicator logic)
* **Variables & Clean Syntax:** `VAR` + `RETURN`

---

## 🎨 Power BI Features & Visual Techniques Built
* **Dynamic Visuals via Field Parameters:** Configured the `Measure Selector` slicer so users can dynamically switch chart metrics (*Sales, Boxes, Shipments, Costs, Profit*).
* **Bookmark & Selection Pane Navigation:** Built interactive view-switching controls using bookmarks and selection groups.
* **Modern KPI Cards & Target Gauges:** Used new KPI cards with reference values (MoM % change) and custom formatting, paired with gauge visuals featuring target thresholds (`Profit Target`).
* **Interactive Table Enhancements:**
  * Rendered salesperson profile images directly in table rows using web image URLs.
  * Created conditional status icons based on a custom performance indicator column built with `IF`.
  * Added conditional data bars for `Profit %`.
* **Data Binning & Granular Exploration:** Created custom bins for shipment volume analysis, enabled chart zoom sliders, and designed custom hover tooltips.
* **UI & Layout Design:** Built a clean, high-contrast left-panel slicer navigation layout enhanced with custom icons.

---

## 🚀 How to View the Dashboard
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop** (free download from Microsoft).
3. Use the left-panel slicers and top `Measure Selector` buttons to interact with the visuals.
