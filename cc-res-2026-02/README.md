# Crypto in Five Central and Eastern European Countries Under MiCA: Licences, Taxes and Ownership (CC-RES-2026-02)

## Which version should I cite?

The [current web edition](https://cryptoczechia.com/articles/cryptoczechia-research-02-crypto-five-cee-countries-mica-licences-taxes-ownership-2026/) credits **Roman Belkov (Procházka)** and **Kostiantyn Bunkovskyi**. It uses the [22 December 2026 ESMA snapshot](https://cryptoczechia.com/assets/data/CC-RES-2026-02_esma_CASPS_2026-12-22.csv).

> Belkov, R., & Bunkovskyi, K. (2026). *Crypto in Five Central and Eastern European Countries Under MiCA: Licences, Taxes and Ownership*. CryptoCzechia Research, CC-RES-2026-02, version 2.0, 22 December 2026. [Full study](https://cryptoczechia.com/articles/cryptoczechia-research-02-crypto-five-cee-countries-mica-licences-taxes-ownership-2026/)

The citation file and DOI badge at the repository root refer to **CC-RES-2026-01**, a separate study.

## Reproducing the earlier figures

The files below accompany the 16 December edition. They retain the original [10 December ESMA snapshot](CC-RES-2026-02_esma_CASPS_2026-12-10.csv). To compare the two dates, use the same country filter and counting method for each file. A count of rows can differ from a count of distinct identifiers. A newly listed host country alone does not establish when a provider started serving customers there.

## Files from the 16 December 2026 edition

- `CC-RES-2026-02-paper-EN.md` — full English text of the study: CASP licensing, crypto taxation, crypto-ATM infrastructure and ownership/search-interest indicators across Czechia, Slovakia, Poland, Romania and Bulgaria under MiCA.
- `CC-RES-2026-02_indicators.csv` — country indicator dataset behind the study (population, adoption and market indicators for the five countries, with source URLs and access dates).
- `CC-RES-2026-02_esma_CASPS_2026-12-10.csv` — snapshot of ESMA's interim MiCA register of crypto-asset service providers (CASPs), as of 10 December 2026.
- `CC-RES-2026-02_exchange_pairs_2026-12-15.json` — exchange trading-pair status snapshot fetched 15 December 2026 (Binance local-currency pairs in CZK/PLN/RON and other exchanges).
- `CC-RES-2026-02_count_casps.py` — Python script that counts home and host-state CASP records in the ESMA register extract, used to reproduce the licensing figures in the study.
