# RetailPulse — Eastern Retail Odoo Pipeline & Power BI Dashboard (2024 → 2026)

> An end-to-end ETL, ERP automation, and Power BI analytics pipeline that imports a 40,000-order Saudi retail dataset into Odoo Online, solves SaaS timeouts and date-collapse bugs with batched background jobs, and turns it into interactive dashboards. Storytelling, repeatable, and portfolio-ready. ✨

<<img width="678" height="929" alt="image" src="https://github.com/user-attachments/assets/eff8830f-6859-4447-b2bf-d9f64e010237" />
 />

## 🚀 Quick Summary
RetailPulse automatically:
- prepares and maps **40,000 sales orders** (**107,069 order lines**), **10,500 customers**, and **60 SKUs** in **SAR**,
- imports relational data via Odoo's **v9 Internal Reference** CSV matching workflow,
- validates outgoing `stock.picking` deliveries in safe batches using **Scheduled Actions (cron)** and XML-RPC,
- redistributes collapsed historical `date_order` timestamps across **2024–2026**,
- and powers **Odoo Reporting + Power BI** dashboards (~824.7M SAR total revenue, ~20,618 SAR AOV).

---

## 🔭 Features (Why this repo is cool)
- ✅ **Scale-tested ERP pipeline** (40K orders, 107K lines, 10.5K customers, 60 SKUs)
- ✅ **Timeout-proof automation** (batched cron jobs & XML-RPC scripts with `skip_backorder=True`)
- ✅ **Date-collapse recovery** (background backfill + 2-column `External ID` re-import option)
- ✅ **Category & SKU intelligence** (Home Appliances, Electronics, Smart Devices, Office, Accessories)
- ✅ **Power BI + DAX ready** (star-schema design, weekly revenue trends, Pareto/concentration checks)

---

🟡 Why Retail ERP Data? (The story behind the numbers)

Dashboards look easy until you move real volume through a live ERP.

In retail & distribution operations, data tells you:
📦 Where fulfillment bottlenecks and backorders pile up

📉 Which SKUs drive revenue vs. which ones only move volume

💱 How local currency (SAR) and ticket sizes shape Average Order Value

🧠 Why engineering discipline matters: a bad import or UI bulk-click can wipe out dates or time out

In Saudi Arabia's consumer tech and home-goods market, multi-category catalogs span big-ticket appliances alongside high-turn accessories:

🏠 Home Appliances (297.4M SAR)

💻 Electronics (268.3M SAR)

⌚ Smart Devices (200.5M SAR)

🗂️ Office & Accessories (long-tail revenue)

<img width="850" alt="Category Revenue Treemap" src="assets/chart 3.png" />

---

🧪 Price vs. Volume — What the charts actually revealed?

Comparing **Units Sold** against **Revenue** exposed a classic data-analyst finding:
- Unit volume across all 60 SKUs stays fairly tight (~7,600–8,900 units)
- Revenue swings sharply from ~2.2M SAR up to ~45.0M SAR (`Ceramic Steam Iron`, `Cordless Stick Vacuum`, `Countertop Dishwasher`)

"Revenue here is price-driven rather than volume-driven — a key insight to call out when auditing synthetic or baseline retail datasets."

| Units Sold (Nearly Flat Volume) | Revenue by Product (Price-Driven Skew) |
<img width="2328" height="997" alt="583cb988-1f75-48e6-9a85-5f45187a0fad" src="https://github.com/user-attachments/assets/26b2a47c-cce1-49cf-b5dc-7ed1f71d678a" /> 
<img width="1000" height="433" alt="chart 2" src="https://github.com/user-attachments/assets/a7fb0052-7537-4e5a-aa24-a52806fe1330" />


---

🧠 Stage 1 — Dataset & Catalog Scope (the source)

This project models **Eastern Retail & Distribution** (Saudi Arabia, SAR):

📌 40,000 Sales Orders & 107,069 Order Lines

📌 10,500 Customers & 60 Products (`[ERD-*]` internal references)

The dataset starts as structured relational CSVs ready for ERP ingestion and BI modeling.

Why test at 40,000 orders?
Because small 50-row demos hide SaaS timeouts, continuation-row bugs, and cron drift.

---

🐍 Stage 2 — Python ETL & Odoo v9 Mapping (the engine)

Python and schema rules act as the "factory" in this project.

It handles:
✅ Mapping
✅ Referential checks
✅ Batching
✅ Backfilling
✅ Exporting

🔥 What the pipeline does in a smart way

Instead of fragile one-shot browser uploads:
● Smoke-test first with a 100-row sample (`sample_orders_100.csv`)
● Match customers and SKUs via `External ID` / Internal Reference
● Isolate repeatable scripts from manual UI clicks

🧩 Step-by-step ETL & ERP logic

1) Format for Odoo v9

Align headers, continuation rows, and product references so `sale.order` and `sale.order.line` import cleanly.

2) Prevent SaaS delivery timeouts

Bulk-validating 40,000 transfers in the browser risks request timeouts, so validation runs in `limit=200` server batches.

3) Recover historical `date_order`

Confirming quotations in Odoo can stamp `date_order` with the confirmation date — collapsing years into one dot — so a batched cron (or 2-column `External ID` + `Order Date` update) spreads history back across 2024–2026.

---

🗄️ Stage 3 — Odoo ERP + Storage Layers (where data becomes "real")

A portfolio project is stronger when you show how operational records and analytics tables separate.

Why pair Odoo with BI exports?
● Operational auditability inside `sale.order` and `stock.picking`
● Fast star-schema querying in Power BI
● Safe deactivation of temporary crons once backfills finish

Two layers of discipline:

🧱 Operational / Raw layer
Keeps imported orders, lines, and transfer states traceable via `External ID`.

🧼 Analytics / Clean layer
Structures tables and measures for reporting:
● `Fact_Sales_Lines`
● `Dim_Date` (2024–2026)
● `Dim_Customer`
● `Dim_Product`

---

🧹 Stage 4 — Data Cleaning & QA (making it dashboard-ready)

ERP migrations break silently if you don't audit after confirming.

Key QA checks:
✅ Verify `Orders = 40,000` and total SAR reconciliation
✅ Confirm outgoing deliveries drain to `0` open transfers
✅ Check `Monthly Sales` by toggling `Years` → `Months` / `Weeks`
✅ Replace unreadable 60-slice pies with ranked bars or treemaps

<img width="1000" height="417" alt="chart s1" src="https://github.com/user-attachments/assets/249ce5d9-d955-4451-afa1-b850153de7cb" />


---

📗 Stage 5 — Exports & Warehouse Tables

Clean CSV/table extracts bridge Odoo Online and desktop BI tools so Power BI loads quickly without hammering SaaS endpoints.

Recommended tables / sheets:
● `Sales_Orders_Lines`
● `Products_Catalog`
● `Customers_Summary`

---

📊 Stage 6 — Power BI Modeling (where insights are born)

Power BI turns the reconciled ERP data into an executive story:
● Star-schema relationships
● DAX KPIs (`Total Revenue SAR`, `AOV`, `YoY Growth %`, `Fulfillment Rate %`)
● Weekly revenue stability (~5.5M–10M SAR/week once dates are spread)
● Top-SKU & category concentration views

---

● Final Result / Experience: This project delivers a complete Saudi retail ERP & analytics experience — turning 107,069 order lines into verified Odoo records, automated delivery validation, restored multi-year timelines, and BI-ready visuals. 🛍️✨

● Instead of relying on manual browser clicks for 40,000 orders, batching and Scheduled Actions make high-volume operations repeatable and observable.

● Pairing Odoo's operational views with Power BI highlights both system mechanics (date collapse, cron limits) and commercial takeaways (price-led SKU revenue).

● Conclusion: RetailPulse is an end-to-end data & AI-portfolio foundation that bridges ERP engineering with business intelligence — ready for RFM customer segmentation, demand forecasting, and automated invoicing next.
