# Prompt Engineering Log – Group

**India’s Trade and Treasury Risk Monitor**

## 1. Project overview

This log documents the use of ChatGPT and Google Gemini during the development of a monthly trade and treasury risk monitoring project. It records the progression from variable selection and data sourcing to dataset preparation, financial analysis, scenario modelling and notebook presentation. The prompts are professionally refined versions of the interactions, not verbatim transcripts.

The project examines India’s merchandise and services trade, exchange-rate movements and their implications for foreign-currency exposure. The analysis is intended to support a treasury monitoring dashboard and an illustrative FX sensitivity model.

## 2. Verification approach

Verification is separated into source validation, numerical validation and presentation checks. The examples below demonstrate the methods using hypothetical figures. They do not establish that the actual dataset or notebook has been independently audited. Source and execution checks remain to be completed against the final files.

Coverage clarification: April 2021 to November 2026 inclusive contains 68 months. If exactly 60 monthly observations are required ending in November 2026, the start date must be December 2021. The final dataset and notebook should use one consistent range.

## 3. ChatGPT prompt log

### Prompt 1: Identification of relevant variables

**Objective :**  Establish the analytical scope and select financially meaningful variables.

> **REFINED PROMPT**
>
> I am developing India’s Trade and Treasury Risk Monitor. Suggest relevant variables for analysing merchandise and services trade, trade balances, USD/INR movements and treasury risk. For each variable, explain its financial relevance, unit, frequency and analytical use.

**Refinement :**  The request was narrowed from general economic indicators to variables directly connected to trade and FX exposure.

**Verification :**  Check that each variable supports at least one objective. Merchandise exports and imports support the goods balance; USD/INR supports currency exposure analysis. Exclude variables with no defined use or reliable measurement.

### Prompt 2: Dataset structure and collection methodology

**Objective :**  Define a consistent monthly framework before collecting data.

> **REFINED PROMPT**
>
> Develop a dataset structure and collection methodology for 60 months of official historical data with calculated indicators. Specify variable definitions, units, frequency, sources, formulas and missing-data treatment. Explain how the data will support trade and treasury analysis.

**Refinement :**  The request was expanded to cover data definitions and collection rules, not just a list of columns.

**Verification :**  Reconcile the date range with the requested observation count. For example, December 2021–November 2026 gives 60 months; April 2021–November 2026 gives 68. Check that all sources can be aligned to monthly frequency.

### Prompt 3: Dataset generation and source identification

**Objective :**  Obtain a machine-readable dataset with traceable inputs.

> **REFINED PROMPT**
>
> Generate the dataset in downloadable CSV format using the approved variables. Identify the source of each raw series and distinguish calculated indicators from source observations. Make it suitable for Google Colab.

**Refinement :**  Source documentation was requested alongside the data to improve traceability.

**Verification :**  Check that the CSV opens with one header row and consistent columns. Trace selected observations back to the named publication and table. A source name alone is not proof that a value was obtained from it.

### Prompt 4: Dataset formatting and arrangement

**Objective :**  Make the dataset suitable for time-series analysis.

> **REFINED PROMPT**
>
> Arrange variables horizontally as column headings, with one row per month in chronological order. Use consistent dates, numerical formats and units. Ensure the structure supports filtering and visualisation in Google Colab.

**Refinement :**  The required orientation was clarified after ambiguity about rows and columns.

**Verification :**  Confirm that observation_date is unique and sorted. For the April 2021–November 2026 range, expect 68 monthly rows, excluding the header. Check for missing months and duplicate dates.

### Prompt 5: Google Colab code generation

**Objective :**  Prepare reproducible data-loading and inspection steps.

> **REFINED PROMPT**
>
> Generate Python code for Google Colab to import the dataset, inspect dimensions and data types, identify missing values and duplicates, and prepare dates and numerical columns for analysis. Label and comment each step.

**Refinement :**  The request was made more specific by defining the initial inspection tasks.

**Verification :**  Run the notebook from a fresh runtime. Inspect df.shape, df.dtypes, df.isna().sum() and duplicated dates. Confirm that N/A is treated as missing rather than zero and that numeric columns are not stored as text.

### Prompt 6: Hypothetical dataset creation

**Objective :**  Build a coherent illustrative dataset where historical values are unavailable.

> **REFINED PROMPT**
>
> Create a hypothetical monthly dataset from April 2021 to November 2026 using the specified variables. Calculate derived indicators consistently, use appropriate units and mark unavailable values as N/A. Ensure realistic relationships across trade and FX variables. Clearly distinguish hypothetical assumptions from verified historical data.

**Refinement :**  The scope shifted from official-only observations to an illustrative dataset. This requires explicit disclosure and separate source documentation.

**Verification :**  Illustrative test: exports of USD 35,000 million and imports of USD 50,000 million imply a merchandise balance of −USD 15,000 million. Recalculate every derived balance and investigate inconsistent rows. Do not label simulated values as official observations.

### Prompt 7: Removal of an unnecessary variable

**Objective :**  Simplify the working dataset without altering the remaining data.

> **REFINED PROMPT**
>
> Remove the column data_vintage_status while retaining all other variables, observations and calculations. Keep the distinction between hypothetical and official data documented separately.

**Refinement :**  The instruction was restricted to a single column removal.

**Verification :**  Compare the before-and-after column lists and row counts. The only removed column should be data_vintage_status. Verify that remaining values are unchanged and maintain a separate source and assumptions table.

### Prompt 8: Source documentation

**Objective :**  Establish variable-level traceability.

> **REFINED PROMPT**
>
> Provide a source documentation table for each variable, including institution, publication or series, link, unit, frequency, calculation formula and whether it is official, derived or hypothetical. Do not attribute simulated values to official sources.

**Refinement :**  The request moved from a general source list to a variable-level record.

**Verification :**  Open the cited publication and confirm the series definition, date, unit and value. For calculated variables, document the inputs and formula. If a source cannot be verified, mark it as unverified rather than assigning it to an institution.

### Prompt 9: Dataset analysis and visualisation

**Objective :**  Interpret trade and FX trends and communicate treasury implications.

> **REFINED PROMPT**
>
> Analyse the dataset for export and import trends, merchandise and services balances, and USD/INR movements. Suggest visualisations, highlight the most important series and annotate significant turning points. Develop a hypothetical FX sensitivity model and treasury dashboard. Distinguish observed changes from possible economic explanations.

**Refinement :**  The prompt linked visual emphasis and turning-point annotations to financial interpretation.

**Verification :**  Recalculate balances and percentage changes; check chart units and dates. Identify the turning point using a stated measure, such as the largest monthly change. Verify any economic explanation using an appropriate dated source; do not infer causation from the chart alone.

### Prompt 10: Project introduction

**Objective :**  Establish the financial purpose of the project.

> **REFINED PROMPT**
>
> Write a professional introduction for India’s Trade and Treasury Risk Monitor as a Google Colab text cell. Explain the purpose of the project, the relevance of trade and exchange-rate movements, and the role of treasury monitoring. Keep technical dataset details for a later section.

**Refinement :**  The introduction was separated from data methodology and code.

**Verification :**  Check that the introduction describes only the analyses actually performed. Avoid implying that national trade balances directly measure an individual company’s cash flow or exposure.

### Prompt 11: Google Colab notebook structure

**Objective :**  Organise the analysis in a reproducible sequence.

> **REFINED PROMPT**
>
> Structure the notebook using the provided reference framework. Begin with the project introduction, followed by dataset overview, source documentation, loading, inspection, preparation and analysis. Use clear Markdown and Python cells and include relevant sources.

**Refinement :**  The sequence was clarified so that data inspection precedes advanced analysis.

**Verification :**  Run all cells in order from a fresh runtime. Confirm that imports, file loading, transformations and charts work without relying on variables created outside the notebook. Check that narrative conclusions match the outputs.

### Prompt 12: Project structure and analytical workflow

**Objective :**  Improve continuity and keep the notebook focused on the project.

> **REFINED PROMPT**
>
> Keep the notebook exclusively focused on India’s Trade and Treasury Risk Monitor. Avoid generic academic labels. Organise the workflow from project background and data preparation to trade analysis, FX sensitivity and treasury monitoring. Explain each analytical step and its result.

**Refinement :**  Generic project labels were removed and the analytical workflow was made explicit.

**Verification :**  Map each section to a project objective. Confirm that the dashboard uses the prepared dataset and that interpretations follow the actual calculations, rather than generic claims.

### Prompt 13: Research-based introduction and treasury perspective

**Objective :**  Strengthen the research foundation and financial relevance.

> **REFINED PROMPT**
>
> Write a detailed, research-supported introduction explaining how trade flows and currency movements relate to treasury risk, cash flows and financial planning. Use credible sources aligned with the dataset. Keep the project introduction separate from the dataset methodology and generate the structured Google Colab notebook.

**Refinement :**  The treasury risk perspective and research requirements were made explicit.

**Verification :**  Verify that references support the statements cited. Distinguish national macroeconomic indicators from company-specific exposure. For example, a weaker rupee can increase the INR cost of an unhedged USD payable, but the actual effect depends on contracts and hedging.

### Prompt 14: Notebook formatting and readability

**Objective :**  Improve presentation without changing the analysis.

> **REFINED PROMPT**
>
> Improve notebook typography, headings, spacing and table structure. Make dataset summaries and analytical outputs easy to read while preserving the existing content, calculations and interpretations. Do not change the underlying dataset.

**Refinement :**  The scope was limited to presentation changes.

**Verification :**  Compare the original and formatted notebook outputs. Confirm that row counts, calculations and chart data remain unchanged. Check that table headings, units and labels are legible and consistent.

## 4. Google Gemini prompt log

### Prompt 1: Identification of official data sources

**Objective :**  Identify potential official sources for trade and exchange-rate series.

> **REFINED PROMPT**
>
> I am working on India’s Trade and Treasury Risk Monitor. Identify freely accessible official sources for monthly merchandise exports and imports, services trade and USD/INR rates. Include petroleum and non-petroleum trade where available. Specify historical coverage, frequency and how to export data into Excel or CSV.

**Refinement :**  The request specified data categories, source quality and download requirements.

**Verification :**  Open each suggested portal and verify the actual series, coverage and download options. Treat suggested sources as leads until the relevant table or series has been confirmed.

### Prompt 2: Dataset consolidation and calculation methodology

**Objective :**  Align multiple sources into a consistent monthly dataset.

> **REFINED PROMPT**
>
> Using potential sources such as TIA/TRADESTAT for merchandise, RBI for services and RBI or FBIL for USD/INR, outline the raw tables needed, monthly date alignment, balance formulas and exchange-rate averaging. Explain how to prepare the data for trend analysis and hypothetical FX sensitivity testing.

**Refinement :**  The request focused on consistent dates, units, frequencies and calculation methods.

**Verification :**  Check that the sources use compatible definitions and units. For daily FX data, compute the monthly average from available valid daily observations and document the method. Verify that trade balances use exports minus imports and that the combined balance does not double-count components.

## 5. Numerical validation and scenario tests

The following are worked hypothetical examples of the checks that should be applied to the final dataset. They are not actual observations from India’s trade series.

| Test | Illustrative inputs | Expected result |
| --- | --- | --- |
| Merchandise balance | Exports 35,000; imports 50,000 (USD million) | 35,000 − 50,000 = −15,000 USD million |
| Services balance | Exports 28,000; imports 16,000 (USD million) | 28,000 − 16,000 = 12,000 USD million |
| Combined balance | Goods −15,000; services +12,000 (USD million) | −15,000 + 12,000 = −3,000 USD million |
| Monthly FX change | Previous 83.00; current 84.00 INR per USD | (84 ÷ 83 − 1) × 100 = 1.20% approximately; INR depreciated against USD |
| FX payable sensitivity | Unhedged USD 100,000 payable; rate moves from 83 to 84 INR/USD | INR cost rises from ₹8,300,000 to ₹8,400,000: additional ₹100,000 |

The FX example assumes a fixed USD payable, no hedge and no fees. It measures the change in INR cost, not a forecast of actual company losses. A receivable would have the opposite cash-flow direction.

## 6. Verification record and limitations

The worked examples above demonstrate arithmetic consistency. The following checks require the final dataset, source publications and notebook. Record the actual result after completing each check; do not mark a check as passed without evidence.

| Check | Evidence to record |
| --- | --- |
| Historical source accuracy | Publication, table/series, period and sampled values checked |
| Coverage and uniqueness | First and last month, row count, missing months and duplicate count |
| Derived indicators | Recalculated balances and FX changes; discrepancies, if any |
| Missing data and assumptions | Missing-value treatment; list of hypothetical variables and assumptions |
| Notebook execution | Fresh runtime execution result and any corrected errors |
| Interpretation and charts | Chart units, turning-point calculation and supporting source for economic explanations |

## 7. AI-use declaration

The group used ChatGPT and Google Gemini to support the development of India’s Trade and Treasury Risk Monitor. ChatGPT assisted with variable selection, dataset structure, hypothetical data preparation, Python code, analytical workflow, visualisation planning and notebook presentation. Google Gemini assisted with identifying potential official data sources and planning the consolidation of trade and exchange-rate series.

AI-generated outputs were treated as working material rather than authoritative evidence. The log includes illustrative checks for trade balances, exchange-rate changes and FX sensitivity. Hypothetical values and scenario assumptions must be distinguished from official historical observations. Independent verification completed by the group: [insert the sources, calculations and notebook checks actually completed]. The group is responsible for the final submitted work and its accuracy.
