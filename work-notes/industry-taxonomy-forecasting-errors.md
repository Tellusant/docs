# 6-Industry Taxonomy & Forecasting Error Loss Framework (87 Mapped Companies)

## Executive Summary

To evaluate how **forecasting errors translate into monetary losses** across your dataset (**87 mapped companies**, including Heineken), raw NAICS-based groupings were consolidated into **6 standard, economically cohesive industry cohorts**. By merging Media & Telecom into Technology to form a unified **Tech, Media & Telecom (TMT)** cohort, this structure eliminates the bloated "Other" bucket completely, fixes legacy NAICS misclassifications, and groups companies by the **shared financial mechanism** through which forecasting errors hit their P&L and balance sheet.

### Summary of the 6 Industry Cohorts

| # | Industry Group | Company Count | % of Dataset | Primary Forecasting Error Mechanism | Where Monetary Loss Appears |
|---|---|---:|---:|---|---|
| 1 | **Tech, Media & Telecom (TMT)** | 22 | 25.3% | **Capacity, Subscriber & Adoption Forecasting:** Over-building server, network, or content capacity relative to user adoption, ad spend, or IT cycles. | Unabsorbed fixed R&D/cloud infrastructure costs, content impairment charges, subscriber acquisition overruns, and chip inventory gluts. |
| 2 | **Consumer & Retail** | 21 | 24.1% | **Demand & Inventory Forecasting:** Over-forecasting seasonal/SKU demand or misjudging price elasticity. | Excess inventory markdowns, obsolescence write-downs, stockouts, and gross margin compression. |
| 3 | **Healthcare & Pharma** | 16 | 18.4% | **Utilization & Pipeline Forecasting:** Under-estimating medical care utilization (payers) or clinical/patent cliff timing (pharma/medtech). | Medical Loss Ratio (MLR) spikes for health insurers; stranded R&D/commercialization spend for drug & device makers. |
| 4 | **Industrials, Autos & Transport** | 13 | 14.9% | **Cycle, Fleet & Input-Cost Forecasting:** Misjudging freight/passenger load factors, EV demand, or raw material/fuel costs. | Idle factory/aircraft capacity, unhedged fuel/commodity spikes, and dealer incentives. |
| 5 | **Financial Services** | 10 | 11.5% | **Credit & Interest-Rate Forecasting:** Under-estimating default rates or misjudging yield-curve shifts. | Provision for credit losses (loan charge-offs) and net interest margin (NIM) compression. |
| 6 | **Energy & Utilities** | 5 | 5.7% | **Commodity Price & Load Forecasting:** Misjudging oil/gas price spreads or weather-driven power demand. | Refining margin squeezes, hedging losses, and unrecovered fuel/generation costs. |
| — | **Total** | **87** | **100.0%** | — | — |

---

## Key Classification Decisions & Rationale

### 1. Consolidating to 6 Groups via Tech, Media & Telecom (TMT)
* **Tech, Media & Telecom (`TMT` — 22 companies):** Combining pure-play tech (`GOOGL`, `AMZN`, `AMD`, `AAPL`, `AVGO`, `CSCO`, `DELL`, `IBM`, `INTC`, `META`, `MSFT`, `NVDA`, `ORCL`, `QCOM`, `CRM`), media/streaming (`DIS`, `NFLX`, `SKYD`), and telecom/cable (`T`, `CHTR`, `CMCSA`, `VZ`) reflects institutional TMT benchmarking. All 22 companies share high upfront fixed-cost leverage (R&D, data centers, 5G/fiber infrastructure, or studio content) paired with low marginal delivery costs—meaning top-line adoption or subscriber forecasting misses trigger sharp operating-margin compression.
* **Consumer & Retail (21 companies):** Merges traditional Consumer Goods and Retail (`COST`, `HD`, `KR`, `LOW`, `TGT`, `TJX`, `WMT`) while reassigning **Procter & Gamble (`PG`)** out of Pharma (where it landed due to its `325` chemical NAICS prefix) and incorporating **Heineken (`HEIA`)**.

### 2. Reclassifying Specific Borderline Companies
* **Abbott Laboratories (`ABT`) → Healthcare & Pharma:** Since spinning off AbbVie in 2013, Abbott operates primarily as a MedTech and Diagnostics company (~48% Medical Devices, ~20% Diagnostics, ~19% Nutrition, ~12.5% Established Pharma). Renaming "Pharma" to **Healthcare & Pharma** accommodates Abbott alongside Thermo Fisher Scientific (`TMO`), HCA Healthcare (`HCA`), and pure-play drugmakers.
* **All 5 Health Insurers (`CI`, `CVS`, `ELV`, `HUM`, `UNH`) → Healthcare & Pharma:** While insurers are contractual financial institutions in broad economic theory, pure-play U.S. health insurers are driven by medical care utilization, clinical cost trends, and CMS reimbursement rather than interest-rate spreads or credit defaults. Unifying all five in **Healthcare & Pharma** keeps medical-cost forecasting errors together and prevents splitting Humana (formerly in "Other") from its peers.
* **Berkshire Hathaway (`BRK.B`) → Financial Services:** Standard GICS classifies Berkshire Hathaway under Financials, anchored by its massive Property & Casualty (P&C) insurance float (GEICO, Gen Re). Moving it out of "Other" places it in **Financial Services** alongside traditional banks and payment networks.
* **Airlines & Automakers (`AAL`, `DAL`, `UAL`, `F`, `GM`, `TSLA`) → Industrials, Autos & Transport:** Pulling airlines and automakers out of Consumer Goods and pairing them with heavy machinery, defense, chemicals, and freight (`CAT`, `DE`, `MMM`, `DD`, `RTX`, `FDX`, `UPS`) groups capital-intensive, cyclical fleet/manufacturing businesses together.

### 3. Analytical Watch-Outs for Forecasting Loss Modeling
* **Amazon (`AMZN`):** Placed in **Tech, Media & Telecom** due to AWS and digital media profit drivers, though its physical fulfillment and retail inventory forecasting errors mirror Walmart (`WMT`) and Target (`TGT`). Consider flagging `AMZN` in sensitivity checks.
* **Payers vs. Drugmakers inside Healthcare & Pharma:** Because the 16-company group contains both 5 managed-care payers (where errors hit Medical Loss Ratios) and 11 pharma/medtech/provider firms (where errors hit R&D/inventory/utilization), consider tracking sub-group medians alongside group averages.
* **Berkshire Hathaway (`BRK.B`) Outlier Check:** Because Berkshire consolidates P&C insurance, freight rail (BNSF), and utilities, monitor whether its aggregate dollar losses skew the 10-company **Financial Services** cohort.

---

## Complete Company Industry Mapping Table

| # | Ticker | Company | Previous Group | Proposed Industry Group (6-Group Model) |
|---:|---|---|---|---|
| 1 | **MMM** | 3M | Other | **Industrials, Autos & Transport** |
| 2 | **BUD** | AB InBev | CG | **Consumer & Retail** |
| 3 | **ABT** | Abbott Laboratories | Other | **Healthcare & Pharma** |
| 4 | **ABBV** | AbbVie | Pharma | **Healthcare & Pharma** |
| 5 | **GOOGL** | Alphabet | Tech | **Tech, Media & Telecom** |
| 6 | **AMZN** | Amazon | Tech | **Tech, Media & Telecom** |
| 7 | **AAL** | American Airlines | CG | **Industrials, Autos & Transport** |
| 8 | **AXP** | American Express | Finance | **Financial Services** |
| 9 | **AMD** | AMD | Tech | **Tech, Media & Telecom** |
| 10 | **AMGN** | Amgen | Pharma | **Healthcare & Pharma** |
| 11 | **AAPL** | Apple | Tech | **Tech, Media & Telecom** |
| 12 | **T** | AT&T | Other | **Tech, Media & Telecom** |
| 13 | **BAC** | Bank of America | Finance | **Financial Services** |
| 14 | **BRK.B** | Berkshire Hathaway | Other | **Financial Services** |
| 15 | **BMY** | Bristol-Myers Squibb | Pharma | **Healthcare & Pharma** |
| 16 | **AVGO** | Broadcom | Tech | **Tech, Media & Telecom** |
| 17 | **COF** | Capital One | Finance | **Financial Services** |
| 18 | **CAT** | Caterpillar | Other | **Industrials, Autos & Transport** |
| 19 | **CHTR** | Charter | Other | **Tech, Media & Telecom** |
| 20 | **CVX** | Chevron | Other | **Energy & Utilities** |
| 21 | **CI** | Cigna | Finance | **Healthcare & Pharma** |
| 22 | **CSCO** | Cisco | Tech | **Tech, Media & Telecom** |
| 23 | **CL** | Colgate-Palmolive | CG | **Consumer & Retail** |
| 24 | **KO** | Coca-Cola | CG | **Consumer & Retail** |
| 25 | **CMCSA** | Comcast | Other | **Tech, Media & Telecom** |
| 26 | **STZ** | Constellation Brands | CG | **Consumer & Retail** |
| 27 | **COST** | Costco | Retail | **Consumer & Retail** |
| 28 | **CVS** | CVS Health | Finance | **Healthcare & Pharma** |
| 29 | **DE** | Deere | Other | **Industrials, Autos & Transport** |
| 30 | **DELL** | Dell | Tech | **Tech, Media & Telecom** |
| 31 | **DAL** | Delta Air Lines | CG | **Industrials, Autos & Transport** |
| 32 | **DIS** | Disney | CG | **Tech, Media & Telecom** |
| 33 | **DUK** | Duke Energy | Other | **Energy & Utilities** |
| 34 | **DD** | DuPont | Other | **Industrials, Autos & Transport** |
| 35 | **ELV** | Elevance | Finance | **Healthcare & Pharma** |
| 36 | **LLY** | Eli Lilly | Pharma | **Healthcare & Pharma** |
| 37 | **ET** | Energy Transfer | Other | **Energy & Utilities** |
| 38 | **XOM** | Exxon Mobil | Other | **Energy & Utilities** |
| 39 | **FDX** | FedEx | Other | **Industrials, Autos & Transport** |
| 40 | **F** | Ford | CG | **Industrials, Autos & Transport** |
| 41 | **GM** | General Motors | CG | **Industrials, Autos & Transport** |
| 42 | **GILD** | Gilead Sciences | Pharma | **Healthcare & Pharma** |
| 43 | **HCA** | HCA Healthcare | Other | **Healthcare & Pharma** |
| 44 | **HEIA** | Heineken | New (#88) | **Consumer & Retail** |
| 45 | **HD** | Home Depot | Retail | **Consumer & Retail** |
| 46 | **HUM** | Humana | Other | **Healthcare & Pharma** |
| 47 | **IBM** | IBM | Tech | **Tech, Media & Telecom** |
| 48 | **INTC** | Intel | Tech | **Tech, Media & Telecom** |
| 49 | **JNJ** | J&J | Pharma | **Healthcare & Pharma** |
| 50 | **JPM** | JPMorgan Chase | Finance | **Financial Services** |
| 51 | **KHC** | Kraft Heinz | CG | **Consumer & Retail** |
| 52 | **KR** | Kroger | Retail | **Consumer & Retail** |
| 53 | **LOW** | Lowe's | Retail | **Consumer & Retail** |
| 54 | **MAR** | Marriott | CG | **Consumer & Retail** |
| 55 | **MA** | Mastercard | Finance | **Financial Services** |
| 56 | **MCD** | McDonald's | CG | **Consumer & Retail** |
| 57 | **MRK** | Merck | Pharma | **Healthcare & Pharma** |
| 58 | **META** | Meta | Tech | **Tech, Media & Telecom** |
| 59 | **MSFT** | Microsoft | Tech | **Tech, Media & Telecom** |
| 60 | **MDLZ** | Mondelez | CG | **Consumer & Retail** |
| 61 | **TAP** | Molson Coors | CG | **Consumer & Retail** |
| 62 | **NFLX** | Netflix | CG | **Tech, Media & Telecom** |
| 63 | **NEE** | NextEra Energy | Other | **Energy & Utilities** |
| 64 | **NKE** | Nike | CG | **Consumer & Retail** |
| 65 | **NVDA** | Nvidia | Tech | **Tech, Media & Telecom** |
| 66 | **ORCL** | Oracle | Tech | **Tech, Media & Telecom** |
| 67 | **PG** | P&G | Pharma | **Consumer & Retail** |
| 68 | **PEP** | PepsiCo | CG | **Consumer & Retail** |
| 69 | **PFE** | Pfizer | Pharma | **Healthcare & Pharma** |
| 70 | **PM** | Philip Morris | CG | **Consumer & Retail** |
| 71 | **QCOM** | Qualcomm | Tech | **Tech, Media & Telecom** |
| 72 | **RTX** | RTX | Other | **Industrials, Autos & Transport** |
| 73 | **CRM** | Salesforce | Tech | **Tech, Media & Telecom** |
| 74 | **SCHW** | Charles Schwab | Finance | **Financial Services** |
| 75 | **SKYD** | Skydance | CG | **Tech, Media & Telecom** |
| 76 | **TGT** | Target | Retail | **Consumer & Retail** |
| 77 | **TSLA** | Tesla | CG | **Industrials, Autos & Transport** |
| 78 | **TMO** | Thermo Fisher | Other | **Healthcare & Pharma** |
| 79 | **TJX** | TJX | Retail | **Consumer & Retail** |
| 80 | **UAL** | United Airlines | CG | **Industrials, Autos & Transport** |
| 81 | **UNH** | UnitedHealth | Finance | **Healthcare & Pharma** |
| 82 | **UPS** | UPS | Other | **Industrials, Autos & Transport** |
| 83 | **USB** | US Bancorp | Finance | **Financial Services** |
| 84 | **VZ** | Verizon | Other | **Tech, Media & Telecom** |
| 85 | **V** | Visa | Finance | **Financial Services** |
| 86 | **WMT** | Walmart | Retail | **Consumer & Retail** |
| 87 | **WFC** | Wells Fargo | Finance | **Financial Services** |
