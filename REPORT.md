# E-Commerce Performance & Margin Dashboard Suite — Analytical Report

## 1. Executive Summary
This report presents a comprehensive commercial, operational, and customer analytics study for an e-commerce retail business, developed as an interactive 5-dashboard suite (`1200x800`, *Entire View*) on **Tableau Public** and packaged in `E-Commerce Performance & Margin Dashboard Suite.twbx`.

The objective of the project is to evaluate revenue scale, profitability, profit margin efficiency, discount impact, order fulfillment dynamics, and customer demographics/retention to support data-driven pricing, promotional, and assortment decisions.

> **Data & Methodology Note:** Due to GitHub's 25 MB file size limit, the raw source file is excluded from this repository; the full cleaned dataset is embedded directly within the published Tableau Public workbook and `.twbx` extract. All monetary metrics are reported in `$M` and percentages in `%` formatted to 1 decimal place.

---

## 2. Dashboard Architecture (5 Views)

### Dashboard 01 — Customer Overview
* **Focus:** Demographic profile and satisfaction baseline across the active customer base (`Count of Customer Master`).
* **Key Visuals & Breakdown:**
  * **Customer Rating by Gender & Loyalty Status:** Compares average customer ratings (`3.64`–`3.79`) across *Loyal*, *New*, and *Returning* cohorts segmented by *Female*, *Male*, and *Non-Binary* customers.
  * **Customers by Age Band:** Ranks customer volume across six age brackets, led by `35-44` (`4,442`), `25-34` (`4,413`), and `55-64` (`4,380`), with `18-24` (`3,057`) representing the smallest cohort.
  * **Customers by Gender:** Shows a balanced core split between *Male* (`48.13%`) and *Female* (`47.94%`), alongside *Non-Binary* (`3.93%`).

### Dashboard 02 — Customer Retention & Value
* **Focus:** Customer Lifetime Value (CLV), repeat purchasing behavior, and order frequency across customer segments.
* **Key Questions Addressed:**
  * Which age bands and loyalty tiers generate the highest Customer Lifetime Value?
  * How do repeat buyer rates and order frequency vary across customer cohorts?

### Dashboard 03 — Sales & Order Overview
* **Focus:** Top-line revenue trajectory, order volume, and fulfillment status performance.
* **Key Questions Addressed:**
  * How do Net Sales (`$M`), Profit (`$M`), and Order Quantity evolve over time?
  * What share of orders is completed versus pending, returned, or cancelled?

### Dashboard 04 — Discount & Margin Analysis
* **Focus:** Relationship between discounting intensity (`Discount Amount`) and realized profitability (`Profit Margin %`).
* **Key Questions Addressed:**
  * At what discount thresholds does margin compression accelerate?
  * Which product categories absorb discounts profitably versus eroding net profit?

### Dashboard 05 — Category Performance & Margin
* **Focus:** Cross-category comparison of revenue scale (`Net Sales ($M)`), absolute profit (`Profit ($M)`), and margin efficiency (`Profit Margin % = SUM(Profit) / SUM(Net Sales)`).
* **Key Visuals & Breakdown:**
  * **Net Sales vs. Profit by Category:** Side-by-side comparison highlighting high-revenue categories versus high-profit contributors.
  * **Profit Margin % Ranking:** Ranks categories by relative profitability to separate volume drivers from margin leaders.
  * **Category Size & Margin Treemap:** Maps category revenue scale (box size) against profit margin intensity (color gradient).

---

## 3. Key Takeaways & Commercial Recommendations
* **Protect Margin Against Over-Discounting:** Establish category-specific discount caps where `Profit Margin %` drops below target thresholds, shifting promotions from blanket discounts to targeted bundles.
* **Differentiate Category Strategy (Volume vs. Margin):** Treat high-revenue/lower-margin categories as traffic and acquisition anchors while prioritizing high-margin categories in homepage placement and cross-sell flows.
* **Target Core & Emerging Age Cohorts:** Focus retention and loyalty programs on the `25-44` and `45-64` core revenue segments while designing tailored onboarding journeys to lift conversion and retention in the `18-24` segment (`3,057` customers).
* **Monitor Cohort Experience Gaps:** Track satisfaction variations across loyalty and demographic segments (such as the `3.64` rating among *New – Female* customers versus `3.79` among *New – Non-Binary* customers) to identify friction points in early customer journeys.

---

## 4. Limitations & Next Steps
* **Limitations:** Historical transactional records reflect past pricing and promotional structures without external competitive pricing benchmarks or customer acquisition cost (CAC) attribution.
* **Next Steps:** Incorporate marketing spend and CAC data to compute net contribution margin by channel, build parameterized what-if discount simulators in Tableau, and automate data preparation pipelines in Python (`pandas`).
