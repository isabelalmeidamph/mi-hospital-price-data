# GLP-1 drug data

Data behind the [GLP-1 dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/glp1/). All dollar amounts are **before manufacturer rebates**.

## mi-medicaid-glp1-by-quarter-2018-2026.csv

Michigan Medicaid GLP-1 (glucagon-like peptide-1 receptor agonist) prescriptions and spending by drug and quarter, first quarter of 2018 through second quarter of 2026.

| Column | Description |
|---|---|
| year | Calendar year |
| quarter | Calendar quarter (1–4) |
| drug | Brand name. "Victoza/liraglutide" includes generic liraglutide; "Other" is Byetta, Bydureon, Soliqua and Xultophy |
| use_type | "Weight loss brand" (Wegovy, Zepbound, Saxenda) or "Diabetes brand" (all others). This is the drug's labeled use, not the reason it was prescribed |
| prescriptions | Number of prescriptions (pharmacy fills) |
| amount_reimbursed_before_rebates | Total amount Medicaid reimbursed pharmacies, federal and state shares combined, in dollars |

Source: Centers for Medicare & Medicaid Services (CMS), Medicaid State Drug Utilization Data, 2018–2026 files (2020 updated July 2026; 2021–2026 updated November 24, 2026). Michigan fee-for-service and managed care rows are combined. CMS suppresses rows with fewer than 11 prescriptions; those rows are not included, so totals are slightly low, more so in early years.

## mi-medicare-partd-glp1-2024.csv

Medicare Part D GLP-1 prescriptions written by Michigan prescribers in 2024.

| Column | Description |
|---|---|
| brand | Brand name as listed by CMS |
| generic | Generic name |
| claims | Number of Part D claims |
| 30_day_fills | Number of standardized 30-day fills |
| total_drug_cost_before_rebates | Total drug cost paid by Part D plans, Medicare and patients, before rebates, in dollars |
| beneficiaries | Number of people with at least one claim |
| patient_cost_sharing | What patients paid in deductibles, copays and coinsurance (low-income subsidy and non-subsidy columns combined), in dollars |

Source: CMS, Medicare Part D Prescribers by Geography and Drug, 2024. Rows are by the prescriber's state, not the patient's.

## medicaid-glp1-by-state-2025-2026.csv

Medicaid GLP-1 spending by state.

| Column | Description |
|---|---|
| state | Two-letter state code |
| glp1_spending_2025_before_rebates | All GLP-1 brands, 2025, in dollars |
| weight_loss_brand_spending_2025 | Wegovy, Zepbound and Saxenda, 2025, in dollars |
| weight_loss_brand_prescriptions_2025q4 | Weight-loss brand prescriptions, fourth quarter of 2025 |
| weight_loss_brand_prescriptions_2026q2 | Weight-loss brand prescriptions, second quarter of 2026 |

Source: CMS, Medicaid State Drug Utilization Data, 2025 and 2026 files. States report on their own schedules, and a quarter can be incomplete when a state reports late; check before comparing 2026 figures across states.

## Prices on the dashboard

List and net prices are national 2024 averages for a one-month supply from the U.S. Department of Health and Human Services, Office of the Assistant Secretary for Planning and Evaluation (ASPE), November 2024. Self-pay prices are from Eli Lilly (LillyDirect) and Novo Nordisk (NovoCare Pharmacy). Medicare's 2027 negotiated price for semaglutide is from CMS; the $50 copay is from the Medicare GLP-1 Bridge fact sheet. Full source links are in the dashboard's "About the data" section.
