# credit-card-fraud-risk-analysis

# Credit Card Fraud Risk Analysis (Power BI)

I built this dashboard to analyze 1,000 credit card transactions (₹12.23M total volume) across multiple banks and card networks (`Visa`, `Mastercard`, `RuPay`, `Amex`). The goal was to spot which fraud types drive the highest financial loss, which states see the most activity, and when fraud spikes during the year.

![Dashboard Preview](Dashboard.png)

---

### What the Data Shows

* **Card Not Present (CNP) is the biggest problem:** Out of 286 fraudulent transactions (₹3.50M total exposure), CNP is the top attack vector—especially in `Apparel` (₹0.6M) and `Food Delivery` (₹0.6M).
* **Nearly 30% of volume falls into High or Critical risk:** While Low-risk transactions make up 42.42% of total spend, High (18.81%) and Critical (10.85%) risk tiers account for 29.66% of the dollar volume.
* **Fraud clusters in four states:** Maharashtra (36 cases), Karnataka (34), Rajasthan (34), and West Bengal (33) account for the highest incident counts.
* **Clear seasonal spikes:** Fraudulent transactions jump in March (26) and August (29), then hit a year-end peak in December (34 cases—double January's 17).

*(Note: Because this is a synthetic 1,000-row dataset, the 28.60% overall fraud rate is elevated compared to live production card portfolios, which typically stay under 1%.)*

---

### How I Built It

* **Data & Modeling:** Cleaned and structured the 14-column transaction log (`Credit Card Fraud Risk Analysis_Data.csv`) in Power Query before building the report layer.
* **DAX Measures:** Created custom measures using `CALCULATE`, `DIVIDE`, `TOPN`, and `SUMMARIZE` so the KPI cards (Fraud Rate %, Critical Risk Rate, Fraudulent Amount, and Top Fraud Type) update dynamically when filtered by **Fraud Type**, **State**, or **Merchant**.
* **Design Choices:** Used a dark-mode layout with high-contrast accent colors so critical risk tiers and peak months stand out immediately without cluttering the screen.

---

### Files in This Repo
* `Credit_Card_Fraud_Risk_Analysis.pbix` — Full Power BI report file
* `Credit_Card_Fraud_Risk_Analysis_Data.csv` — Source dataset (1,000 rows)
* `Dashboard.png` — Report screenshot
