# Tata Power EV Charging Infrastructure Analysis

## Project Overview
An end-to-end 4-page interactive Excel dashboard and executive presentation analyzing Tata Power's Bengaluru EV charging network. This project evaluates charging demand, station utilization, customer segmentation, and expansion profitability across **114,000 charging sessions**, **65 operational stations**, **8,000 active customers**, **18 districts**, and **98 proposed ROI projects**.

## Repository Contents
* **[Interactive Excel Dashboard](dashboard/Tata_Power_EV_Dashboard.xlsx)** — 4-page interactive workbook featuring Pivot Tables, PivotCharts, Slicers, Timelines, Calculated Fields, and Power Query modeling
* **[Executive Presentation (PDF Preview)](presentation/Tata_Power_EV_Presentation.pdf)** | **[Editable Slide Deck (PPTX)](presentation/Tata_Power_EV_Presentation.pptx)** — Problem-by-problem business answers, KPIs, and strategic expansion recommendations
* **[Raw Datasets](dataset/)** — 5 relational tables used to build the data model and analysis
* **[Dashboard Visuals](images/)** — High-resolution screenshots of all four dashboard pages

## Dataset Overview
The analysis integrates five relational datasets from the Bengaluru EV charging ecosystem:
1. **Charging Sessions (114,000 records):** Session timestamps, energy consumed (kWh), charging cost/revenue, and station/customer links
2. **Charging Stations (65 stations):** Station IDs, district mapping, and plug capacity (6 plugs per station)
3. **Customers (8,000 records):** Income tier, EV model, and battery capacity (kWh)
4. **Districts (18 districts):** Existing station counts, projected EVs, and projected plug requirements
5. **ROI Projects (98 proposed projects):** Charger setup types (AC Level-2, DC Fast, DC Ultra-Fast), CAPEX, 10-year capitalized land lease, infrastructure costs, annual revenue, EBITDA, payback period, and 5-year ROI

## Tools & Techniques Used
* **Microsoft Excel:** Pivot Tables, Combo & Dual-Axis PivotCharts, Slicers, Timelines, Calculated Fields, `IF`/`COUNTIF` segmentation, and Dynamic Top-N Value Filters
* **Power Query:** Data cleaning, Left Outer Join merging (Station & Forecast tables), and custom Demand-Supply Gap calculations
* **Data Storytelling:** Executive presentation deck mapping each business question to quantified, actionable recommendations

## Key Performance Indicators (KPIs)
* **Total Charging Sessions:** 114,000
* **Total Revenue:** ₹4.97 Cr (₹4,96,93,947.05) | **Avg Revenue/Session:** ₹435.91
* **Total Energy Consumed:** 2.86M kWh (2,859,771.70 kWh) | **Avg Energy/Session:** 25.09 kWh
* **Network Utilization:** 292.31 sessions/plug | 1,753.85 sessions/station | 43,996.49 kWh/station
* **Customer Engagement:** 8,000 unique customers | 14.25 sessions/customer | ₹6,211.74 revenue/customer
* **Proposed Expansion Financials:** ₹13,921.62 Lakh CAPEX | ₹4,628.64 Lakh Annual Revenue | ₹3,238.53 Lakh Annual EBITDA | **41.43% 5-Year ROI**
* **Average Payback Period:** 4.6 years (without subsidy) | 4.3 years (with subsidy)

## Key Business Insights
1. **Business & Usage Overview:** Energy consumption grew **47.6%** from August (673K kWh) to October (995K kWh; November reflects partial 8-day data). **45% of all charging sessions occur in the morning**, while night accounts for only 10%.
2. **Station Utilization & Operational Efficiency:** Plug utilization is tightly balanced across all 18 districts (**287.3–297.0 sessions/plug**), showing no major underutilization. **Indiranagar, Rajajinagar, and Jayanagar** form the primary load cluster, carrying **23.2%** of total network energy consumption.
3. **Customer & Demand Behavior:** **Mid-Range** customers drive the highest usage (1.03M kWh) and revenue (₹17.85M), whereas the **Low-Mid** tier has the largest user base (3,990 customers) with the lowest intensity (236.49 kWh/customer)—making it the top engagement growth opportunity. Demand peaks around **29.2 kWh** battery capacities and models like Ampere Nexus, Hero Electric Optima, and Tata Tigor EV Base.
4. **Financial Performance & Expansion Strategy:** **Bommanahalli** delivers the highest district-level 5-year ROI (**144.73%**), and `BLR-PRJ055` leads project-level returns (**213% ROI**). **Jayanagar** has the largest infrastructure shortfall (109 projected plugs vs. 30 existing, a **79-plug gap**). **AC Level-2 (7.4 kW)** offers the fastest payback (2.38 → 2.21 years with subsidy), compared to **DC Ultra-Fast (150 kW)** (10.39 → 9.96 years).

## Dashboard Previews

### Page 1: Business & Usage Overview
![Business and Usage Overview](images/chart1.png)

### Page 2: Station Utilization & Operational Efficiency
![Station Utilization and Operational Efficiency](images/chart2.png)

### Page 3: Customer & Demand Behavior
![Customer and Demand Behavior](images/chart3.png)

### Page 4: Financial Performance & Expansion Strategy (ROI Focus)
![Financial Performance and Expansion Strategy](images/chart4.png)

## How to Explore the Dashboard
1. Open the `dashboard/` folder and click **Download raw file** on `Tata_Power_EV_Dashboard.xlsx` (GitHub does not render live Excel macros/slicers in the browser).
2. Open the workbook in Microsoft Excel and use the **District**, **EV Model**, **Income Tier**, **Charger Type**, and **Timeline** slicers to filter all visuals dynamically.
