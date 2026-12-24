# RetailPulse — Eastern Retail Odoo Pipeline & Power BI Dashboard (2024 → 2026)

> **Note:** This project uses **100% synthetic (simulated) data** that I generated for a fictional Saudi retailer (**Eastern Retail & Distribution**) to stress-test Odoo Online and Power BI at scale. No real customer or company data is used.

---

## 🧠 Stage 1 — Building the Dataset (Why 40,000 Orders?)

To make this feel like a real production migration instead of a tiny tutorial, I modeled **Eastern Retail & Distribution** (Saudi Arabia, SAR) with:

📌 **40,000** Sales Orders  
📌 **107,069** Order Lines  
📌 **10,500** Customers  
📌 **60** Products (`[ERD-*]` internal references)

The dataset starts as structured relational CSVs built specifically for ERP ingestion and BI modeling.

**Why go all the way to 40,000 orders?**  
Because 50-row demos never break. Real headaches—SaaS request timeouts, continuation-row mapping bugs, and date overwrites—only show up when you push real volume.

---

## 🐍 Stage 2 — Python ETL & Odoo v9 Mapping

Instead of blindly uploading a giant CSV and hoping for the best, I built a clean pipeline:

✅ Mapping & schema alignment  
✅ Referential integrity checks  
✅ Safe batching  
✅ Date backfilling  
✅ Clean BI exports  

### How I Kept It From Breaking
● Smoke-tested first with a small **100-row sample** (`sample_orders_100.csv`) before touching the full load  
● Matched customers and SKUs via `External ID` / Internal Reference  
● Moved heavy operations out of fragile browser clicks and into repeatable scripts  

### Step-by-Step Flow

**1. Format for Odoo v9**  
Aligned headers, continuation rows, and product references so `sale.order` and `sale.order.line` imported cleanly across all 107,069 lines.

**2. Stop SaaS Delivery Timeouts**  
Clicking *Validate* on 40,000 `stock.picking` transfers in the browser times out fast. I moved it to a server-side **Scheduled Action (cron)** running in safe `limit=200` batches with `skip_backorder=True`.

**3. Fix the Historical `date_order` Collapse**  
When you confirm imported quotations in Odoo, it automatically overwrites `date_order` with *today's* timestamp—collapsing years of history into a single dot on the dashboard. I fixed this by running a batched background script to spread the dates cleanly back across **2024–2026** (and documented the 2-column `External ID` + `Order Date` re-import option).

---

## 🗄️ Stage 3 — Odoo ERP + Analytics Layers

One thing I wanted to show clearly is separating the **operational ERP** from the **analytics layer**:

🧱 **Operational / Raw Layer (Odoo)**  
Keeps imported orders, order lines, and transfer states fully auditable via `External ID`.

🧼 **Analytics / Clean Layer (Power BI)**  
Modeled as a proper Star Schema for fast slicing and DAX:
● `Fact_Sales_Lines`  
● `Dim_Date` (2024–2026)  
● `Dim_Customer`  
● `Dim_Product`  

Once the backfills finished, I turned the temporary crons **off** so the database stays clean.

---

## 🧹 Stage 4 — Data QA & Sanity Checks

ERP imports can look "done" while silently hiding broken totals or dates. My QA checklist before publishing:

✅ Confirmed **40,000 orders** and reconciled total revenue (~824.7M SAR)  
✅ Verified outgoing deliveries drained to **0** open transfers  
✅ Checked `Monthly Sales` across `Years` → `Months` / `Weeks` to verify the date spread worked  
✅ Dropped unreadable 60-slice pie charts in favor of ranked bars and treemaps  

<img width="1000" height="417" alt="chart s1" src="https://github.com/user-attachments/assets/249ce5d9-d955-4451-afa1-b850153de7cb" />

---

## 📗 Stage 5 — Clean Exports for BI

Instead of hammering Odoo Online's endpoints every time a visual refreshes, I exported clean, flat tables that Power BI loads in seconds:

● `Sales_Orders_Lines`  
● `Products_Catalog`  
● `Customers_Summary`  

---

## 📊 Stage 6 — Power BI Modeling & Insights

With the Star Schema connected, Power BI turns the data into an actual story:
● Core DAX KPIs: `Total Revenue (SAR)`, `AOV`, `YoY Growth %`, `Fulfillment Rate %`  
● Steady weekly revenue (~**5.5M–10M SAR/week**) once the 2024–2026 timeline was restored  
● **Key Analyst Takeaway:** Unit volume is nearly flat across all 60 SKUs (~7,600–8,900 units), while revenue swings widely (~2.2M to ~45.0M SAR). That means revenue here is **price-driven, not volume-driven**—something I specifically call out when auditing synthetic datasets.

---

## 🚀 Final Result

**RetailPulse** brings together everything I wanted in one portfolio project: taking **107,069 order lines** of simulated Saudi retail data, pushing them through a live **Odoo ERP**, solving real SaaS limits (cron batching & date-collapse recovery), and turning the result into clean, executive-ready **Power BI** visuals.

**What's Next:**  
Adding **RFM customer segmentation** and **demand forecasting** on top of this pipeline—plus automated invoicing for full P&L reporting.
