# UK Banking Sector Financial & Capital Adequacy Analysis (FY2023–FY2025)

![Summary Dashboard Preview](dashboard-preview.png)

**[Download the Full Excel Model (`UK Banking Sector Analysis 2026.xlsx`)](https://github.com/YesKingDev/uk-banking-sector-analysis/raw/main/UK%20Banking%20Sector%20Analysis%202026.xlsx)**

A dynamic Excel comparative model evaluating profitability, capital resilience, liquidity buffers, and Bank Rate sensitivity across the UK's three largest domestic-focused banking groups: **Barclays PLC**, **NatWest Group plc**, and **Lloyds Banking Group plc**.

## Key Metrics Evaluated
- **Profitability & Margin:** Net Interest Income (£m), Total Income (£m), Operating Expenses (£m), Net Interest Margin (NIM %), and Return on Tangible Equity (RoTE %)
- **Prudential Resilience:** Common Equity Tier 1 (CET1) Capital Ratio (%) and Liquidity Coverage Ratio (LCR %)

## Model Structure
- **`Barclays`, `NatWest`, `Lloyds` Tabs:** Standardised FY2023–FY2025 historical data extracted directly from each institution's Annual Report and Accounts (all reported natively in £m for currency consistency).
- **`Summary_Dashboard` Tab:**
  - Interactive `INDEX/MATCH` year selector (`FY2023`, `FY2024`, `FY2025`) with dynamic peer averages.
  - **BoE Base Rate Sensitivity Table:** Stress-tests each bank's Net Interest Income across `-50 bps`, `-25 bps`, `0 bps` (Base Case), and `+25 bps` rate shock scenarios.

## Key Findings (FY2025)
- **Net Interest Margin:** Barclays led peers at **3.63%** (vs. Lloyds at **3.06%** and NatWest at **2.34%**, peer average **3.01%**).
- **Capital & Liquidity Buffers:** All three institutions maintained strong regulatory headroom, led by Barclays on CET1 (**14.30%**) and LCR (**170%**).
- **Return on Tangible Equity:** NatWest delivered the highest FY2025 RoTE at **19.20%** (vs. peer average **14.47%**).

## How to Use
1. Download `UK Banking Sector Analysis 2026.xlsx` using the link above (or clone the repository) and open it in Microsoft Excel.
2. Go to the `Summary_Dashboard` tab and select a reporting year (`FY2023`, `FY2024`, or `FY2025`) to update the comparative metrics and peer averages via `INDEX/MATCH`.
3. Review the **BoE Base Rate Sensitivity Table** to compare illustrative Net Interest Income movements across `-50 bps`, `-25 bps`, `0 bps` (Base Case), and `+25 bps` scenarios alongside the underlying `Barclays`, `NatWest`, and `Lloyds` data tabs.

## Disclaimer
This workbook is an independent financial analysis project built for educational and analytical demonstration purposes using data from each institution's published FY2023–FY2025 Annual Reports and Accounts. It does not constitute investment, legal, or regulatory advice, nor an official assessment by any Banking Group or Legal Entity.
