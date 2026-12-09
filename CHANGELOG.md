# Changelog

Updates to the Michigan Hospital Price Transparency Project, newest first.

## 2026-12-08 (later)

### GLP-1 dashboard additions
- Added "Putting $681 million in context": GLP-1s' share of Michigan Medicaid drug spending, Medicaid's ten most expensive drugs in 2025, where the money comes from, and what the 2026 budget cut.
- Added "How many people take GLP-1s?": estimated Michigan Medicaid members on a GLP-1 by quarter (2018–2026) and Michigan Medicare patients by year (2017–2024), with notes on how each estimate is made.
- Shortened the page: drug-by-drug trends are now a "By drug" view on the main chart, the post-cut comparison is part of the January 2026 card, Medicare spending moved into the Medicare chart, and list, net and self-pay prices share one section. Method notes are behind "How this is estimated" links.
- Extended the Medicare data to 2017–2024. The download is now `docs/glp1/mi-medicare-partd-glp1-2017-2024.csv`, replacing the 2024-only file.

## 2026-12-08

### New: GLP-1 dashboard and a homepage that grows
- Published [Who profits from GLP-1 drugs?](https://isabelalmeidamph.github.io/mi-hospital-price-data/glp1/), with its data in `docs/glp1/`: Michigan Medicaid GLP-1 (glucagon-like peptide-1) prescriptions and spending by drug and quarter from 2018 to mid-2026, Medicare Part D GLP-1 spending for Michigan prescribers in 2024, Medicaid spending by state, list versus net prices, and a calculator showing what patients pay with a deductible, coinsurance or no insurance.
- Redesigned the [homepage](https://isabelalmeidamph.github.io/mi-hospital-price-data/) dashboard section: the newest dashboard is featured at the top, and the rest are in a list you can filter by topic and sort by date or title.

### New data: GLP-1 drugs
- Added CMS Medicaid State Drug Utilization Data for 2018 through the second quarter of 2026 and Medicare Part D Prescribers by Geography and Drug for 2024, limited to GLP-1 drugs.

### Findings
- Michigan Medicaid spent $16 million on GLP-1 drugs in 2018 and $681 million in 2025, before rebates.
- Prescriptions shifted between brands within one quarter after the state's single preferred drug list took effect in October 2020.
- After the January 2026 limits on weight-loss coverage, Wegovy prescriptions fell 54% and Zepbound's 34% by the second quarter of 2026.

## 2026-12-06 to 2026-12-07

### New: three dashboards and a new homepage
- Redesigned the [homepage](https://isabelalmeidamph.github.io/mi-hospital-price-data/) to link all dashboards.
- Published [Same care, different price](https://isabelalmeidamph.github.io/mi-hospital-price-data/prices/): hospital and insurer prices for 14 common services compared with Medicare, with its data in `docs/prices/`.
- Published [One test, six prices](https://isabelalmeidamph.github.io/mi-hospital-price-data/labs/): lab test prices across insurers, Medicare, hospitals and Quest, with its data in `docs/labs/`.
- Published the [sleep apnea treatment dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/sleep/), with its data in `docs/sleep/`: prices by payer for 15 CPAP (continuous positive airway pressure) and BiPAP (bilevel positive airway pressure) items, hospital sleep study prices and Michigan's CPAP suppliers in Medicare.
- Added GoatCounter visit counts and data-download counts. GoatCounter uses no cookies and collects no personal data.

### New data: sleep apnea and CPAP
- Added the 2026 Medicare DMEPOS (durable medical equipment, prosthetics, orthotics and supplies) fee schedule and Michigan Medicaid's October 2026 fee schedule for medical suppliers.
- Extracted CPAP machine and supply rates from Blue Cross Blue Shield of Michigan and Blue Care Network Northwood equipment network files and Priority Health Transparency in Coverage files. Priority Health medians use only home medical equipment companies; the files also list CPAP rates for more than 300 hospitals and practices that don't rent CPAP machines.
- Added Medicare's 2024 equipment claims by referring provider and by supplier, limited to Michigan.
- Added hospital sleep study prices (home sleep tests, overnight sleep lab studies and CPAP titration studies) from the hospital dataset.

### Findings
- Monthly CPAP rental runs from $40 (Blue Care Network) to $90 (Medicare in rural areas). Michigan suppliers billed Medicare an average of $152, 3.2 times what Medicare allowed.
- At Medicare's rates, five years of CPAP supplies cost about 10 times the machine.
- Ten companies handled 74% of the CPAP rental months Medicare paid to Michigan-based suppliers in 2024.
- Insurer policies protect the rental count when a patient changes suppliers, but none reviewed protect it when a patient changes insurers.

## 2026-12-04 to 2026-12-05

### New: interactive dashboard on hospital pay
- Published the first dashboard, [Hospital pay vs. charges, FY 2024](https://isabelalmeidamph.github.io/mi-hospital-price-data/hospital-pay/), on GitHub Pages from the `docs/` folder.
- Posted its data, one row per hospital (`docs/hospital-pay/mi-hospital-pay-fy2024.csv`), with a data dictionary (`docs/hospital-pay/DATA.md`).

### New data: hospital wages and staffing
- Added FY 2024 HCRIS Hospital-2010 cost reports for Michigan: salaries and paid hours by staff category (Worksheet S-3 Part II), total payroll (Worksheet A) and charges (Worksheet C Part I). 120 hospitals file the wage worksheet. Two were set aside because their paid hours are missing or don't fit their salaries.
- Matched hospitals to health systems with the AHRQ Compendium of U.S. Health Systems 2023 linkage (155 of 158 Michigan reports).

### Findings
- Payroll equals 11.7 cents per dollar charged at acute care hospitals: 5.9 cents at for-profits and 12.2 cents at nonprofits.
- At the median hospital, physicians, NPs and PAs earn 6.0 times the hourly pay of support staff (middle 80%: 3.2 to 10.6 times).

## 2026-11-30 to 2026-12-03

### New data: lab testing (files to be posted)
- **Labs:** added every active Michigan lab in the CMS CLIA registry (8,787 labs), with type, certificate and annual test volume.
- **Draw sites:** compiled 592 places to get blood drawn (JVHL, Quest and its partner sites, Labcorp and hospitals) and measured straight-line distance from every ZIP code area to the nearest site in each network.
- **Insurer lab rates:** extracted lab test rates for Quest, Labcorp, JVHL and hospitals from Blue Cross Blue Shield of Michigan PPO, Blue Care Network HMO and Priority Health Transparency in Coverage files, streaming each file and keeping only lab codes.
- **Self-pay prices:** added Quest's direct-purchase prices and its Indiana shoppable test disclosure as a public comparison.

### Findings
- Blue Cross PPO pays independent labs one flat rate per test, identical for Quest and Labcorp; hospitals are paid about 1.5 times as much.
- Priority Health's files list Quest and Labcorp but give rates for almost none of their lab tests.
- 16 northern counties are 50 miles or more, on average, from the nearest Quest or Labcorp site.

## 2026-11-28 to 2026-11-29

### Analysis
- **Drug prices re-run** with the rebuilt unit conventions and code remaps: commercial plans pay about 290% of Medicare for drugs given in the hospital, Medicare Advantage 98%, Medicaid health plans 54%.
- **Employer programs:** compared employer-specific plans in the price files with the same insurer's other plans, as a percentage of Medicare. Dow's Aetna plan pays MyMichigan hospitals about 30% less; GM's Henry Ford network saves 4–11% on stays and outpatient care but pays more for drugs; most employer labels pay standard rates.
- **Policy scenarios:** modeled a 200% of Medicare cap (Oregon), a 155% floor (Colorado), a cap with a floor, and a limit on large nonprofit systems (Indiana) on Michigan's posted commercial prices.
- **Insulin:** compared hospital prices with NADAC by coverage type.
- **Uninsured residents and access:** linked each ZIP code area to its nearest general hospital and that hospital's cash prices.
- **What patients pay:** estimated facility costs below the deductible for common services under typical employer and Marketplace plans, and added prices for six common scans (facility charges only).
- **Health insurance literacy:** reviewed published surveys for context (Loewenstein et al. 2013; KFF 2023; Policygenius 2020; Waystar 2019), with notes on each survey's strength.

### New data: bad debt and charity care
- Added CMS Hospital Provider Cost Report public use files (2023 and 2024) for every Michigan hospital, matched to the dataset by CMS Certification Number.
- Bad debt and charity care are compared at cost. Statewide, bad debt is 44% of hospitals' unpaid care, ranging from 18% to 69% by system.
- **Finding:** hospitals with higher cash prices give less charity care relative to their size.

### Drug billing codes
- Used FDA product strengths to set unit conversions for retired drug codes, and mapped further retired codes to existing successor codes confirmed by the CMS crosswalk. Lines with no confirmable mapping (323) are held out.

### Database build
- Tested a portable database build (DuckDB) that runs on a laptop. It will be released with the code.

### Corrections
- Counties without a hospital: about 197,000 residents using Census county totals. The earlier figure of about 216,000 used ZIP code area populations, which cross county lines.
- McLaren Port Huron is now assigned to St. Clair County.

### Sharing
- Prepared a short brief, a one-page fact sheet, social posts and a pocket zine summarizing the findings. Contact the author for copies.

## 2026-11-27

### Rates posted without a dollar amount
- **Classified all 29.8 million rates that have no dollar figure:**
  - **Packaged (87%):** the service is paid as part of a stay or visit, such as "bundled into the DRG payment" or "not separately reimbursed."
  - **Tied to an external fee schedule:** a Medicare, Medicaid or payer fee schedule that the file doesn't include.
  - **A percentage of a fee schedule:** for example, 100–135% of Medicare.
  - **A percentage of charges with no charge posted:** mostly inpatient stays, where the total charge isn't known in advance.
- **Estimated dollar amounts** for about 527,000 rates at 10 hospitals where the file allows it: the percentage of charges × the item's posted gross charge. That is the same calculation hospitals use on the 93 million rates where they post both. One hospital had put dollar amounts in the percentage field, and those were recovered as dollars.
- **Estimates are kept separate** from posted rates and labeled. They run 2–5 times what other insurers pay for the same items, because percent-of-charges contracts usually belong to small insurers, auto and workers' compensation plans, and out-of-network arrangements.
- **Excluded:** placeholder gross charges of $0.01.

## 2026-11-26

### Access to emergency care
- **New measure:** straight-line distance from each Michigan ZIP code area to the nearest hospital and the nearest emergency department. Results are summarized by county using Census population.
- **Sources:**
  - Emergency departments come from the Michigan College of Emergency Physicians' 2026 list and the MDHHS freestanding ED directory, instead of the CMS hospital list.
  - Hospitals in Wisconsin, Indiana and Ohio are included for border residents.
  - Distances never cross Lake Michigan, though trips across the Mackinac Bridge are allowed.
- **Finding:** 13 counties (about 216,000 people) have no hospital. Freestanding EDs cut the number of residents more than 30 miles from emergency care from about 17,000 to about 11,300.
- **Corrections to public data:**
  - five hospitals that CMS lists as having no emergency services do have EDs
  - one hospital is assigned to the wrong county in the CMS file
  - a freestanding ED is missing from the state directory

### Hospitals linked to counties
- Every hospital is linked to its county and ZIP code, with Census population, land area and density for all 83 counties.

### Population and demographics
- Added Census American Community Survey 2024 5-year data for every county and ZIP code area: population and age, education, household income, and health insurance coverage. United States figures are included as a benchmark.

### Drug pricing units
- Rebuilt the test that determines whether each hospital's injectable drug prices are per billing unit or per vial.
- 97 of 123 hospitals now have a determined convention, up from 38 of 99. New methods cover hospitals that post no NDC on drug lines and hospitals that post only negotiated rates.
- Rebuilt the insulin unit check on current files.

### Refreshed hospital files
- Loaded new files for six hospitals whose posted files were more than a year old or incomplete. Every Michigan hospital in the dataset now has a current file.

### Insurance premiums and employer plans
- Added 2027 Marketplace premiums by rating area, the 2027 Medicare Advantage plan landscape, MEPS-IC 2025 employer premiums for Michigan and the United States, and 2025 Form 5500 filings for Michigan employer health plans.
- **Finding:** Form 5500 cannot name the administrator of most large self-insured employer plans, because those plans pay benefits from the employer's general assets and file no service-provider schedule. Several large employers' programs appear by name in the hospital price files instead.

## 2026-11-23 to 2026-11-25

### Drug code repair
- Repaired NDCs damaged by spreadsheet formatting: lost leading zeros, added suffixes, and package quantities appended to the code. Every change is logged with its original value.
- The share of NDCs that match a federal reference (FDA, NADAC or CMS ASP) rose from 34% to 82%.

### Retired drug billing codes
- Flagged 7,786 drug lines where the hospital's billing code disagrees with CMS's code for that NDC.
- Mapped retired codes to their replacements only where the CMS HCPCS quarterly update and ASP crosswalk both confirm the change: 3,622 lines.

### Payer names
- Applied a reviewed set of payer-name rules, covering spelling variants and product-line corrections such as Medicare Advantage plans posted under commercial names. Different companies are never merged.

## 2026-11-22

### All Michigan hospitals loaded
- Loaded price files for all 162 Michigan hospitals with posted files: about 190 million payer rates after duplicate plan names were combined.
- Cross-checked the hospital list against CMS and Patient Rights Advocate.

### Medicare benchmarks
- Built hospital-specific Medicare benchmarks for inpatient stays (IPPS and LTCH, FY2027), outpatient services (OPPS), lab tests (CLFS) and Part B drugs (ASP).
- **Validation:** hospitals' own posted Medicare rates match the benchmark at 96–100%.

### Data-quality flags
- Flagged placeholder, duplicate and boilerplate rates (for example, identical small amounts repeated across thousands of services). Flagged rows are kept and labeled, not deleted.

### First results
- Commercial inpatient rates were a median of about 1.8 times Medicare. Outpatient imaging showed the widest gaps.
