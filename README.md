# NovaTech B2B Sales Analysis (2024–2025)

An end-to-end B2B sales analytics portfolio project analyzing revenue growth, regional operational risk, product profitability, channel mix, sales rep performance, and discount strategy using **Microsoft Excel (Power Query & PivotTables)** for data cleaning and validation, and **Tableau Public** for interactive visualization.

🔗 **Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/hosea.philip/viz/NovaTechB2BSalesAnalysis20242025)

---

## Project Overview & Methodology

* **Data Source:** `data/NovaTech_B2B_Sales_Staging.xlsx` (cleaned Power Query table `Cleaned_Data` and supporting `EDA_PivotTables` sheets, 5,000+ B2B order records across 2024–2025)
* **Data Cleaning & Validation:** Handled outliers, negative quantities on returned orders, inconsistent discount formats, and missing unit costs prior to modeling.
* **Metric Definitions:**
  * **Recognized Revenue, Gross Profit, Margin & AOV:** Filtered strictly to `Completed` and `Shipped` orders.
  * **Cancellation & Return Risk:** Evaluated across **all** orders to capture fulfillment and revenue-leakage exposure.

---

## Business Questions Addressed

* **Q1 – Growth & Trend:** How did Net Revenue and Gross Profit evolve across 2024 and 2025?
* **Q2 – Regional Risk & Fulfillment:** Which regions generate the highest revenue, cancellation/return rates, and shipping times?
* **Q3 – Product & Category Profitability:** Which categories lead Net Revenue versus Gross Profit Margin?
* **Q4 – Pricing & Discount Impact:** Do higher discount tiers lift average order quantities, or primarily erode profit margins?
* **Q5 – Customer Segment & Channel Mix:** How does Average Order Value (AOV) differ across segments and channels?
* **Q6 – Sales Rep Performance:** Who are the top sales representatives by Net Revenue?

---

## Key Findings

* **Executive Totals (Recognized Orders):**
  * **Total Net Revenue:** `$12,034,788.78` (`$5.54M` in 2024 → `$6.37M` in 2025)
  * **Total Gross Profit:** `$6,362,818.78`
  * **Overall Profit Margin:** `52.87%`
  * **Total Cancelled/Returned Orders:** `808` (all-time)
* **Categories & High-Margin Products:**
  * **Electronics** leads Net Revenue (`$3.89M`), followed by **Office Supplies** (`$3.21M`), **Software & Cloud** (`$2.77M`), and **Networking** (`$2.16M`).
  * Margin leaders are **CRM Pro License** (`89.20%`), **Analytics Add-On** (`88.99%`), **Cloud Storage 1TB** (`87.09%`), **Security Suite** (`86.99%`), and **Cat6 Cable 50Ft** (`69.41%`).
* **Regional Performance & Fulfillment:**
  * **North America** pairs top-tier revenue with the lowest cancellation/return rate (`13.40%`), while **Asia Pacific** has the highest rate (`17.80%`), followed by Latin America (`15.71%`), Europe (`15.60%`), and Middle East and Africa (`14.75%`).
  * Average shipping times stay tightly clustered between `6.28` and `6.53` days across regions.
* **Discount Impact (Q4 — Recognized Orders):**
  * Average order quantity stays flat between **`16.96` and `18.72` units** across `0.00%`–`25.00%` discounts (peaking at `5.00%` with `18.72` units).
  * Overall profit margin falls **`16.38` percentage points**, from **`56.93%`** (`0.00%`) to **`40.55%`** (`25.00%`), with the sharpest drop between `10.00%` (`52.90%`) and `15.00%` (`47.63%`).
* **Sales Reps & Channels:** **E. Rostova** (`$1.36M`) and **M. Vance** (`$1.31M`) lead Net Revenue ahead of **A. Okafor**, while Enterprise / Reseller (`$5,618.68`) stands out in AOV relative to Retail / Reseller (`$344.49`).

---

## Dashboard Previews

### Executive Overview
![Executive Overview](Dashboard_Images/NovaTech_B2B_Sales_Performance_Executive_Overview.png)

### Regional Performance & Fulfillment
![Regional Performance & Fulfillment](Dashboard_Images/Regional_Performance_&_Fulfillment.png)

### Pricing, Channels & Sales Execution
![Pricing, Channels & Sales Execution](Dashboard_Images/Pricing,_Channels_&_Sales_Execution.png)

---

## Strategic Recommendations

1. **Tighten Discount Guardrails:** Cap routine discretionary discounts at `5%–10%` and require manager approval or **minimum order quantities (MOQs)** for tiers at `15%` and above.
2. **Attach High-Margin Software & Cloud:** Pair Electronics deals with high-margin licenses and add-ons to defend blended gross margin.
3. **Audit Asia Pacific Cancellations & Returns:** Review fulfillment SLAs, regional pricing, and order-entry checks in Asia Pacific (`17.80%`) to narrow the gap with North America (`13.40%`).

---

## Repository Structure

## Repository Structure

```text
├── Data/
│   └── NovaTech_B2B_Sales_Staging.xlsx
├── Dashboard_Images/
│   ├── NovaTech_B2B_Sales_Performance_Executive_Overview.png
│   ├── Regional_Performance_&_Fulfillment.png
│   └── Pricing,_Channels_&_Sales_Execution.png
├── Tableau/
│   └── Novatech_B2B_Analysis (2024-2025).twbx
└── README.md
