# Crypto in Five Central and Eastern European Countries Under MiCA: Licences, Taxes and Ownership (CC-RES-2026-02)

## Which version should I cite?

The [current web edition](https://cryptoczechia.com/articles/cryptoczechia-research-02-crypto-five-cee-countries-mica-licences-taxes-ownership-2026/) credits **Roman Belkov (Procházka)** and **Kostiantyn Bunkovskyi**. It uses the [22 December 2026 ESMA snapshot](https://cryptoczechia.com/assets/data/CC-RES-2026-02_esma_CASPS_2026-12-22.csv).

> Belkov, R., & Bunkovskyi, K. (2026). *Crypto in Five Central and Eastern European Countries Under MiCA: Licences, Taxes and Ownership*. CryptoCzechia Research, CC-RES-2026-02, version 2.0, 22 December 2026. [Full study](https://cryptoczechia.com/articles/cryptoczechia-research-02-crypto-five-cee-countries-mica-licences-taxes-ownership-2026/)

The citation file and DOI badge at the repository root refer to **CC-RES-2026-01**, a separate study.

## Reproducing the earlier figures

The files below accompany the 16 December edition. They retain the original [10 December ESMA snapshot](CC-RES-2026-02_esma_CASPS_2026-12-10.csv). To compare the two dates, use the same country filter and counting method for each file. A count of rows can differ from a count of distinct identifiers. A newly listed host country alone does not establish when a provider started serving customers there.

### Comparing the two snapshots without double counting

For Czechia on 22 December, the blank-end filter gives **12 domestic rows and 194 inbound rows**. EUWAX AG appears twice under the same identifier. Counting each key once gives **205**, up from **202** on 10 December. This change does not establish that three new Czech licences were issued.

The archived script's `distinct LEI` column counts inbound identifiers **before** the blank-end filter. To reproduce the totals below, apply the filter first and combine domestic and inbound rows before deduplicating. Read each country separately. A provider can appear in several countries.

| Country | 10 Dec distinct keys | 22 Dec distinct keys | Change |
| --- | ---: | ---: | ---: |
| Czechia | 202 | 205 | +3 |
| Slovakia | 192 | 195 | +3 |
| Poland | 195 | 199 | +4 |
| Romania | 189 | 193 | +4 |
| Bulgaria | 188 | 191 | +3 |

**Two limits on interpretation.** In both files, Payhound Limited has its name in the end-date field. The blank-end rule excludes it without establishing that its authorisation ended. Bifinance EOOD has no LEI, so the example uses its name as a fallback key. These are counts of distinct register keys, not independently verified licences.

Save both CSVs linked above in the same directory and run this Python 3 example there. It prints the December day, country, domestic rows, inbound rows and distinct keys.

```python
import csv, re

for day in ("10", "22"):
    filename = f"CC-RES-2026-02_esma_CASPS_2026-12-{day}.csv"
    with open(filename, encoding="utf-8-sig", newline="") as f:
        rows = list(csv.DictReader(f))
    for country in ("CZ", "SK", "PL", "RO", "BG"):
        home, host = [], []
        for r in rows:
            if r["ac_authorisationEndDate"].strip():
                continue
            codes = re.findall(r"(?<![A-Za-z])[A-Z]{2}(?![A-Za-z])", r["ac_serviceCode_cou"])
            if r["ae_homeMemberState"].strip() == country:
                home.append(r)
            elif country in codes:
                host.append(r)
        keys = {r["ae_lei"].strip() or r["ae_lei_name"].strip() for r in home + host}
        assert "" not in keys
        print(day, country, len(home), len(host), len(keys))
```

## Files from the 16 December 2026 edition

- `CC-RES-2026-02-paper-EN.md` — full English text of the study: CASP licensing, crypto taxation, crypto-ATM infrastructure and ownership/search-interest indicators across Czechia, Slovakia, Poland, Romania and Bulgaria under MiCA.
- `CC-RES-2026-02_indicators.csv` — country indicator dataset behind the study (population, adoption and market indicators for the five countries, with source URLs and access dates).
- `CC-RES-2026-02_esma_CASPS_2026-12-10.csv` — snapshot of ESMA's interim MiCA register of crypto-asset service providers (CASPs), as of 10 December 2026.
- `CC-RES-2026-02_exchange_pairs_2026-12-15.json` — exchange trading-pair status snapshot fetched 15 December 2026 (Binance local-currency pairs in CZK/PLN/RON and other exchanges).
- `CC-RES-2026-02_count_casps.py` — Python script that counts home and host-state CASP records in the ESMA register extract, used to reproduce the licensing figures in the study.
