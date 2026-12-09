# Michigan Hospital Price Transparency Project

An independent research project that collects the prices Michigan hospitals are required to publish, cleans them into one comparable dataset, and measures how what hospitals charge compares with what Medicare pays.

**Status (December 8, 2026):** the Michigan hospital dataset is built and validated, and analysis is under way. Five interactive dashboards are live: hospital prices, lab tests, sleep apnea treatment, GLP-1 drugs, and hospital pay (see [Interactive dashboards](#interactive-dashboards)). Lab testing data is being added (see [Lab testing](#lab-testing-in-progress)). A portable database build has been tested and will be released with the code. This repository holds project documentation, a log of updates, and the dashboards with their data.

## Interactive dashboards

Dashboards are published at **[isabelalmeidamph.github.io/mi-hospital-price-data](https://isabelalmeidamph.github.io/mi-hospital-price-data/)**.

- **[Same care, different price](https://isabelalmeidamph.github.io/mi-hospital-price-data/prices/):** what commercial insurers, Medicare Advantage and cash-paying patients pay Michigan hospitals for 14 common scans, procedures and hospital stays, compared with Medicare, by hospital and insurer. Data: [`docs/prices/`](docs/prices/), described in [`DATA.md`](docs/prices/DATA.md).
- **[One test, six prices](https://isabelalmeidamph.github.io/mi-hospital-price-data/labs/):** what Blue Cross, Medicare, hospitals and Quest charge for the same lab tests, plus Michigan's 725 labs certified for complex testing. Data: [`docs/labs/`](docs/labs/), described in [`DATA.md`](docs/labs/DATA.md).
- **[Who profits from GLP-1 drugs?](https://isabelalmeidamph.github.io/mi-hospital-price-data/glp1/):** what Michigan Medicaid (2018–2026) and Medicare (2017–2024) spend on GLP-1 (glucagon-like peptide-1) drugs such as Ozempic, Wegovy, Mounjaro and Zepbound, how many people take them, list prices versus prices after rebates, what patients pay with a deductible or coinsurance, and how state policy and drug approvals shaped the bill. Data: [`docs/glp1/`](docs/glp1/), described in [`DATA.md`](docs/glp1/DATA.md).
- **[Sleep apnea treatment](https://isabelalmeidamph.github.io/mi-hospital-price-data/sleep/):** what Medicare, Michigan Medicaid, Blue Cross Blue Shield of Michigan, Blue Care Network and Priority Health pay to rent a CPAP (continuous positive airway pressure) machine and replace its supplies, the rules for keeping the machine, Michigan's biggest CPAP suppliers and hospital sleep study prices. Data: [`docs/sleep/`](docs/sleep/), described in [`DATA.md`](docs/sleep/DATA.md).
- **[Hospital pay vs. charges, FY 2024](https://isabelalmeidamph.github.io/mi-hospital-price-data/hospital-pay/):** how much of each dollar Michigan hospitals charge goes to payroll, hourly pay by staff category, and the gap between physician and support staff pay at each hospital, with a filterable hospital-by-hospital table. Data: [`docs/hospital-pay/mi-hospital-pay-fy2024.csv`](docs/hospital-pay/mi-hospital-pay-fy2024.csv), with columns described in [`DATA.md`](docs/hospital-pay/DATA.md).

The dashboards report hospital-level totals from public filings and do not name or identify individual employees.

## Why this project

Since 2021, federal rules (45 CFR Part 180) have required U.S. hospitals to post machine-readable files listing their standard charges, including the rates they have negotiated with each insurer. In practice the files are hard to use:

- each one is large, often millions of rows
- formats vary by hospital
- the same insurer can appear under dozens of names
- drug prices are posted in different units

This project turns those files into a dataset where a price at one hospital can be fairly compared with a price at another, and with Medicare.

## What the dataset covers

- **Hospitals:** 162 Michigan hospitals with current price files: acute care, critical access, children's, long-term acute care and rehabilitation hospitals. This covers every hospital on the CMS list that has a file. Not included: 4 state psychiatric hospitals (by choice), 4 VA medical centers (federal facilities are exempt) and one behavioral health hospital that posts no file.
- **Prices:** about 190 million posted payer rates, plus gross charges and cash prices.
- **Benchmarks:** Medicare payment rates for inpatient stays (IPPS and LTCH PPS, FY2027), outpatient services (OPPS, October 2026), lab tests (Clinical Laboratory Fee Schedule) and Part B drugs (ASP, October 2026).
- **Context:** population, income, education and insurance coverage by county and ZIP code (Census ACS 2024 5-year), employer premiums (MEPS-IC 2025), Marketplace and Medicare Advantage plans for 2027, distance to emergency care, and each hospital's bad debt and charity care from its Medicare cost reports (2023–2024).

## Lab testing (in progress)

Hospital price files cover only hospitals, but much of Michigan's lab testing happens in independent labs such as Quest Diagnostics and Labcorp, which the hospital price rule does not cover. The project is adding four kinds of public lab data. Lab test prices and the list of labs certified for complex testing are posted with the [lab dashboard](docs/labs/). **The full lab registry and draw-site files are not posted yet; they will be added here with documentation.**

- **Every certified lab in Michigan:** 8,787 active labs from the CMS Clinical Laboratory Improvement Amendments (CLIA) registry (Q3 2026), with each lab's type, certificate and reported annual test volume.
- **Every place to get blood drawn:** 592 draw sites: 311 Joint Venture Hospital Laboratories (JVHL) sites, 33 Quest patient service centers, 84 Quest partner sites, 35 Labcorp centers and 129 hospitals, with the distance from every Michigan ZIP code area to the nearest site in each network.
- **What insurers pay for lab tests:** lab test rates from insurers' Transparency in Coverage files: Blue Cross Blue Shield of Michigan PPO, Blue Care Network HMO and Priority Health. The files were read as they downloaded and only lab test codes were kept.
- **What labs charge self-pay patients:** Quest's direct-purchase prices, and Quest's Indiana price disclosure (lowest and highest negotiated rates and list prices for 50 common tests), used as the closest public comparison because Michigan does not require labs to post prices.

## How the data is built

1. **Ingest:** read each hospital's file (CSV or JSON, CMS template versions 2 and 3) and check it against the CMS data dictionary. Every number keeps a link to its source file and row.
2. **Identify and normalize payers:** map thousands of payer and plan names to insurers and product lines (commercial, Medicare Advantage, Medicaid managed care, and others). Different companies are never merged, and every rule change is reviewed.
3. **Normalize drug codes and units:** repair National Drug Codes (NDCs) damaged by spreadsheet formatting. Map retired drug billing codes to their replacements only when an official CMS crosswalk confirms the mapping. Determine, hospital by hospital, whether a drug price covers one billing unit or a whole vial.
4. **Flag data-quality issues:** flag rates that are placeholders, duplicates, boilerplate amounts or likely unit errors. Flagged rows are kept and labeled, never deleted.
5. **Build the Medicare benchmark:** compute what Medicare would pay each hospital for the same service, using that hospital's own wage index and payment adjustments.
6. **Validate:** confirm the benchmark against the hospitals' own posted Medicare rates. Posted Medicare and Medicare Advantage rates come out at 96–100% of the computed Medicare price.

## Findings so far

These figures come from November 2026 data. Prices are posted facility rates compared with what Medicare would pay the same hospital for the same service.

- **Commercial insurance pays far more than Medicare.** The median commercial rate for an inpatient stay is about 1.8 times what Medicare pays for the same stay; hospitals' own medians range from 94% to 288% of Medicare. Medicare Advantage rates sit close to Medicare.
- **The same care varies widely in price.** A hip or knee replacement without complications (MS-DRG 470) costs commercial plans about $26,700 at a typical hospital, against about $17,700 from Medicare. For a head CT scan, the middle half of hospitals charge commercial plans $228 to $1,119; Medicare pays about $104.
- **Who negotiates matters.** A few large employers have their own discounts: Dow's Aetna plan pays its hometown MyMichigan hospitals about 30% less than Aetna's other plans. Most employer plans named in the files pay the insurer's standard rates.
- **Drugs given in the hospital cost commercial plans about 2.9 times Medicare's rate.** Medicare Advantage pays about the same as Medicare, and Medicaid health plans about half. For insulin, commercial plans pay 1.8 to 2.4 times what pharmacies pay; cash prices are lower, at 1.4 to 1.9 times.
- **Patients absorb the variation.** Below the deductible, a patient pays the full negotiated price, and only 14% of insured adults understand the four basic insurance terms (Loewenstein et al., 2013).
- **Uninsured residents face high cash prices.** Of Michigan's 488,534 uninsured residents, a quarter live nearest a hospital whose cash prices are at least 4 times Medicare.
- **Some communities are far from care.** 13 Michigan counties, home to about 197,000 people, have no hospital. Statewide, about 2.9% of residents live more than 15 miles from an emergency department.
- **Hospitals differ sharply in how they handle unpaid bills.** Across 2023–2024 cost reports, Michigan hospitals wrote off $638 million as bad debt and gave $808 million in charity care. The bad debt share of unpaid care ranges from 18% (legacy Henry Ford hospitals) to 69% (Corewell Health).
- **Policy could narrow the range.** Capping each commercial price at 200% of Medicare, as Oregon does for its state employee plan, would lower Michigan commercial prices by about 15% for inpatient stays and 26% for outpatient services.

### Lab testing findings so far

- **Hospitals run most lab tests.** Of about 276 million tests a year at the 725 Michigan labs certified for more complex testing, hospitals run 71% and independent labs 19%.
- **One flat rate for independent labs.** Blue Cross Blue Shield of Michigan's PPO pays Quest, Labcorp and other independent labs the same rate for each of 1,035 lab tests; hospitals are paid about 1.5 times as much. Quest's list prices run about 5 to 16 times the Blue Cross rate.
- **Your plan decides where you can go.** 85% of Michiganders live within 10 miles of a JVHL site, but 77% live within 10 miles of a Quest or Labcorp site, counting Quest's partners. In 16 northern counties, home to about 281,000 people, the nearest Quest or Labcorp site is 50 miles or more away on average.

### Sleep apnea and CPAP findings

From Medicare and Michigan Medicaid fee schedules (2026), insurer Transparency in Coverage files (December 2026) and Medicare equipment claims (2024). See the [dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/sleep/).

- **The machine is rented, and rental comes with rules.** Medicare rents a CPAP machine for 13 months before the patient owns it, and keeps paying only if the machine's own data shows at least 4 hours of use on 70% of nights during the first three months. Most private insurers follow the same rule.
- **Every payer sets its own price.** Monthly CPAP rental: Blue Care Network pays $40.08, Blue Cross Blue Shield of Michigan PPO $40.11 (the same rate to all 208 contracted suppliers), Medicare $52.65 in non-rural areas and $89.77 in rural areas, Priority Health $53.26 and Michigan Medicaid $76.09.
- **List prices are far above what anyone pays.** Michigan suppliers billed Medicare an average of $152 a month for CPAP rental, 3.2 times what Medicare allowed. Some national suppliers billed $258 a month for about $45 allowed.
- **The supplies cost more than the machine.** At Medicare's rates, five years of full face mask supplies on Medicare's replacement schedule cost about $5,700, about 10 times the 13 months of machine rental.
- **A few suppliers serve most Medicare patients.** Ten companies handled 74% of the CPAP rental months Medicare paid to Michigan-based suppliers in 2024.
- **Switching insurers can restart the rental.** Insurer policies protect the rental count when a patient changes suppliers, but none reviewed protect it when a patient changes insurers. People who join Medicare start a new 13-month rental.

### GLP-1 drug findings

From Medicaid State Drug Utilization Data (2018–2026), Medicare Part D prescriber data (2024) and U.S. Department of Health and Human Services price estimates (2024). See the [dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/glp1/). Amounts are before manufacturer rebates.

- **A diabetes line item became a $681 million bill.** Michigan Medicaid spent $16 million on GLP-1 drugs in 2018 and $681 million in 2025, 42 times as much.
- **Three state decisions show up in the data.** A single preferred drug list for all Medicaid health plans (October 2020), which the state said was designed to maximize drug manufacturer rebates; coverage for weight loss (February 2022); and limits on weight-loss coverage to people with a body mass index of 40 or more (January 2026).
- **After the 2026 limits, Zepbound held on better than Wegovy.** From the last quarter of 2025 to the second quarter of 2026, Wegovy prescriptions fell 54% and Zepbound's 34%. Zepbound is also approved for sleep apnea, which the limits do not restrict; the data don't record diagnoses, so this is a lead, not proof.
- **The rebate is built into the list price.** In 2024, Ozempic's monthly list price was $969 and its average net price after rebates $290. Patients in a deductible or paying coinsurance pay on the list price.
- **Medicare in Michigan paid $1.01 billion for GLP-1s in 2024**, almost all for diabetes brands, and patients paid $50.6 million of it out of pocket.
- **GLP-1s were 16% of Michigan Medicaid's drug spending in 2025** ($681 million of $4.17 billion). Wegovy and Zepbound were its two most expensive drugs. Of the $240 million cut in 2026, $5 million came from the state's general fund and $235 million was federal.
- **About 56,000 Michigan Medicaid members were on a GLP-1 at any one time at the end of 2025** (estimated from prescriptions), and about 90,000 Michigan Medicare patients in 2024, up from about 12,000 in 2017.
- **Michigan had the fourth-largest Medicaid GLP-1 bill in 2025**, after California, Pennsylvania and New York.

### Hospital pay findings

From fiscal year 2024 Medicare cost reports (see the [dashboard](https://isabelalmeidamph.github.io/mi-hospital-price-data/hospital-pay/)):

- **Payroll is a small share of what hospitals charge.** Across 90 acute care hospitals, wages and salaries equal 11.7 cents per dollar of list-price charges: 5.9 cents at for-profit hospitals and 12.2 cents at nonprofits.
- **The gap reflects charges and staffing more than wages.** For-profit hospitals employ almost no physicians on their payroll. Their non-physician staff earn slightly more per hour than nonprofit staff ($41.22 vs. $38.94).
- **Most payroll goes to staff the cost report does not break out.** Registered nurses, technicians, aides and other staff earn 65% of hospital payroll, at $40.35 an hour on average. Support staff, such as housekeeping and dietary workers, earn $26.98.
- **Pay gaps vary widely between hospitals.** At the median hospital, physicians, nurse practitioners and physician assistants earn 6.0 times the hourly pay of support staff. The middle 80% of 98 hospitals range from 3.2 to 10.6 times.

## Data-quality findings

Building the dataset has surfaced problems in public data sources themselves:

- **CMS lists hospitals as having no emergency services when they do.** The CMS Hospital General Information file marks five Michigan general hospitals as having no emergency department. All five operate 24/7 EDs, confirmed by the hospitals and by the Michigan College of Emergency Physicians.
- **CMS lists one address per hospital certification number.** Several ED campuses (for example, Corewell Blodgett and Lakeland Niles) have no separate address in the CMS file.
- **The state's freestanding ED directory is incomplete.** The MDHHS directory (September 2024) leaves out at least one operating 24/7 freestanding ED, in Cheboygan County.
- **Some hospital files are hard to reach.** For example, one vendor's hosting site served an invalid security certificate.
- **Spreadsheet damage:** drug codes in some price files have lost their leading zeros.
- **Prices without dollar amounts:** some small hospitals post most negotiated rates only as a percentage of charges.
- **Insurer files with missing lab rates:** Priority Health's Transparency in Coverage files list Quest and Labcorp as providers but give rates for almost none of their lab tests.
- **Insurer files with rates for providers that don't offer the service:** Priority Health's files list CPAP rental rates for more than 300 hospitals, practices and clinics, including anesthesia groups and fertility clinics, alongside the few equipment companies that actually rent CPAP machines.

## Data sources

All source data is public:

- Hospital machine-readable price files, published by each hospital
- Centers for Medicare & Medicaid Services (CMS):
  - Hospital General Information
  - IPPS, LTCH, OPPS and CLFS payment files
  - ASP drug pricing files and NDC–HCPCS crosswalks
  - HCPCS quarterly updates
  - Marketplace public use files
  - Medicare Advantage landscape file
  - NADAC drug acquisition costs
  - Hospital Provider Cost Report public use files, 2023 and 2024 (Worksheet S-10 charity care and bad debt)
  - Healthcare Cost Report Information System (HCRIS), Hospital-2010 form, FY 2024 full files (Worksheet S-3 Part II wages and hours, Worksheet A salaries, Worksheet C Part I charges)
- Agency for Healthcare Research and Quality: Compendium of U.S. Health Systems, 2023 hospital linkage
- U.S. Food and Drug Administration: National Drug Code Directory
- U.S. Census Bureau: American Community Survey 2024 5-year estimates, Gazetteer files, ZCTA-to-county relationship file
- Agency for Healthcare Research and Quality: MEPS Insurance Component 2025
- U.S. Department of Labor: Form 5500 filings
- Michigan College of Emergency Physicians: Michigan Emergency Departments 2026
- Michigan Department of Health and Human Services: Free Standing ED Directory (September 2024)
- Patient Rights Advocate (hospitalpricingfiles.org), used to cross-check hospital file lists
- Lab testing (in progress):
  - CMS Provider of Services file: Clinical Laboratories (CLIA), Q3 2026
  - Insurer Transparency in Coverage files: Blue Cross Blue Shield of Michigan and Blue Care Network (December 2026), Priority Health (November 2026)
  - Draw-site lists from JVHL, Quest Diagnostics and Labcorp (compiled December 2026)
  - Quest Diagnostics: direct-purchase prices (questhealth.com) and Indiana shoppable lab test price disclosure (July 2026)
- Sleep apnea and CPAP:
  - CMS DMEPOS (durable medical equipment, prosthetics, orthotics and supplies) fee schedule, 2026, all four quarters
  - Michigan Department of Health and Human Services: Medicaid fee schedule for medical suppliers, October 2026
  - Insurer Transparency in Coverage files: Blue Cross Blue Shield of Michigan and Blue Care Network Northwood equipment network files, and Priority Health (December 2026)
  - CMS Medicare Durable Medical Equipment, Devices & Supplies, by Referring Provider and Service and by Supplier and Service, 2024

- GLP-1 drugs:
  - CMS Medicaid State Drug Utilization Data, 2018–2026 (second quarter)
  - CMS Medicare Part D Prescribers by Geography and Drug, 2017–2024
  - Michigan House Fiscal Agency: FY 2025-26 Department of Health and Human Services enacted budget summary and Medicaid budget briefing
  - U.S. Department of Health and Human Services, ASPE: list and net prices for GLP-1 drugs, 2024
  - Michigan Department of Health and Human Services: Medicaid bulletins MSA 20-51 (single preferred drug list) and MSA 21-49 (anti-obesity drug coverage), and letter L 25-73 (2026 coverage limits)

## Limitations

- Posted prices are not paid claims. A file shows the contracted rate, not what a patient was billed or paid.
- A hospital's file covers its facility charges. Separate physician bills are not included.
- Some rates are posted only as a percentage of charges or as a formula, without a dollar amount.
- Distances are straight-line, not driving distances. Lab draw sites are placed at the center of their ZIP code area.
- Insurer rate files show contracted rates for each provider, not how often each lab is used.
- Comparisons count each posted rate once; they are not weighted by how often each service is used.
- Bad debt in cost reports can include insured patients' unpaid deductibles, and each hospital sets its own financial assistance rules. Cost reports do not show amounts sent to collections.
- Some hospital files are more than six months old. Each hospital's file date is tracked.
- CPAP rental totals for Medicaid and private insurers assume the same rate every month; their files don't show rental length or step-downs. Medicare supplier data lists suppliers by their own address, so out-of-state mail-order suppliers serving Michigan patients aren't counted.
- Medicaid and Medicare drug spending is before manufacturer rebates, which are confidential for each drug. Prescriptions are pharmacy fills, not people, and don't record the diagnosis; counts of people on GLP-1s are estimates from fills.
- Cost report pay figures are as hospitals filed them, mostly before audit, and exclude benefits and contract labor. A few hospitals report hours that give implausible hourly pay. Health systems are as of 2023 and do not reflect 2024 ownership changes.

## Contact

Isabel Pereira de Almeida, MPH
isabelalmeidamph@proton.me

See [CHANGELOG.md](CHANGELOG.md) for a dated log of updates.

## License

- **Documentation and data:** [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). See [LICENSE-DOCS](LICENSE-DOCS).
- **Code** (when released): [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/). See [LICENSE-CODE](LICENSE-CODE).

Please credit "Isabel Pereira de Almeida, MPH, Michigan Hospital Price Transparency Project." For commercial use, contact isabelalmeidamph@proton.me.
