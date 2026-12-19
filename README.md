# 📦 Warehouse Inventory Quality & ICQA Performance Analysis (Excel)

![ICQA Dashboard Preview](./dashbord_ps.png)

📥 **[Download Full Interactive Excel Workbook (.xlsx)](./ICQA_Warehouse_Practice_Dataset.xlsx)**

## 📌 Project Overview
An end-to-end **Inventory Control & Quality Assurance (ICQA)** analytics dashboard built in Excel to evaluate warehouse cycle-counting accuracy, operator productivity, system transaction bottlenecks, and financial exposure across **6 relational tables** (360 cycle counts, 500 stock movements, 150 inventory snapshots, and master data for SKUs, locations, and operators).

---

## 🎯 Business Objectives
1. **Audit Counting Accuracy:** Measure weighted discrepancy and recount rates across warehouse zones, shifts, and ICQA teams.
2. **Identify Root Causes:** Pinpoint primary operational drivers behind stock variances.
3. **Evaluate Operator Efficiency:** Compare monthly counting volume (`Total Counts` & `Units Counted`) against error rates to separate speed from process discipline.
4. **Quantify Financial & Damage Risk:** Calculate net inventory variance by ABC class and total capital locked in damaged goods.
5. **Diagnose System Bottlenecks:** Link unconfirmed warehouse movements (`Pending` / `Exception`) to physical count discrepancies.

---

## 📊 Key Findings & Business Impact
* **17.2% Overall Discrepancy Rate** (62 of 360 counts) and **13.1% Recount Rate** (47 recounts).
* **Top Root Causes:** **Wrong Location (29.0%)** and **Receiving Error (22.6%)** account for **51.6%** of all discrepancies.
* **Shift & Zone Gaps:** Error rates peak during the **NIGHT shift (19.7% vs. 16.2% AM)** and in **Zone D (20.0%)**, while **Zone A** leads in accuracy (**11.5%**).
* **Operator Performance:** Top performers **OP-005 (8.6% error rate; 35 counts)** and **OP-010 (9.8% error rate; 41 counts)** outperform the warehouse benchmark (17.2%), whereas **OP-012 (22.7% error rate; 22 counts)** indicates a need for process coaching rather than workload reduction.
* **Financial Variance & Damaged Stock:**
  * Cycle counts revealed **-$11,454** in gross shortages and **+$16,286** in overages (**+$4,832 net variance**), with **Class B items** driving the largest gross shortage (**-$5,413**).
  * **552 damaged units** lock up **$39,494** in unsellable inventory across the warehouse, peaking in **Zone B ($9,592)**.
* **Transaction Backlog:** **9.0% (45 of 500)** of warehouse movements remain unconfirmed (`Pending` or `Exception`), heavily concentrated in **TRANSFER (13.6%)** and **RETURNS (12.7%)**.

---

## 🛠️ Actionable Recommendations
1. **Inbound & Putaway Control:** Enforce mandatory barcode scan verification during receiving and putaway slotting to cut root-cause errors in half.
2. **Night Shift & Zone Audits:** Conduct targeted slotting audits in **Zones B and D** and implement peer coaching for NIGHT/ICQA-3 operators using **OP-005** and **OP-010** as benchmarks.
3. **Queue Clearance:** Require supervisors to resolve `Pending` and `Exception` transfer/return transactions prior to initiating daily cycle counts.

---

## ⚠️ Data Limitations & Methodology Notes
* **Synthetic Dataset Scope:** This project is built on a controlled, synthetic warehouse dataset (360 count tasks across 30 days) designed to model real-world ICQA workflows.
* **Benchmarking Against Warehouse Averages:** Because the source tables do not include predefined corporate SLA targets or contractual KPIs, performance thresholds for shifts, zones, operators, and damaged stock were evaluated relative to **weighted warehouse averages** (e.g., 17.2% overall discrepancy rate, $7,899 average damaged value per zone).
* **Data Governance & Anomaly Filtering:** Synthetic storage capacity figures (`capacity_units` vs. on-hand stock) produced unrealistic utilization ratios (>300%) and were intentionally excluded from final KPIs to maintain analytical integrity, as documented in the `Data_Dictionary` tab.

---

## 🗂️ Workbook Architecture & Skills Demonstrated
* **Excel Functions:** `XLOOKUP`, `SUMIFS`, `COUNTIFS`, dynamic structured table references, and weighted KPI calculations.
* **Data Modeling & Governance:** Linked fact tables (`Cycle_Counts`, `Stock_Movements`, `Inventory_Snapshot`) with master dimensions (`Products`, `Locations`, `Operators`), complete with full field documentation in `Data_Dictionary`.
* **Data Visualization:** Executive `ICQA_Dashboard` featuring KPI cards, combo charts, conditional formatting benchmarks, and a structured `Overview` cover sheet.

![Overview Cover Sheet](./Overview_pt.png)
