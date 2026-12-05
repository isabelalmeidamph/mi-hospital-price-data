# Michigan hospital pay, FY 2024: data dictionary

File: [`mi-hospital-pay-fy2024.csv`](mi-hospital-pay-fy2024.csv). There is one row per hospital. It covers the 120 Michigan hospitals whose latest fiscal year 2024 Medicare cost report includes the wage worksheet (Worksheet S-3 Part II). The data feed the [interactive dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/hospital-pay/).

**Source:** CMS Healthcare Cost Report Information System (HCRIS), Hospital-2010 form, FY 2024 files (released October 2026). Health systems come from the AHRQ Compendium of U.S. Health Systems, 2023 hospital linkage. Line numbers follow CMS Pub. 15-2, chapter 40, section 4005.2.

All amounts are in dollars and all hours are paid hours. Salaries and hours are the adjusted figures in S-3 Part II, column 4 (salaries) and column 5 (paid hours). Pay excludes benefits.

| Column | Meaning |
|---|---|
| `ccn` | CMS Certification Number (Michigan numbers start with 23) |
| `hospital` | Hospital name, cleaned for capitalization |
| `type` | Facility type from the CCN, such as `short-term acute` |
| `ownership` | `nonprofit`, `for-profit` or `government`, from the cost report's type of control |
| `system` | Health system in the AHRQ 2023 linkage, or `No system in AHRQ 2023`. It does not reflect 2024 ownership changes. |
| `region` | `Southeast Michigan` or `Rest of Michigan` |
| `beds` | Total hospital beds reported on the cost report |
| `flag` | Blank if the wage worksheet passed checks. Otherwise it gives the reason the row is left out of all figures (2 hospitals). |
| `total_charges` | Total inpatient and outpatient charges (Worksheet C Part I, line 200). These are list prices, not payments. |
| `payroll` | Total salaries, all cost centers (Worksheet A, line 200, column 1) |
| `phys_b_salaries`, `phys_b_hours` | Physicians, physician assistants, nurse practitioners and clinical nurse specialists billed under Part B (S-3 II line 5) |
| `phys_a_salaries`, `phys_a_hours` | Physician administrative and teaching time, Part A (lines 4 and 4.01) |
| `crna_salaries`, `crna_hours` | Certified registered nurse anesthetists (lines 2 and 3) |
| `res_salaries`, `res_hours` | Interns and residents (line 7) |
| `admin_salaries`, `admin_hours` | Administrative and general, where executive pay is reported (line 27) |
| `nadm_salaries`, `nadm_hours` | Nursing administration (line 38) |
| `pharm_salaries`, `pharm_hours` | Pharmacy (line 40) |
| `support_salaries`, `support_hours` | Support services: housekeeping, dietary, maintenance, laundry, central supply and similar departments (lines 26, 29–32, 34, 36, 39 and 41–43) |
| `other_salaries`, `other_hours` | Everyone else on payroll: total salaries (line 1) minus all the categories above. This includes registered nurses, technicians, aides and other clinical and office staff. |

## How the dashboard figures are calculated

- **Payroll per dollar charged** = `payroll` ÷ `total_charges`, for short-term acute hospitals with no flag. Group figures sum payroll and charges within the group before dividing.
- **Hourly pay** = salaries ÷ hours for a category. Statewide figures sum across hospitals that report the category.
- **Physician-to-support ratio** = (`phys_b_salaries` ÷ `phys_b_hours`) ÷ (`support_salaries` ÷ `support_hours`).

## Caveats

- Most FY 2024 reports have not been audited yet and may be revised.
- A few hospitals report hours that give implausible hourly pay. Those rows are kept exactly as filed. The two `flag` rows are left out.
- Contract labor and contract physicians (lines 11 and 13) are not on payroll and are not included.
- No individual employee is named or identified. Every figure is a hospital-level total from a public filing.

Licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Please credit "Isabel Pereira de Almeida, MPH, Michigan Hospital Price Transparency Project."
