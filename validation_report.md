# Validation report — Romania Companies with Financial Statements (English Dataset)

Edition ro-20261203-v1; ONRC registry snapshot 2026-12-03 joined on CUI to Ministry of Finance financial statements 2023-2025, via data.gov.ro (CC BY 4.0). All numbers below are measured on the full population of this build, not sampled.

## Row reconciliation

- Registry records in snapshot (OD_FIRME): **4,245,950**
- Legal entities delivered (companies.csv): **2,873,868** (one row per registration number)
- Personal forms excluded (PFA/II/PF/AF/IF): **1,365,459**
- Excluded ALT (branch-centred / unverified): 96
- Excluded N/A (branch-centred / unverified): 1,895
- Excluded OC5 (branch-centred / unverified): 9
- Excluded OC7 (branch-centred / unverified): 8
- Excluded (blank) (unverified / blank legal form): 41
- Excluded OC4 (unverified / blank legal form): 6
- Excluded OC6 (unverified / blank legal form): 1
- Duplicate registration-number rows dropped (kept first): 4,567
- Reconciliation: delivered + excluded + duplicates = 4,245,950 (registry total 4,245,950)

## Legal forms delivered

- SRL: 2,799,588
- SA: 33,654
- SNC: 28,377
- CA: 3,452
- SC: 2,360
- SCS: 1,465
- OCR (legacy cooperative code): 1,317
- OCC (legacy cooperative code): 1,304
- RA: 1,252
- OCM (legacy cooperative code): 591
- OC2 (legacy cooperative code): 196
- GIE: 71
- OC1 (legacy cooperative code): 65
- INCD: 57
- OC (legacy cooperative code): 44
- OC3 (legacy cooperative code): 33
- GEIE: 15
- SCA: 11
- SE: 9
- SCE: 7

## Financial panel and join

| Year | Source edition | Filing CUIs (UU+BL_BS_SL+IR) | Joined to kept legal entity | Join rate | Delivered rows |
|---|---|---:|---:|---:|---:|
| 2023 | 2023_actualizat | 944,655 | 943,097 | 99.84% | 943,097 |
| 2024 | 2024_actualizat | 968,704 | 967,100 | 99.83% | 967,100 |
| 2025 | 2025 | 918,334 | 916,911 | 99.85% | 916,911 |

- Financial rows delivered (financial_statements.csv): **2,827,108**
- Unmatched filing rows kept separately (unmatched_financials.csv): **4,585** (CUI, year, filing type only)
- Companies filing in all three years: 758,719
- Filing types per year: 2023_BL_BS_SL=84,173, 2023_IR=108, 2023_UU=860,374, 2024_BL_BS_SL=83,488, 2024_IR=110, 2024_UU=885,106, 2025_BL_BS_SL=74,025, 2025_IR=102, 2025_UU=844,207
- Duplicate CUI within a year across UU/BL_BS_SL/IR dropped: 0

## Coverage

- Counties (judete incl. Bucharest) present: **42**
- Distinct locality+county pairs: **15,045**
- Distinct CAEN codes with an English name in delivered tables: **761**
- Authorized-activity rows (authorized_activities.csv): **17,254,298** (16,431,548 with English name; 1998/2003-version rows carry the Romanian name only)
- Authorized rows by CAEN version code (0=1998, 1=2003, 2=Rev.2, 3=Rev.3): 0=50,650, 1=772,093, 2=8,800,061, 3=7,631,494
- Companies with status code 1048 (in operation, is_active): 1,315,614; with 1084 (deregistered): 1,350,586; with both codes: 13

## CAEN revision determination (financial rows)

The filing files carry no CAEN version column, and CAEN Rev.2 (2008) and Rev.3 (2025) codes overlap. Each delivered row records how its revision was determined (caen_version_basis). Rows whose English name differs between revisions and whose revision could not be determined have caen_name_en blank, caen_version_ambiguous=true, and both candidate names in caen_name_en_rev2 / caen_name_en_rev3.

- ambiguous_english_name: 214,042
- authorized_both_versions: 39,744
- authorized_caen_version: 1,970,158
- code_exists_only_in_rev2: 429,422
- code_exists_only_in_rev3: 24,974
- no_authorized_evidence: 362,810

## Indicator missing / zero rates (source filings, all CUIs)

Blank in the source is kept blank (distinct from 0). Rates below are over all filing rows of the year (before the registry join).

| Indicator | 2023 missing% / zero% | 2024 missing% / zero% | 2025 missing% / zero% |
|---|---|---|---|
| I1 fixed_assets_total_ron | 35.78% / 3.62% | 35.89% / 3.56% | 35.05% / 3.25% |
| I2 current_assets_total_ron | 2.58% / 0.3% | 2.79% / 0.33% | 2.47% / 0.25% |
| I3 inventories_ron | 45.95% / 5.08% | 47.66% / 5.34% | 47.45% / 5.08% |
| I4 receivables_ron | 19.72% / 1.98% | 18.85% / 1.93% | 16.77% / 1.57% |
| I5 cash_and_bank_accounts_ron | 4.47% / 0.48% | 4.7% / 0.51% | 4.27% / 0.43% |
| I6 prepaid_expenses_ron | 75.57% / 6.81% | 74.96% / 6.61% | 73.39% / 6.21% |
| I7 debts_total_ron | 0.0% / 4.78% | 0.0% / 5.1% | 0.0% / 4.63% |
| I8 deferred_income_ron | 84.15% / 7.8% | 84.72% / 7.63% | 84.55% / 7.35% |
| I9 provisions_ron | 90.65% / 8.33% | 90.87% / 8.11% | 91.1% / 7.86% |
| I10 capital_total_ron | 0.01% / 0.98% | 0.01% / 1.1% | 0.01% / 1.0% |
| I11 subscribed_paid_up_capital_ron | 3.28% / 0.25% | 3.67% / 0.28% | 3.68% / 0.26% |
| I12 patrimony_of_autonomous_administration_ron | 91.57% / 8.4% | 91.78% / 8.19% | 92.01% / 7.96% |
| I13 net_turnover_ron | 19.94% / 3.84% | 20.61% / 3.81% | 20.51% / 3.35% |
| I14 total_income_ron | 0.22% / 20.11% | 0.21% / 20.23% | 0.19% / 19.26% |
| I15 total_expenses_ron | 10.41% / 1.01% | 10.18% / 0.91% | 8.98% / 0.77% |
| I16 gross_profit_ron | 0.46% / 42.61% | 0.46% / 44.9% | 0.4% / 43.24% |
| I17 gross_loss_ron | 0.75% / 67.39% | 0.7% / 64.92% | 0.63% / 65.44% |
| I18 net_profit_ron | 0.46% / 43.13% | 0.46% / 45.63% | 0.4% / 43.86% |
| I19 net_loss_ron | 0.75% / 66.88% | 0.69% / 64.19% | 0.63% / 64.82% |
| I20 average_employees | 34.44% / 5.36% | 35.82% / 5.11% | 36.87% / 4.97% |

## Anomalies found at source and how they were handled (disclosed)

- Kept legal entities with registry CUI = 0: 33,517; with missing/invalid CUI: 0. Delivered with cui blank; they cannot join to financials.
- Companies missing county: 146; missing locality: 161; missing postal code: 809,078; missing/invalid registration date: 0.
- Kept companies with no status row: 10 (status fields blank, is_active/is_deregistered false).
- Kept companies with no authorized CAEN row: 945,038.
- Status codes not in the official N_STARE_FIRMA table: none.
- Negative values by indicator/year (kept as filed; e.g. negative capital is economically meaningful, negative turnover is a source anomaly): {'2023 I1': 2852, '2023 I2': 4334, '2023 I3': 3789, '2023 I4': 3867, '2023 I5': 15346, '2023 I6': 1104, '2023 I7': 2085, '2023 I8': 641, '2023 I9': 97, '2023 I10': 299274, '2023 I13': 359, '2023 I14': 769, '2023 I15': 672, '2024 I1': 17, '2024 I2': 6093, '2024 I3': 45, '2024 I4': 5326, '2024 I5': 19967, '2024 I6': 7, '2024 I7': 2198, '2024 I8': 627, '2024 I9': 86, '2024 I10': 318734, '2024 I13': 384, '2024 I14': 945, '2024 I15': 957, '2025 I1': 21, '2025 I2': 6467, '2025 I3': 39, '2025 I4': 5619, '2025 I5': 21555, '2025 I6': 16, '2025 I7': 1962, '2025 I8': 588, '2025 I9': 52, '2025 I10': 295799, '2025 I13': 403, '2025 I14': 925, '2025 I15': 945}.
- Largest reported average-employee values (kept as filed): {'2023 I20 max employees': 55555555.0, '2024 I20 max employees': 24493.0, '2025 I20 max employees': 122690.0}.
- Postal codes are delivered as published, including legacy short forms; company names and localities remain in Romanian as published.
- The same CUI can appear on several registrations (e.g. branches of one legal entity); companies.csv is one row per registration, while financial_statements.csv is one row per CUI per year, so a filing joins to every registration carrying that CUI (has_financials_*).

## Currency and units

Monetary indicators are in RON (lei). The official definition files do not state a unit; RON follows from Accounting Law 82/1991 art. 3 (accounts kept in the national currency) and is therefore an inference, disclosed here and in the README. No scaling (thousands/millions) is applied. USD columns for net turnover, net profit and capital total use the ECB annual-average cross rate per filing year (Eurostat ert_bil_eur_a, source ECB): 2023: 4.9467/1.0813 = 4.574771 RON/USD; 2024: 4.9746/1.0824 = 4.595898 RON/USD; 2025: 5.0424/1.13 = 4.462301 RON/USD. The RON columns are authoritative.

## Free sample

- 400 companies, 281 financial rows (2023-2024 only), 2,418 authorized-activity rows; 0.0139% of companies, 0.0099% of financial rows. Systematic sample over registration numbers among companies registered on or before 2024-12-31; no 2025 financial data and has_financials_2025 blanked.

## Scope limits

- Legal entities only: PFA/II/PF/AF/IF excluded; ALT/N/A (branch-centred, official definition unconfirmed) and OC5/OC7 (unconfirmed) excluded; blank/unverified forms excluded. Legacy cooperative codes (OCC/OCR/OCM/OC/OC1/OC2/OC3) are included and marked legacy.
- Representative files (OD_REPREZENTANTI_*) were never downloaded or used; no representative/shareholder/personal data is included.
- Addresses stop at locality + county + postal code; street, number, building, staircase, floor and apartment are removed.
- Financials cover only companies that filed; absence of a row is not evidence about trading status. Figures are as filed/published, not audited or adjusted.
- Aggregates suppress cells based on fewer than 10 companies.
