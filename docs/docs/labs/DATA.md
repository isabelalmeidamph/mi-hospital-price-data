# Michigan lab test prices, 2026: data dictionary

Two files feed the [interactive dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/labs/).

## `mi-lab-prices-2026.csv`

One row per lab test: the 1,035 codes in Blue Cross Blue Shield of Michigan's PPO (preferred provider organization) fee schedule for independent labs. All amounts are in dollars. A blank cell means the source posts no price for that test.

| Column | Meaning |
|---|---|
| `code` | CPT (Current Procedural Terminology) or HCPCS code. `36415` is the blood draw itself. |
| `test` | Test name. Quest's plain name where Quest prices the test; otherwise the insurer file's description, cut at 60 characters (marked …). |
| `bcbs_indep` | What the Blue Cross PPO pays independent labs, including Quest Diagnostics and Labcorp. They share one rate per test. |
| `bcbs_hosp` | Median dollar rate the Blue Cross PPO lists for hospital outpatient labs. |
| `medicare` | Medicare's 2026 Clinical Laboratory Fee Schedule rate, fourth quarter. |
| `hosp_com`, `hosp_com_n` | Typical hospital's commercial price: each hospital's median posted rate across its commercial plans, then the median across hospitals; and the number of hospitals. |
| `hosp_cash`, `hosp_cash_n` | Typical hospital's posted discounted cash price (median across hospitals), and the number of hospitals. |
| `quest_list` | Quest's price for patients without insurance, from its Indiana disclosure. |
| `quest_in_low`, `quest_in_high` | Quest's lowest and highest negotiated commercial rates for the test, from the same disclosure. |

**Sources:**
- Blue Cross Blue Shield of Michigan PPO in-network rate file, published December 1, 2026 under the federal Transparency in Coverage rule (bcbsm.com/mrf). The file was read as it downloaded and only lab codes were kept.
- CMS Clinical Laboratory Fee Schedule, 2026, fourth quarter.
- Michigan hospital price files posted through November 2026 under 45 CFR Part 180.
- Quest Diagnostics, "Indiana's 50 Most Shoppable Tests" pricing disclosure (July 2026). Indiana requires it; Michigan does not. Quest does not offer Cologuard, so that row has no Quest price.

## `mi-labs-complex-testing-2026.csv`

One row per Michigan lab certified for moderate- or high-complexity (non-waived) testing: 725 labs.

| Column | Meaning |
|---|---|
| `kind` | `hospital`, `independent`, `office` (doctor's office) or `other`, from the facility type in the registry |
| `name`, `city` | Lab name and city as registered |
| `tests_per_year` | Annual test volume the lab reports to CMS |

**Source:** CMS Provider of Services file, Clinical Laboratories (CLIA, the Clinical Laboratory Improvement Amendments), third quarter 2026. Active Michigan labs only.

## How the dashboard figures are calculated

- **List price multiple** = `quest_list` ÷ `bcbs_indep`. The card shows the median across the 46 tests with a Quest price.
- **Share of tests run** = the sum of `tests_per_year` by `kind`, divided by the total.
- **Draw-site access:** share of Michigan residents (Census ACS 2024 ZIP code population) within 10 straight-line miles of the nearest site in each network: JVHL (Joint Venture Hospital Laboratories), Quest patient service centers and partner sites, and Labcorp centers, compiled December 2026.

## Caveats

- These are contracted and posted prices, not paid claims. They don't show how often each lab or test is used.
- Quest's figures are from its Indiana contracts. Its Michigan contracts may differ.
- Labs and draw sites are placed at the center of their ZIP code. One lab with an unplaceable address is left out of the map.

Licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Please credit "Isabel Pereira de Almeida, MPH, Michigan Hospital Price Transparency Project."
