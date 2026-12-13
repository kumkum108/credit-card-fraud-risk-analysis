# credit-card-fraud-risk-analysis

# Credit Card Fraud Risk Analysis — Power BI Dashboard

An end-to-end interactive business intelligence dashboard built in **Microsoft Power BI** to monitor credit card fraud exposure, identify high-risk attack vectors, and track regional and seasonal anomaly trends across **1,000+ card transactions** totaling **₹12.23M** in volume.

![Credit Card Fraud Risk Analysis Dashboard](Dashboard.png)

---

## Executive Summary & Key Metrics

| KPI | Value | Business Context |
| :--- | :--- | :--- |
| **Total Transactions Analyzed** | `1,000` | Multi-bank, multi-network (`Visa`, `Mastercard`, `RuPay`, `Amex`) transaction log |
| **Fraudulent Transactions** | `286` | Confirmed fraudulent swipes (`IsFraud = 1`) |
| **Overall Fraud Rate** | `28.60%` | Proportion of total transaction volume flagged as fraudulent |
| **Critical Risk Share** | `10.70%` | Share of transactions classified in the `Critical` risk tier |
| **Fraudulent Transaction Volume** | `₹3.50M` (`~3M` displayed) | Direct financial exposure from confirmed fraudulent transactions |
| **Top Fraud Vector** | `Card Not Present` | Highest-frequency fraud mechanism across online/remote channels |

---

## Key Analytical Insights

* **Dominant Attack Vector:** **Card Not Present (CNP)** fraud is the leading fraud type overall, generating the highest transaction volume across `Apparel` (`₹0.6M`) and `Food Delivery` (`₹0.6M`), followed closely by **Card Skimming** and **Identity Theft**.
* **Risk Severity Distribution:** While **Low Risk** transactions represent `42.42%` of total dollar volume, **High (`18.81%`)** and **Critical (`10.85%`)** risk tiers together account for nearly **30% (`29.66%`)** of total transaction exposure—requiring automated step-up authentication.
* **Geographic Hotspots:** Fraudulent incidents are heavily concentrated in **Maharashtra (`36` cases)**, **Karnataka (`34` cases)**, **Rajasthan (`34` cases)**, and **West Bengal (`33` cases)**, highlighting priority regions for geo-velocity rule tuning.
* **Seasonal & Year-End Spike:** Monthly fraud volume shows clear seasonal surges in **March (`26`)**, **August (`29`)**, and a sharp year-end peak in **December (`34` fraudulent transactions)**—more than double January's baseline (`17`).

---

## Dashboard Architecture & Features

1. **Interactive Filter Panel:** Dynamic multi-select slicers allowing risk analysts to slice all KPIs and visuals simultaneously by **Fraud Type**, **State**, and **Merchant Name**.
2. **Executive KPI Cards:** Real-time DAX-driven cards tracking **Fraud Rate %**, **Fraudulent Transactions**, **Critical Rate Transactions**, **Fraudulent Transaction Amount**, and **Top Fraud Type**.
3. **Transaction Volume by Fraud Type & Category (Stacked Bar Chart):** Breaks down financial exposure across 5 fraud mechanisms and 6 merchant categories (`Apparel`, `E-commerce`, `Electronics`, `Food Delivery`, `Groceries`, `Transportation`).
4. **Exposure by Fraud Risk Tier (Donut Chart):** Evaluates portfolio dollar distribution across `Low`, `Medium`, `High`, and `Critical` risk classifications.
5. **Regional & Temporal Trend Analysis:** Combines a state-level column chart with a monthly area trendline to pinpoint geographic concentrations and holiday-season fraud spikes.

---

## DAX Measures Used

```dax
// Overall Fraud Rate (%)
Fraud Rate % = 
DIVIDE(
    CALCULATE(
        COUNTROWS('Credit Card Fraud Risk Analysis'),
        'Credit Card Fraud Risk Analysis'[IsFraud] = 1
    ),
    COUNTROWS('Credit Card Fraud Risk Analysis'),
    0
)

// Critical Risk Transaction Share (%)
Critical Risk Rate = 
DIVIDE(
    CALCULATE(
        COUNTROWS('Credit Card Fraud Risk Analysis'),
        'Credit Card Fraud Risk Analysis'[Fraud Risk] = "Critical"
    ),
    COUNTROWS('Credit Card Fraud Risk Analysis'),
    0
)

// Fraudulent Transaction Amount
Fraudulent Transaction Amount = 
CALCULATE(
    SUM('Credit Card Fraud Risk Analysis'[Transaction Amount (INR)]),
    'Credit Card Fraud Risk Analysis'[IsFraud] = 1
)

// Dynamic Top Fraud Type
Top Fraud Type = 
VAR Toptype = 
    TOPN(
        1,
        SUMMARIZE(
            'Credit Card Fraud Risk Analysis',
            'Credit Card Fraud Risk Analysis'[Fraud Type],
            "Fraudulent Count",
            CALCULATE(
                COUNTROWS('Credit Card Fraud Risk Analysis'),
                'Credit Card Fraud Risk Analysis'[IsFraud] = 1
            )
        ),
        [Fraudulent Count],
        DESC
    )
RETURN
    MAXX(Toptype, 'Credit Card Fraud Risk Analysis'[Fraud Type])
