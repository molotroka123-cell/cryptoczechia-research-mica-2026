# Methodology — CC-RES-2026-01 (Version 2.0)

**Correction · 23 December 2026.** The text below preserves the 11 December edition. For citations use the [revised paper and full correction note](https://cryptoczechia.com/articles/cryptoczechia-research-01-empirical-analysis-czech-crypto-market-mica-2026/). The 3 December snapshot counted 202 register entries listing Czechia. It did not establish which providers served Czech customers. The 12 domestic entries included 11 authorisations and one bank notification. The assumed 7% ATM fee lacks a documented source. The cost ratios are model outputs and cannot establish actual market price differences.

---

**Publication ID:** `CC-RES-2026-01` (Version 2.0)  
**Publisher:** CryptoCzechia Research Lab / TRENDEDGE s.r.o., Prague  
**Tariff Snapshot Date:** 10 December 2026  
**CASP Register Snapshot Date:** 3 December 2026 (`lastDataUpdate: 2026-12-03`)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## 1. Research Design & Scope
This empirical study benchmarks the five-year pre-tax Total Cost of Ownership (TCO) of retail Bitcoin exposure for Czech residents across four market channels (9 named venues, 13 analytical fee-tier rows) following the expiration of the Czech MiCA transitional period on 1 July 2026.

## 2. Regulatory Register Accounting
- **ČNB Transition Totals:** Official ČNB disclosures report **251** applications and notifications processed during the transition and **11** domestic entities holding direct Czech CASP authorisation by 1 July 2026.
- **Active Post-Transition Supply (`data/casps.json`, `lastDataUpdate: 2026-12-03`):** Derived from **CASP Tracker (`https://casptracker.eu`, CC BY 4.0)** based on ESMA MiCA interim registers:
  - **12** direct Czech CASPs (the 11 authorised by 30 June 2026 + *Partners Banka, a.s.* authorised 29 July 2026).
  - **190** active EU-passported CASPs authorised in other Member States and notified for CZ.
  - **202** total active CASPs serving Czechia (2 entries with an `endDate` are excluded).

## 3. Baseline Model Parameters (10 December 2026)
- **Portfolio Sizes (`P`):** `CZK 100,000` and `CZK 500,000`.
- **Holding Horizon (`T`):** `5 years` (exceeding the Czech 3-year time-test threshold).
- **Hardware Wallet (`C_hw`):** `CZK 1,990` (Czech retail benchmark for Trezor Safe 3; `CZK 0` for regulated ETPs).
- **Bitcoin On-Chain Network Fee (`C_net`):** `CZK 150` per transaction, incurred **twice** (`2 × 150 = CZK 300`) for withdrawal to self-custody and return deposit to venue at liquidation (`CZK 0` for ETPs).
- **Fiat Exit Fee (`C_exit`):** `CZK 75` for Coinmate CZK domestic withdrawal; `CZK 0` for venues with free SEPA/CZK payouts.
- **FX Conversion (`f_fx`):** Applied **twice** (round-trip CZK→EUR on entry and EUR→CZK on exit):
  - `0.00%` for direct CZK rails (Coinmate, Anycoin, Simplecoin, Prague ATM).
  - `0.20%` per leg (`0.40%` round-trip) for SEPA EUR exchanges via multi-currency/fintech FX.
  - `0.30%` per leg (`0.60%` round-trip) for EUR brokerage ETP accounts.
- **ETP Annual TER (`TER_k`):**
  - CoinShares Physical BTC: `0.15%` p.a. (`0.7478%` 5-year compounded).
  - 21Shares Bitcoin Core (Blended): `0.10%` promotional waiver for `0.56` years (~6.7 months through mid-2027) + `0.21%` contractual for `4.44` years (`0.985%` 5-year compounded).
  - 21Shares Bitcoin Core (Contractual): `0.21%` p.a. (`1.0456%` 5-year compounded).
  - Fidelity Physical BTC: `0.25%` p.a. (`1.2438%` 5-year compounded).

## 4. Mathematical Equations
### 4.1 Additive Linear Approximation
```
TCO_5y_add (%) = f_in + s_in + 2*f_fx
                 + ((2*C_net + C_exit + C_hw) / P) * 100
                 + (1 - Prod_k((1 - TER_k)^dt_k)) * 100
                 + f_out + s_out
```

### 4.2 Exact Multiplicative Wealth-Retention Model (Primary Metric)
```
W_end = [((P * (1 - f_fx) * (1 - f_in - s_in) - C_net)
          * Prod_k((1 - TER_k)^dt_k) - C_net)
         * (1 - f_out - s_out) * (1 - f_fx)] - C_exit - C_hw

TCO_5y_mult (%) = (1 - W_end / P) * 100
```

## 5. Reproducibility
All outputs can be independently verified by opening `CC-RES-2026-01_v2.0_Calculations.xlsx` (live Excel formulas on sheets `TCO_Model_v2`, `Sensitivity_Breakeven`, and `CASP_Registry_Snapshot`) or executing `python tools/build_research_package_01.py` against `cc-res-2026-01-tco-dataset.csv`.
