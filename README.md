# Green Asset Portfolio Pricing & Revenue Analysis

![Portfolio](https://img.shields.io/badge/Loan%20Book-%24444.92M%20(500%20Loans)-14323a)
![Methodology](https://img.shields.io/badge/Scoring-NACE%20Rev.%202%20%2B%20LSEG%20E--Score-1d6b57)
![Pricing](https://img.shields.io/badge/Net%20Pricing%20Surplus-%2B%24475.2K%2Fyr-0F766E)
![Transition](https://img.shields.io/badge/ECL%20Break--Even-44.56%20bps-0052CC)
![Standards](https://img.shields.io/badge/Alignment-IFRS%20S1%2FS2%20%7C%20Basel%20%7C%20KGFT%20%7C%20EU%20Taxonomy-3776AB)

> **Core Question:** *How can a commercial bank price environmental risk fairly across unrated Corporate, SME, and Retail borrowers—and fund a large-scale green transition book without eroding Net Interest Margins?*

An institutional sustainable finance analytics framework built for **Savannah Commercial Bank PLC** covering **500 commercial credit facilities ($444.92M total exposure)**[cite: 61, 62]. It maps **4-digit NACE Rev. 2 economic activity codes** to **re-normalized LSEG Environmental materiality weights** (`Emission`, `Innovation`, `Resource Use`), prioritizes sectors by **PCAF/GHG Protocol emissions mitigation leverage**, simulates **self-funding ESG-linked loan pricing** (`+100 bps` surcharge vs. `-50 bps / -100 bps` green discounts), and quantifies the **true balance sheet economics** of upgrading a **$346.93M transition finance book** using **greenium funding savings** and **Expected Credit Loss (ECL) provisioning reductions**[cite: 61, 62, 63, 66, 70].

---

## Business Value

Commercial banks face mounting supervisory pressure to measure climate risk across unrated SMEs and align lending with green taxonomies—without sacrificing profitability. This framework delivers executive-ready value across **Risk, Finance/ALCO, and Sustainable Finance**:

* **Eliminates SME ESG data gaps without greenwashing:** Anchors unrated borrowers to auditable **4-digit NACE Rev. 2 codes** and re-normalized LSEG materiality weights, ensuring consistent environmental scoring across both rated corporates and unrated local enterprises[cite: 62, 63].
* **Protects Net Interest Margins (NIM) via self-funding pricing:** Demonstrates that a risk-proportionate **+100 bps** surcharge on lagging sectors (`+$977.8K/yr`) fully cross-subsidizes **-50 bps to -100 bps green discounts** for high-performing borrowers—leaving a **+$475.2K/yr net revenue surplus** even at the aggressive `-100 bps` tier[cite: 66, 67, 68].
* **Turns transition finance into a balance-sheet profit lever:** Shows that pairing **75 bps green liability funding ("greenium")** with just **44.56 bps of ECL risk reduction** makes a **$346.93M transition discount program** completely cost-neutral, unlocking **+$188.8K to +$1.92M/yr** in net economic profit at 50–100 bps de-risking[cite: 70, 71].
* **Focuses capital where emissions impact is highest:** Separates unit materiality from portfolio-scale impact—showing **Agriculture** (`$67.85M` exposure) delivers **$10.56M in absolute emissions mitigation leverage** (over 6× Hospitality)[cite: 65].

---

## Data Flow & Analytical Architecture

```text
+──────────────────────────────────────────────────────────────────────────────+
| 1. PORTFOLIO & TAXONOMY INPUTS                                               |
|    • 500 Commercial Credit Facilities ($444.92M exposure)                    |
|    • Corporate (124 | $323.6M) • SME (286 | $91.6M) • Retail (90 | $29.7M)   |
|    • 4-Digit NACE Rev. 2 Codes + LSEG E-Pillar Weights                       |
+──────────────────────────────────────┬───────────────────────────────────────+
                                       │
                                       ▼
+──────────────────────────────────────────────────────────────────────────────+
| 2. RE-NORMALIZED ENVIRONMENTAL SCORING ENGINE                                |
|    Borrower E-Score = [(Emission×w_E + Innovation×w_I + Resource×w_R)]       |
|                       / (w_E + w_I + w_R)   [Weights sum to 1.00 per NACE]   |
+──────────────────────────────────────┬───────────────────────────────────────+
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        ▼                              ▼                              ▼
+───────────────────+       +──────────────────────+       +───────────────────+
| 3A. SECTOR        |       | 3B. ESG-LINKED       |       | 3C. TRANSITION    |
| MATERIALITY &     |       | RISK PRICING         |       | FINANCE & ECL     |
| LEVERAGE          |       | (+100 bps lagging /  |       | SENSITIVITY       |
| (100 - E-Score)   |       | -50 & -100 bps green)|       | $346.93M book     |
| × (w_E + w_R)     |       | Self-funding check   |       | + 75 bps greenium |
+─────────┬─────────+       +──────────┬───────────+       +─────────┬─────────+
          └────────────────────────────┼─────────────────────────────┘
                                       ▼
+──────────────────────────────────────────────────────────────────────────────+
| 4. EXECUTIVE & PRUDENTIAL OUTPUTS                                            |
|    • Baseline Yield: $41.19M (9.26% Wtd)  • Net Surplus: +$475.2K/yr (-100bp)|
|    • Top 5 Agri Transition Targets ($22.78M) • ECL Break-Even: 44.56 bps     |
|    • Aligned with IFRS S1/S2, Basel, KGFT, EU Taxonomy, PCAF, TNFD & GRI     |
+──────────────────────────────────────────────────────────────────────────────+
```

---

## Key Headline Metrics

| Metric | Value | Context |
| :--- | :---: | :--- |
| **Total Portfolio Exposure** | **$444.92M** | 500 loans (Corporate $323.6M, SME $91.6M, Retail $29.7M) |
| **Portfolio Weighted E-Score** | **50.77** | Corporate leads at 51.31; SME 49.43; Retail 48.98 (Simple mean: 50.00) |
| **Baseline Annual Interest Revenue** | **$41.19M** | 9.26% weighted average yield |
| **Low-ESG Surcharge (+100 bps)** | **+$977.8K / yr** | 118 loans ($97.78M) in Agriculture & Public Infrastructure |
| **Net Pricing Surplus (-50 bps / -100 bps)** | **+$726.5K / +$475.2K** | Self-funds 43 green loans ($50.26M) scoring ≥ 70.0 |
| **Transition Book ($346.93M, 402 loans)** | **44.56 bps** | Exact ECL provisioning savings needed to break even (with 75 bps greenium) |

---

## Core Analytical Findings

### 1. Segment Environmental Baseline & Mitigation Leverage
* **Segment performance:** Corporate facilities anchor **72.74%** of exposure (`$323.61M`) with a **51.31** exposure-weighted E-Score, whereas SMEs (`286` loans, `49.43`) and Retail (`90` loans, `48.98`) sit below the `50.0` threshold[cite: 64].
* **Sector leverage:** While **Hospitality** ranks #1 on unit materiality (`46.46` index), **Agriculture** (`$67.85M` exposure, `+40.0 pt` gap) delivers **$10.56M** in absolute emissions mitigation leverage, followed by **Public Infrastructure** (`$6.85M`)[cite: 65].

<img width="869" height="258" alt="image" src="https://github.com/user-attachments/assets/9aec5224-52f4-4558-8c85-05ebd2c8caa4" />

### 2. Self-Funding ESG-Linked Pricing Scenarios

| Component | Loans | Exposure | Scenario A (-50 bps Green) | Scenario B (-100 bps Green) |
| :--- | :---: | :---: | :---: | :---: |
| **Low-ESG Surcharge (+100 bps)** *(Agri & Infra)* | 118 | $97.78M | +$977,845.33 | +$977,845.33 |
| **Real Estate Green Discount** *(E-Score ≥ 70.0)* | 21 | $30.22M | -$151,099.03 | -$302,198.07 |
| **Transport Green Discount** *(E-Score ≥ 70.0)* | 22 | $20.04M | -$100,207.52 | -$200,415.04 |
| **Net Annual Revenue Surplus** | **161** | **$148.05M** | **+$726,538.78 / yr** | **+$475,232.22 / yr** |

<img width="887" height="374" alt="image" src="https://github.com/user-attachments/assets/f1988fbe-3ead-4836-aaeb-daa1ef261b7c" />

### 3. Transition Finance Economics & ECL Sensitivity (`$346.93M` Book)
Upgrading all **402 moderate-scoring facilities** (`E-Score 40.0–69.0`) creates a `-$4.15M/yr` nominal rate concession, offset by **+$2.60M/yr in green liability funding savings (`75 bps` greenium)** and ECL provisioning reductions[cite: 68, 70]:

| ECL Savings Rate | Annual ECL Savings | Funding Greenium (75 bps) | Nominal Concession | True Net Economic Uplift |
| :--- | :---: | :---: | :---: | :---: |
| **25 bps** *(Conservative)* | +$867.3K | +$2.60M | -$4.15M | -$678.5K |
| **44.56 bps** *(Break-Even)* | **+$1.55M** | **+$2.60M** | **-$4.15M** | **$0.00** |
| **50 bps** *(Base Commercial)* | +$1.73M | +$2.60M | -$4.15M | +$188.8K |
| **100 bps** *(Strong Transition)* | +$3.47M | +$2.60M | -$4.15M | +$1.92M |
| **150 bps** *(Full Green Resilience)* | +$5.20M | +$2.60M | -$4.15M | +$3.66M |

---

## Regulatory, Prudential & Taxonomy Alignment

Every analytical module is mapped to eleven global and Kenyan frameworks[cite: 72]:

* **IFRS S1 & S2** — Enterprise sustainability risk connectivity, governance, climate metrics, and internal risk pricing[cite: 73].
* **Basel Climate Principles** — Climate risk governance, credit risk segmentation, and internal capital adequacy[cite: 73].
* **Kenya Green Finance Taxonomy (KGFT) & EU Taxonomy** — Technical screening criteria and green lending eligibility across NACE Rev. 2 sectors[cite: 73].
* **PCAF & GHG Protocol** — Financed emissions accounting and Scope 1, 2, and 3 (Category 15) baseline targeting[cite: 65, 73].
* **IFC Performance Standards & Equator Principles** — Borrower-level E&S due diligence and corrective action plans for agribusiness and infrastructure[cite: 73].
* **TNFD & GRI Standards** — Nature-related risk dependencies and broader stakeholder impact reporting[cite: 73].

---

## Governance Note

Risk surcharges (`+100 bps`) should be applied as a **risk-pricing benchmark** rather than an automatic penalty—anchored in borrower-level E&S due diligence, repayment capacity, and transition readiness, paired with **sustainability-linked loan step-downs** and **blended transition finance**[cite: 72].

---

## Author

**Nicholas Musau** — Lead, Sustainable Finance & Climate Risk Portfolio Analytics Unit | Google Developer Expert (Earth Engine)  
[LinkedIn](https://linkedin.com/in/nicholas-musau)
