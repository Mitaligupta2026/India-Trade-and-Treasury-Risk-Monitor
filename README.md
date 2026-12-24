# India's Trade and Treasury Risk Monitor

> **An integrated macro-to-micro risk monitoring framework linking India's official trade, inflation, and sovereign money-market indicators to corporate treasury decision-making.**

---

## 📌 Project Overview

**India's Trade and Treasury Risk Monitor** bridges the gap between fragmented macroeconomic/trade data portals and actionable corporate treasury risk management. By synthesizing official data from Indian monetary, statistical, and commerce authorities alongside established treasury risk frameworks, this project demonstrates how external trade imbalances, domestic price pressures, and sovereign liquidity signals transmit into corporate foreign exchange (FX), interest rate, and liquidity risks.

---

## 🎯 Objectives

1. **Unify Fragmented Data Sources:** Map the institutional mandates of India's core economic, trade, and monetary portals (RBI, MoSPI, OEA, DGCIS, TIA Portal, and sovereign T-Bill auction reporting).
2. **Trace Macro-to-Treasury Transmission:** Establish clear causal links from merchandise trade deficits, inflation divergence (CPI vs. WPI/PPI), and T-Bill yield movements to corporate cash flows, borrowing costs, and margin pressure.
3. **Enforce Data Governance:** Account for methodological nuances—including provisional-to-final revisions, release lags, and base-year transitions (such as the 2022–23 WPI series)—before triggering treasury alerts.
4. **Build an Actionable Risk Playbook:** Translate macro signals into concrete corporate treasury controls across cash visibility, FX hedging, cash flow forecasting, and liquidity management.

---

## 📊 Verified Data Sources

| Institution / Source | Portal / Publication | Role in the Monitor |
| :--- | :--- | :--- |
| **Reserve Bank of India (RBI)** | [Official Website](https://rbi.org.in) | Tracks policy rates (Repo: `6.00%`, SDF: `5.75%`, MSF: `6.25%`), reserve ratios (CRR: `3.00%`, SLR: `18.00%`), FBIL reference FX rates (`INR/USD: 92.9061` as of Dec 23, 2026), lending/deposit rates (Overnight MCLR: `7.85%–8.20%`), Money Market Call Rates (`4.80%–6.35%`), and G-Sec/T-Bill benchmarks. |
| **Department of Commerce** | [Trade Intelligence & Analytics (TIA) Portal](https://trade-analytics.commerce.gov.in/public) | Provides multi-dimensional trade analytics across `217+` trading partners (`93%` global coverage), `57` FTA partners, and `11,700+` HS8 commodities (`87%` trade coverage) with historical data since 2016. |
| **DGCIS** | [Foreign Trade Data Dissemination Portal](https://ftddp.dgciskol.gov.in/dgcis/) | Underlying official source for India's merchandise trade; provides free principal commodity-level data and granular 8-digit foreign trade records for registered user groups. |
| **MoSPI** | [Official Statistics of India](https://www.mospi.gov.in/) | Publishes headline macroeconomic indicators including CPI inflation (`6.17%` in Nov 2026), real GDP growth (`7.9%` in Q2 FY 2026-27), and PLFS unemployment (`4.7%` in Nov 2026). |
| **Office of the Economic Adviser (OEA)** | [OEA Portal (DPIIT)](https://eaindustry.nic.in/) | Publishes the Wholesale Price Index (WPI), Producer Price Index (PPI) for goods and services, Index of Core Industries (ICI), Advance Release Calendars, and linking factors for the `2022-23` WPI base-year series (effective June 2026). |
| **ETCFO / Reuters** | [India Treasury Bill Auction Report](https://cfo.economictimes.indiatimes.com/news/policy) | Tracks short-term sovereign borrowing signals—highlighting how the RBI rejected longer-tenor T-Bill bids and raised only `₹26.25B` of a planned `₹230B` via 91-day notes at `6.1077%` due to a comfortable government cash position. |
| **Nomentia** | [Treasury Risk Management Guide](https://www.nomentia.com/blog/treasury-risk-management) | Provides the corporate treasury taxonomy (liquidity, market, operational, and counterparty risks) and mitigation strategies (cash visibility, FX hedging, forecasting, and TMS adoption). |
| **RBI DBIE & Publications** | RBI DBIE / Publications Portals | Included in the institutional architecture for macro/monetary time-series and policy publications *(note: captured URL snapshots contained minimal/error-page content and require direct portal access for live series extraction)*. |

---

## 🔗 NotebookLM Link

* **NotebookLM Workspace:** [India's Trade and Treasury Risk Monitor — NotebookLM Workspace](https://notebook.google.com/notebook/1c559f9d-3df9-4961-a463-107f7f170568?artifactId=d791af4c-843c-4b96-b572-60421e4bba9d)

---

## 🛠️ Tools Used

* **NotebookLM:** Central source-grounding workspace used to index all 9 verified portals/articles and generate structured study, visual, and defense artifacts (Knowledge Map, Audio Overview, Infographic, Interactive Report, Flashcards, Quiz, Video Explainer, and Slide Deck).
* **Gemini:** Used for source-grounded synthesis, multi-portal cross-referencing, and generating structured analytical deliverables.
* **ChatGPT:** Used for ideation, structuring analytical frameworks, and refining corporate treasury risk scenarios.
* **Claude:** Used for drafting, critiquing technical arguments, and polishing documentation and presentation narratives.

---

## 🔍 Key Findings

1. **Concentrated Trade & Import Dependencies:**
   * According to TIA/DGCIS data (FY 2026-27 YTD), India's top export commodities—petroleum products, electronic goods, drugs & pharmaceuticals, and engineering goods—account for **57%** of total exports, while top imports (crude/petroleum products, gold, and electronic goods) account for **34%** of imports.
   * Bilateral imbalances with major import partners such as **China** (`$11.37B` exports vs. `$80.36B` imports) and **Russia** (`$2.39B` exports vs. `$47.29B` imports) contrast with export-heavy corridors like the **USA** (`$50.79B` exports vs. `$32.68B` imports), creating asymmetric FX and supply-chain exposures.
2. **Divergent Price Signals & Base-Year Transitions:**
   * Tracking both **MoSPI (CPI at 6.17%)** and **OEA (WPI/PPI)** is essential because consumer inflation and wholesale/producer input costs do not move in lockstep.
   * OEA's transition to the **2022–23 WPI base-year series** (effective June 2026) requires analysts to apply official **linking factors** when comparing against the 2011–12 series to avoid false trend breaks.
3. **Sovereign Cash Management & Short-Term Yield Pressures:**
   * While T-Bill yields jumped **55 to 68 basis points** during the quarter, the RBI's decision to scrap most of a `₹230B` T-Bill auction (accepting only `₹26.25B` in 91-day bills at `6.1077%`) signaled that a comfortable government cash position can temporarily cap sovereign short-term yield spikes.
4. **Integrated Corporate Risk Exposure:**
   * Macro shifts rarely hit in isolation: currency depreciation (`INR/USD at 92.9061`), input price volatility, and short-term rate repricing (`MCLR 7.85%–8.20%`) compound **market risk** and **liquidity risk** simultaneously across corporate P&Ls.

---

## 💡 Recommendations

* **Centralize Cash Visibility:** Replace manual multi-bank spreadsheets with automated, centralized cash-visibility workflows or a **Treasury Management System (TMS)** to eliminate reporting lags and errors.
* **Adopt Layered FX Risk Controls:** Combine **natural hedging** (aligning revenues and supplier currencies), **contractual FX adjustment clauses** in long-term trade deals, **forward exchange contracts** for committed exposures, and **currency options** where upside flexibility justifies the premium.
* **Integrate Macro Signals into Cash Flow Forecasting:** Embed market risk factors, seasonality, and short-term sovereign/money-market benchmarks (91-day T-Bill cut-offs, Call Rates, MCLR) into rolling cash flow forecasts to anticipate funding shortfalls or surpluses early.
* **Enforce Source & Revision Governance:** Always cross-check provisional vs. final releases using official Advance Release Calendars (OEA/MoSPI) and apply official linking factors across base-year revisions before adjusting hedge ratios.

---

## 👤 Individual Contribution

> *Customize the bullets below to reflect your specific role in the team:*

* **[Your Name / Role]:** Curated and verified official Indian macro, trade, and treasury sources (`RBI`, `MoSPI`, `OEA`, `DGCIS`, `TIA Portal`, `ETCFO`, and `Nomentia`) inside NotebookLM.
* Designed the analytical architecture linking external trade imbalances and domestic inflation to corporate treasury risk controls.
* Engineered prompts and validated outputs across **Gemini, ChatGPT, Claude, and NotebookLM** to ensure zero-hallucination, source-grounded accuracy.
* Reviewed and compiled the final knowledge artifacts (slide deck, interactive report, flashcards, quiz, and documentation).

---

## 🧠 Skills Acquired

* **Macro-to-Micro Financial Analysis:** Translating sovereign trade balances, CPI/WPI inflation, and money-market yield curves into corporate FX, interest rate, and liquidity risk metrics.
* **Official Data Governance:** Navigating Indian statistical and trade portals (`DGCIS`, `TIA`, `MoSPI`, `OEA`, `RBI`), handling provisional-to-final revisions, and applying base-year linking factors.
* **Corporate Treasury Risk Management:** Structuring FX hedging strategies (forwards, options, natural hedges), cash flow forecasting, and liquidity monitoring frameworks.
* **Multi-LLM Research & Verification:** Leveraging **NotebookLM, Gemini, ChatGPT, and Claude** in a disciplined, citation-backed workflow for executive and academic-grade financial reporting.
```
