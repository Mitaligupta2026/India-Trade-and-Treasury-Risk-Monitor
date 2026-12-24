# India's Trade and Treasury Risk Monitor

## Project Overview

**India's Trade and Treasury Risk Monitor** is a Python-based analytical project that connects India's external economic position with corporate treasury risk, turning monthly trade, currency and liquidity data into clear monitoring signals.

### The Problem

India earns foreign currency through exports and owes it for imports. A widening trade gap and a weaker rupee can raise costs and complicate cash flow planning for businesses with unhedged foreign currency payments.

### Business Question

> How can India's trade, currency and external liquidity indicators be monitored together to support corporate treasury risk assessment?

### Scope

| Area | What is monitored |
|---|---|
| **Trade** | Merchandise and services exports, imports and balances |
| **Currency** | USD/INR movement and volatility |
| **Liquidity** | Foreign exchange reserves and import cover |
| **Macroeconomy** | Inflation, crude oil, repo rate and US Treasury yield |
| **Exposure** | A hypothetical unhedged USD 100,000 payable |

**Period covered:** April 2021 to November 2026 (68 months)

### Approach

**Validate data → Build indicators → Analyse trends → Stress-test exposure → Recommend actions**

### Headline Insights

- **Trade pressure:** November 2026 recorded the sample's largest monthly goods deficit, US$49.63 billion.
- **Rupee weakness:** Average USD/INR rose from 74.52 to 93.53.
- **Treasury impact:** A 5% rise in USD/INR from ₹94.04 adds ₹4,70,200 to the cost of the payable.

### Value of the Project

The monitor helps identify and measure exposure so that treasury teams can ask better questions about payment timing and hedging. It does not forecast exchange rates or replace company-specific cash flow analysis.
```markdown
## Project Objectives

**Primary objective:** To build a monitoring framework that links India's trade, currency and external liquidity indicators to corporate treasury risk assessment.

### Specific Objectives

| # | Focus area | Objective |
|---|---|---|
| 1 | **Trade performance** | Analyse merchandise and services exports, imports and trade balances |
| 2 | **Services offset** | Measure how far the services surplus offsets the merchandise deficit |
| 3 | **Currency risk** | Monitor USD/INR movements and volatility |
| 4 | **External liquidity** | Assess foreign exchange reserves and import cover |
| 5 | **Macroeconomic links** | Examine associations between currency movements and selected indicators |
| 6 | **Exposure modelling** | Estimate the INR impact of exchange rate shocks on a USD payable |
| 7 | **Monitoring** | Consolidate key indicators into a treasury risk dashboard |
```

## Data Sources

### Official sources

| Source | Publisher | Used as reference for |
|---|---|---|
| [DGCI&S Data Dissemination Portal](https://ftddp.dgciskol.gov.in/dgcis/) | DGCI&S, Ministry of Commerce and Industry | Merchandise trade |
| [Trade Intelligence and Analytics Portal](https://trade-analytics.commerce.gov.in/public/) | Department of Commerce | Trade trends, partners and commodities |
| [Database on Indian Economy (DBIE)](https://data.rbi.org.in/) | Reserve Bank of India | Services trade, exchange rates, reserves and rates |
| [Office of the Economic Adviser](https://eaindustry.nic.in/) | Ministry of Commerce and Industry | Wholesale Price Index (WPI) |
| [MoSPI](https://www.mospi.gov.in/) | Ministry of Statistics and Programme Implementation | Consumer Price Index (CPI) |
| [US Energy Information Administration](https://www.eia.gov/) | US Government | Brent crude price |
| [US Department of the Treasury](https://home.treasury.gov/) | US Government | US 10-year Treasury yield |

### Methodology reference

- [Comprehensive Guide for Current Statistics of the RBI Monthly Bulletin](https://rbi.org.in/scripts/PublicationsView.aspx?Id=24094), Reserve Bank of India

### Background reading

- ETCFO: *India Treasury Bill Auction: India Scraps Most Treasury Bill Sale as Government Cash Position Stays Comfortable*
- *What is treasury risk management? Risk types, strategies & solutions*

> **Data note:** These are reference sources. Not every value in the project dataset was obtained from them. Reserve, CPI and WPI values differ from published figures, and the import cover column is internally inconsistent.
