# Michigan hospital prices by service, 2026: data dictionary

Two files feed the [interactive dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/prices/).

## `mi-hospital-prices-by-service-2026.csv`

One row per hospital and service, for 14 common services. All amounts are in dollars. A blank cell means the hospital's file posts no dollar amount for that price.

| Column | Meaning |
|---|---|
| `code` | CPT (Current Procedural Terminology) code for outpatient services, or MS-DRG (Medicare Severity Diagnosis Related Group) for hospital stays |
| `service`, `group` | Plain-language service name and its group (Imaging, Procedures, Emergency, Hospital stays) |
| `hospital_id`, `hospital`, `city`, `county` | Hospital, its city and county (CMS Hospital General Information, November 2026) |
| `system` | Health system in the AHRQ (Agency for Healthcare Research and Quality) 2023 Compendium where available, otherwise from the hospital's name; `Independent or other` if neither. It may not reflect later mergers. |
| `commercial_median`, `commercial_plans` | The hospital's median dollar rate across its commercial plans, and the number of plans |
| `cash_price` | The hospital's posted discounted cash price |
| `medicare` | What Medicare would pay that hospital for the service, using its own wage index and payment adjustments |
| `commercial_pct_of_medicare` | `commercial_median` ÷ `medicare` × 100 |

## `mi-insurer-pct-medicare-by-service-2026.csv`

One row per service and insurer, where the insurer has rates at 8 or more hospitals.

| Column | Meaning |
|---|---|
| `code` | Service code, as above |
| `insurer` | Insurer, after payer names were cleaned and grouped. Blue Cross Blue Shield of Michigan (`BCBS of Michigan`) and Blue Care Network are kept separate. Different companies are never merged. |
| `hospitals` | Hospitals where the insurer posts a dollar rate for the service |
| `median_pct_of_medicare` | For each hospital, the insurer's median rate ÷ that hospital's Medicare price; then the median across hospitals |

## Method

- **Source:** each Michigan hospital's current machine-readable price file (45 CFR Part 180), loaded in November 2026.
- **Kept:** facility charges only. Professional (doctor) charges are left out, as are rows with billing modifiers and per-day inpatient rates.
- **Data-quality flags:** rows flagged during cleaning (placeholders, duplicates, boilerplate amounts, likely unit errors) are kept and labeled in the full database, but left out of these figures.
- **Medicare benchmark:**
    - Outpatient Prospective Payment System (October 2026) for outpatient services
    - Inpatient Prospective Payment System (fiscal year 2027) for hospital stays
    - Screening mammograms are paid under the physician fee schedule, so they have no hospital benchmark.
- **Cards and chart:** the dashboard's typical price and middle half are the median and the 25th–75th percentiles across hospitals of `commercial_median`.

## Caveats

- Posted prices are contracted rates, not paid claims, and are not weighted by how often each service is used.
- Many insurer contracts pay a percent of the hospital's billed charges. The dollar amounts shown are what the hospital posts for those contracts.
- Figures can differ slightly from earlier write-ups because hospital files are refreshed and the filters were applied the same way across all 14 services.

Licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Please credit "Isabel Pereira de Almeida, MPH, Michigan Hospital Price Transparency Project."
