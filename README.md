# bank-credit-sector-growth-monitor
🏦 End-to-end Indian Banking &amp; Credit Analytics monitor built on official RBI datasets (Jul 2025 – May 2026) and SCB macro-prudential benchmarks (FY23–FY25). Features Python/Pandas verification, sectoral &amp; sub-sector decomposition, NBFC/gold-loan risk flags, and an interactive Excel dashboard for Credit Strategy Committees.
# 🏦 Bank Credit Sector Growth Monitor & Indian Banking Resilience Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-1B365D?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Verification-007A78?style=flat-square&logo=pandas&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-Interactive%20Dashboard-217346?style=flat-square&logo=microsoft-excel&logoColor=white)
![Data Source](https://img.shields.io/badge/Source-Reserve%20Bank%20of%20India-D9822B?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-MBA%20Finance%20%7C%20Banking%20Analytics-475569?style=flat-square)

> **Total credit growth hides which sectors actually drive it.** This project builds a reproducible, audit-verified **Sectoral Bank Credit Monitor** using official **Reserve Bank of India (RBI)** statistics to help a bank's Credit Strategy Committee separate *portfolio size* from *growth velocity*, flag sub-sector concentration risks, and contextualize credit expansion within India's broader macro-prudential banking cycle.

---

## 🎯 Business Problem & Decision Context

Aggregate non-food credit growth routinely masks sharp divergences across economic sectors, wholesale funding channels, and retail loan products. A large sector may be expanding steadily while a smaller sub-sector accelerates rapidly due to regulatory arbitrage or classification shifts.

This repository delivers an end-to-end **Banking & Credit Analytics** workflow designed for **Credit Risk Analysts, ALM Teams, and Credit Strategy Committees** to answer:
1. **Exposure vs. Momentum:** Which major sectors hold the largest credit share, and which drive incremental annual expansion?
2. **Sub-Sector Outliers:** What hidden drivers sit beneath headline Services and Personal Loan growth?
3. **Data Lineage & Reconciliation:** Do independently computed YoY growth rates reconcile cleanly against RBI-published figures?
4. **Macro-Prudential Resilience:** How do NIM compression (EBLR repricing), multi-decade low NPAs, digital payment evolution (UPI), bank fraud trends, and RBI stress tests shape the 2025–2027 banking outlook?

---

## 📊 Executive Snapshot (Verified RBI Data)

### 1️⃣ Sectoral Credit Monitor — As of 31 May 2026 *(RBI Handbook Table 168 & Bulletin Table 15)*

| Principal Sector | May 2025 (₹ Cr) | May 2026 (₹ Cr) | 1-Yr Addition (₹ Cr) | RBI YoY (%) | 4-Sector Share (%) | Share of 4-Sector Increment (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Personal Loans** | 60,80,166 | 70,15,041 | 9,34,875 | 15.4% | **34.51%** | 31.2% |
| **Services** | 50,20,623 | 60,45,176 | 10,24,553 | **20.4%** | 29.74% | **34.2%** |
| **Industry (MSE, Med, Large)** | 39,33,612 | 46,23,904 | 6,90,292 | 17.5% | 22.75% | 23.1% |
| **Agriculture & Allied** | 22,98,802 | 26,41,484 | 3,42,682 | 14.9% | 13.00% | 11.5% |
| **Four-Sector Subtotal (SIBC)** | **1,73,33,203** | **2,03,25,605** | **29,92,402** | **17.26%*** | **100.00%** | **100.0%** |
| **All Non-Food Credit (Headline)** | **1,82,16,796** | **2,13,78,960** | **31,62,164** | **17.4%** | — | — |

*\*Calculated from four-sector SIBC subtotal. Headline Section-42 non-food credit covers all Scheduled Commercial Banks (SCBs), whereas SIBC sectoral returns cover select banks (~95% of non-food credit), creating a documented 4.93% coverage gap.*

### 2️⃣ Broader Indian Banking Resilience — FY 2022–23 to FY 2024–25 *(RBI Annual Report & FSR)*

- 💰 **Balance Sheet & Profit:** SCB consolidated assets reached **₹312.18 lakh crore** (+28.37% vs. Mar 2023); FY25 net profit rose **+52.42%** to **₹4,01,180 crore**.
- 🛡️ **Asset Quality & Capital:** Gross NPA dropped to a multi-decade low of **2.2%** (NNPA **0.5%**) by March 2025, backed by **17.4% CRAR** and **14.6% CET1**.
- 🧪 **RBI Stress Test Resilience (FSR June 2025):** Across **46 major SCBs** projected through March 2027, **zero banks** breach the 9.0% CRAR or 5.5% CET1 minimums even under severe adverse shocks (GNPA rising to 5.3%–5.6%; CRAR remaining at 14.2%–14.6%).
- 📉 **NIM & EBLR Risk:** NIM compressed by **~20 bps** in FY25 due to term-deposit repricing lags and softer CASA (**37.40%**); EBLR-linked floating loans create near-term margin sensitivity during repo rate-cut cycles.
- 🚨 **Bank Fraud Divergence (FY25):** Reported cases fell **34% YoY** to **23,953** (dominated by high-frequency card/internet frauds at ~₹520 cr), while total value jumped ~3× to **₹36,014 crore** (driven by advances/loan frauds and 122 reclassified legacy cases).
- 📱 **UPI Transformation (FY23–FY25):** Volume surged **+122.0%** (83.71B → **185.87B** transactions) and value grew **+87.4%** (₹139.1L cr → **₹260.6L cr**), reducing average ticket size from **₹1,662 to ₹1,402** due to micro-merchant QR adoption (65.8 crore QRs).

---

## 🔍 Key Analytical Findings

1. **Size vs. Speed Divergence:** Personal Loans remain the largest balance (₹70.15 lakh crore), but Services led growth (+20.4% YoY) and incremental credit addition (+₹10.25 lakh crore).
2. **NBFCs Drove Over Half of Services Growth:** Bank lending to NBFCs jumped **+33.7% YoY** (₹15.62L cr → ₹20.88L cr), contributing **51.4%** of Services' entire annual increase. Excluding NBFCs, Services grew **14.4%**, slower than Personal Loans (15.4%).
3. **Gold-Jewellery Loans Doubled (+105.5% YoY) — With a Crucial Caveat:** Gold loans surged from ₹2.50L cr to ₹5.14L cr following RBI's Nov 2023 unsecured risk-weight hike and rising gold prices, while Credit Cards slowed to **+1.3%** and Consumer Durables contracted **-2.6%**. However, RBI footnotes flag a **May 2024 bank reclassification** of agricultural loans into gold loans, requiring validation before treating 105.5% as purely organic growth.
4. **Data Audit Caught a Real Denominator Error:** Independent Pandas verification confirmed **0 duplicates**, **0 missing balances**, and **≤0.05 pp** rounding variance against RBI YoY rates (mean variance: **0.0217 pp**). It also corrected an earlier draft calculation that divided four-sector increments by all-SCB non-food credit (summing to 94.6%) instead of the four-sector subtotal (restoring exact 100.0% additivity).

---

## 🗂️ Repository Structure

```text
bank-credit-sector-growth-monitor/
├── README.md                                          # Project overview, findings & reproducibility guide
├── requirements.txt                                   # Python dependencies (pandas, numpy, matplotlib, seaborn)
├── data/
│   ├── raw/                                           # Immutable RBI source extracts (do not overwrite)
│   ├── processed/
│   │   └── RBI_Credit_Monitor_Consolidated_Final.csv  # Verified 451-row × 14-col analytical panel
│   └── source_register.csv                            # Official RBI URLs, table numbers & metadata
├── notebooks/
│   └── Bank_Credit_Sector_Growth_Monitor.ipynb        # 72-cell Colab notebook (QA, EDA, Charts & Verification)
├── outputs/
│   ├── charts/                                        # High-DPI publication-ready visuals (PNG)
│   ├── tables/                                        # Ranked sector, sub-sector & increment share exports
│   └── validation/                                    # YoY reconciliation & QA audit logs
├── dashboard/
│   └── Bank_Credit_Growth_Dashboard.xlsx              # Multi-sheet interactive Excel dashboard with slicers
└── docs/
    ├── Harshil_Budhiraja_MBA_Finance_Project.docx     # Complete 18-page MBA Finance analytical report
    └── Bank_Credit_Sector_Growth_Monitor_7_pages.pdf  # Executive visual presentation deck
- **Environment:** Google Colab / Jupyter Notebook (`.ipynb`)
- **Language:** Python
- **Core Workflow:** Data ingestion & cleaning → YoY & percentage-point growth calculations → Cross-verification → Visualization & credit-monitoring dashboard
