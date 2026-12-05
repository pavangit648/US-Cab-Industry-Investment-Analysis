# **US Cab Industry Investment Analysis — XYZ Private Equity Case Study**

An end-to-end Exploratory Data Analysis (EDA) and business intelligence case study evaluating two competing US cab companies (**Pink Cab** vs. **Yellow Cab**) to identify the optimal investment target for **XYZ Private Equity**. The analysis merges four relational datasets—combining transaction records, customer demographics, payment modes, and city-level population benchmarks—into actionable executive recommendations.

## Business Problem & Objectives
XYZ, a US-based private equity firm, is evaluating an investment in the US cab industry. Using historical trip and customer data, this analysis answers four core investment questions:
1. **Profitability & Margin Efficiency:** Which cab company generates higher cumulative net profit, profit per trip, and profit per kilometer?
2. **Seasonality & Growth Trends:** How do ride volume and profit margins fluctuate across months, holidays, and years?
3. **Customer Retention & Demographics:** Which company achieves higher repeat ridership across age brackets, monthly income levels, and gender?
4. **City-Level Market Penetration:** Which US cities show the strongest cab user conversion relative to total city population?

## Relational Dataset Architecture
* **`Cab_Data.csv`:** Trip-level operational records (`Transaction ID`, `Date of Travel`, `Company`, `City`, `KM Travelled`, `Price Charged`, `Cost of Trip`).
* **`Transaction_ID.csv`:** Bridge table mapping each `Transaction ID` to `Customer ID` and `Payment_Mode` (`Card` vs. `Cash`).
* **`Customer_ID.csv`:** Customer demographic profile table (`Customer ID`, `Gender`, `Age`, `Income (USD/Month)`).
* **`City.csv`:** Geographic market benchmark table (`City`, `Population`, `Users`).

```text
┌───────────────────┐       ┌──────────────────────┐       ┌───────────────────┐
│  Customer_ID.csv  │──────►│  Transaction_ID.csv  │◄──────│   Cab_Data.csv    │
│ (Demographics)    │ 1:N   │ (Bridge & Payment)   │  1:1  │ (Trips & Revenue) │
└───────────────────┘       └──────────────────────┘       └───────────────────┘
                                                                      │
                                                                      ▼ N:1
                                                           ┌───────────────────┐
                                                           │     City.csv      │
                                                           │ (Pop. & Cab Users)│
                                                           └───────────────────┘
