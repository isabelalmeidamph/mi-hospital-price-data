# Michigan CPAP and sleep apnea prices, 2026 — data files

## mi-cpap-prices-by-payer-2026.csv
One row per item (HCPCS code + modifier). RR = monthly rental, NU = bought new. Dollars.

| Column | Meaning |
|---|---|
| code, modifier, item | HCPCS (Healthcare Common Procedure Coding System) code, modifier, plain-language name |
| medicare_fee_nonrural, medicare_fee_rural | Medicare 2026 DMEPOS (durable medical equipment, prosthetics, orthotics and supplies) fee schedule, Michigan, Q4. Capped rental items: months 1–3 rate; 75% from month 4; patient owns after 13 months |
| medicaid_fee | Michigan Department of Health and Human Services Medical Suppliers fee schedule, October 2026 |
| bcbsm_ppo_*, bcn_hmo_* | Blue Cross Blue Shield of Michigan PPO (preferred provider organization) and Blue Care Network HMO (health maintenance organization), Northwood equipment network Transparency in Coverage files, December 2026. Median, min, max across suppliers |
| priority_ppo_*, priority_hmo_* | Priority Health in-network Transparency in Coverage files, December 2026. Median, min, max across home medical equipment companies only (Apria, Lincare, Health Care Solutions at Home, Great Lakes Medical Equipment, Great Lakes Home Health Services, Munson Home Services, Optimed Pharmacy); hospitals, practices and clinics listed in the files are excluded |
| medicare_2024_avg_billed, medicare_2024_avg_allowed | Medicare "Durable Medical Equipment, Devices & Supplies by Referring Provider and Service," 2024, Michigan referring clinicians; averages weighted by units |
| medicare_2024_units_mi | Units (items or rental months) in that file. Clinicians with fewer than 11 patients for an item are excluded by Medicare |

## mi-sleep-study-hospital-prices-2026.csv
One row per sleep study code. Facility (hospital) charges only, no modifiers, per-diem and flagged rates excluded. Each hospital's median commercial rate and its discounted cash price; then median and 10th/90th percentiles across hospitals.

| Column | Meaning |
|---|---|
| code | 95800, 95806, G0399 home sleep tests; 95810 overnight sleep lab study; 95811 sleep lab study with CPAP |
| ncom, com, com10, com90 | Hospitals posting a commercial rate; median; 10th and 90th percentile |
| ncash, cash, c10, c90 | Same for discounted cash price |

Source: Michigan hospital price files posted through November 2026.

## mi-cpap-suppliers-medicare-2024.csv
One row per supplier company (locations combined) that rented CPAP machines (E0601) to Medicare patients from a Michigan location in 2024. Source: Medicare "Durable Medical Equipment, Devices & Supplies by Supplier and Service," 2024.

| Column | Meaning |
|---|---|
| name | Supplier company (name variants merged) |
| locs | Number of Michigan supplier locations (NPIs) |
| months | CPAP rental months paid by Medicare |
| pts | Patients (summed across locations; may count a patient twice if served by two locations) |
| share | Percent of all Michigan-based CPAP rental months |
| billed, allowed | Average monthly amount billed to Medicare and allowed by Medicare, weighted by rental months |
