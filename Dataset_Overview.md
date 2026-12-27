# Dataset Overview

**AI-Powered Credit Risk Analytics & Loan Default Prediction Platform**

| Attribute | Details |
|---|---|
| Project phase | Phase 3 – Data Understanding (Step 3.1) |
| Dataset | Home Credit Default Risk |
| Domain | Consumer lending / credit risk analytics |
| Source | [Home Credit Default Risk – Kaggle competition](https://www.kaggle.com/competitions/home-credit-default-risk/data) |
| Format | Relational CSV files; an Excel installment sample; column-definition metadata |
| Verification date | 27 December 2026 |
| Status | Partially verified against uploaded file contents; training data and original metadata still pending |

## 1. Purpose and business context

Lenders must balance credit losses against access to credit and sustainable growth. Home Credit's competition provides a lending case study involving applicants who may have limited conventional credit history. The project investigates whether application attributes, previous credit exposure and historical repayment behaviour can help explain and predict the dataset's repayment-difficulty outcome.

This is an independent portfolio project, not a commissioned Home Credit system or a production underwriting model. The intended deliverables are SQL business analysis, Python EDA and statistical testing, predictive modelling, explainable AI, Power BI reporting and a generative-AI decision-support prototype. The goal is to demonstrate an evidence-based credit-risk workflow, not to claim proven reductions in defaults or automatically approve or deny loans.

## 2. Source and verification boundaries

The source descriptions are based on the dataset description supplied in the conversation, the previous saved overview and available uploaded files. The Kaggle link identifies the dataset; the competition page and license terms were not independently retrieved for this revision.

Six complete CSV uploads and the 1,000-row installment workbook were accessible and parsed. Their recorded rows, header widths, sizes and selected identifier statistics below are measured from those files. The original application training CSV and both column-description formats were identified in earlier uploads but their backing content was unavailable for inspection in this session. The full installment CSV has not been uploaded; only the sample was available.

**Verification legend**

- **Verified:** measured directly from the accessible file.
- **Sample verified:** measured only from the supplied sample; not a population estimate.
- **Pending:** prior upload identified or expected source documented, but its actual bytes could not be inspected.
- **Expected:** schema or relationship described by the supplied dataset description or inferred from available field names; not a validated constraint.

No external copy was substituted for inaccessible uploads. Raw files were not modified. This is an overview, not a full data-quality audit.

## 3. Dataset inventory

Record counts exclude header rows. File sizes are exact bytes as measured locally. The term “full upload” means the complete uploaded file was readable, not that it has been checked for equality with the official Kaggle release.

| File | Rows | Columns | Size (bytes) | Grain | Role / status |
|---|---:|---:|---:|---|---|
| `application_train.csv` | Pending | 122 expected; unverified | Pending | One current application | Core; earlier upload inaccessible |
| `application_test.csv` | 48,744 | 121 | 26,567,651 | One current application | Optional, unlabeled scoring; verified |
| `bureau.csv` | 1,716,428 | 17 | 170,016,717 | One external credit account | Core; verified |
| `bureau_balance.csv` | 27,299,925 | 3 | 375,592,889 | One monthly bureau-account record | Advanced; verified |
| `previous_application.csv` | 1,670,214 | 37 | 404,973,293 | One previous application | Core; verified |
| `POS_CASH_balance.csv` | 10,001,358 | 8 | 392,703,158 | One monthly POS/cash-loan snapshot | Advanced; verified |
| `credit_card_balance.csv` | 3,840,312 | 23 | 424,582,605 | One monthly credit-card snapshot | Advanced; verified |
| `installments_payments.csv` | Pending | 8 expected; sample only verified | Pending | Installment/payment record | Core; full file not uploaded |
| `installments_payments_sample.xlsx` | 1,000 | 8 | 71,655 | Sample installment/payment record | Schema reference only; verified sample |
| `HomeCredit_columns_description.csv` | Pending | Pending | Pending | Column-definition metadata | Reference; earlier upload inaccessible |
| `HomeCredit_columns_description.xlsx` | Pending | Pending | Pending | Excel copy of column-definition metadata | Reference; earlier upload inaccessible |

**Measured totals:** 44,576,981 records across the six readable full CSV uploads (1,794,436,313 bytes, approximately 1.79 GB or 1.67 GiB), plus 1,000 sample installment records. This is a sum of records at different grains, not a count of unique customers or total loans. The six CSVs contain 209 physical column occurrences; the installment sample contributes 8. The 217-column sum is not a unique-feature count or a verified count of the complete competition schema.

**Column count reconciliation:** `previous_application.csv` contains 37 columns, not the earlier reported 38. The readable test table contains 121 columns and no `TARGET`. If the training table has its expected 122 fields and the full installment file matches the sample, the seven source table schemas (counting train/test as one shared application schema, including TARGET) would contain 218 table-column occurrences. That is a conditional calculation, not a validated count of the official metadata. Previously cited 219/221 metadata entries cannot be reconciled until the metadata is accessible. Counting train and test separately would count shared fields twice.

## 4. Dataset descriptions and analytical purpose

### 4.1 Current applications – application_train.csv and application_test.csv

The application table is the intended central entity: one row per current application. The training table is expected to include applicant characteristics, financial and employment attributes, proposed credit, external normalized scores and the binary label `TARGET`. The test table has an equivalent application-level purpose without the outcome; it is optional for this portfolio unless demonstrating scoring of unlabeled applications.

**Observed in application_test.csv:** 121 fields including `SK_ID_CURR`, `AMT_INCOME_TOTAL`, `AMT_CREDIT`, `AMT_ANNUITY`, `AMT_GOODS_PRICE`, `DAYS_BIRTH`, `DAYS_EMPLOYED`, `NAME_CONTRACT_TYPE`, `NAME_INCOME_TYPE`, `EXT_SOURCE_1`, `EXT_SOURCE_2`, `EXT_SOURCE_3`, and bureau-inquiry counts. `TARGET` is absent. `SK_ID_CURR` is non-null and unique in the verified test file.

**Business use:** applicant profiling, affordability proxies, application characteristics, outcome rates (training only), supervised model development (training only) and optional test scoring. External normalized scores should not be represented as verified FICO/CIBIL scores.

**Target interpretation (pending metadata confirmation):**

| Label | Interpretation |
|---|---|
| 1 | Repayment difficulties as defined by the competition target. |
| 0 | Not labelled as having repayment difficulties under that definition. |

Do not interpret 0 as guaranteed full repayment or 1 as a universally defined legal/regulatory default. The precise source target rule, observation horizon, class counts, training key uniqueness and train/test schema compatibility are not yet verified. Use “repayment-difficulty rate” or clearly qualify any dashboard “default rate” using this target definition.

### 4.2 External credit history – bureau.csv

Records previous credits reported by external financial institutions. `SK_ID_BUREAU` identifies the bureau credit; `SK_ID_CURR` links it to the applicant.

| Field group | Observed examples | Analytical value |
|---|---|---|
| Account classification | CREDIT_ACTIVE, CREDIT_TYPE, CREDIT_CURRENCY | Active/closed account mix and product exposure |
| Exposure | AMT_CREDIT_SUM, AMT_CREDIT_SUM_DEBT, AMT_CREDIT_SUM_LIMIT | Historical borrowing and debt burden |
| Delinquency | CREDIT_DAY_OVERDUE, AMT_CREDIT_MAX_OVERDUE, AMT_CREDIT_SUM_OVERDUE | Prior overdue behaviour |
| Relative timing | DAYS_CREDIT, DAYS_CREDIT_ENDDATE, DAYS_ENDDATE_FACT, DAYS_CREDIT_UPDATE | Recency and duration of credit history |

**Business use:** external loan count, active account count, historical outstanding debt and overdue exposure. Amounts should be interpreted in the supplied dataset's units; currency and timing consistency require profiling.

### 4.3 Monthly bureau history – bureau_balance.csv

The schema contains exactly `SK_ID_BUREAU`, `MONTHS_BALANCE` and `STATUS`. It provides monthly account status for previous external credits and is not a cash-balance amount table. The status coding needs confirmation from source metadata before calculating delinquency metrics.

**Business use:** historical status transitions, months with delinquency, persistence and severity of overdue status. Aggregate by bureau credit before customer-level aggregation. Missing historical months must not automatically be considered current or paid.

### 4.4 Previous Home Credit applications – previous_application.csv

Records previous applications with Home Credit, including requested credit, offered credit, product information, outcome and relative application timing.

| Field group | Observed examples | Analytical value |
|---|---|---|
| Identity | SK_ID_PREV, SK_ID_CURR | Application and applicant relationships |
| Application outcome | NAME_CONTRACT_STATUS, CODE_REJECT_REASON | Previous application outcome distribution |
| Loan amounts | AMT_APPLICATION, AMT_CREDIT, AMT_ANNUITY, AMT_DOWN_PAYMENT | Requested/offered credit and repayment obligations |
| Terms and timing | CNT_PAYMENT, RATE_INTEREST_PRIMARY, DAYS_DECISION, DAYS_FIRST_DUE | Term characteristics and application recency |
| Product and channel | NAME_CONTRACT_TYPE, NAME_PRODUCT_TYPE, CHANNEL_TYPE | Product mix and customer borrowing patterns |

**Business use:** prior application count, approval/refusal/cancellation patterns, requested-versus-offered amount and previous lending relationship. Previous application status does not reveal the current application's approval outcome.

### 4.5 POS and cash loans – POS_CASH_balance.csv

Monthly snapshots of previous point-of-sale and cash loans. The file contains `SK_ID_PREV`, `SK_ID_CURR`, `MONTHS_BALANCE`, `CNT_INSTALMENT`, `CNT_INSTALMENT_FUTURE`, `NAME_CONTRACT_STATUS`, `SK_DPD` and `SK_DPD_DEF`.

**Business use:** previous consumer-loan account status, remaining installment obligations, observed days past due and delinquency history. Monthly outstanding installment counts should not be summed across months as if they were independent obligations.

### 4.6 Credit card behaviour – credit_card_balance.csv

Monthly snapshots of historical credit-card accounts, including balances, actual credit limits, payments, drawdowns and overdue indicators.

| Field group | Observed examples | Analytical value |
|---|---|---|
| Identity/time | SK_ID_CURR, SK_ID_PREV, MONTHS_BALANCE | Customer, account and month |
| Credit exposure | AMT_BALANCE, AMT_CREDIT_LIMIT_ACTUAL, AMT_TOTAL_RECEIVABLE | Observed debt and utilization |
| Payment behaviour | AMT_PAYMENT_CURRENT, AMT_PAYMENT_TOTAL_CURRENT, AMT_INST_MIN_REGULARITY | Payment patterns and minimum obligations |
| Drawings | AMT_DRAWINGS_ATM_CURRENT, AMT_DRAWINGS_CURRENT, CNT_DRAWINGS_CURRENT | Historical borrowing behaviour |
| Delinquency | SK_DPD, SK_DPD_DEF, NAME_CONTRACT_STATUS | Past-due and account-status indicators |

**Business use:** balance-to-limit ratios (where limits are positive and comparable), recent balances, utilization variability, delinquency and payment behaviour. Snapshot balances are not additive over time. Distinguish amount fields from transaction counts; the file is not a complete transaction ledger.

### 4.7 Installment repayment behaviour – sample versus full file

**Available file:** `installments_payments_sample.xlsx`. Worksheet `installments_payments` contains exactly 1,000 data rows and 8 columns; an additional worksheet named `Sheet1` is empty. The sample contains 965 distinct `SK_ID_CURR` values and 970 distinct `SK_ID_PREV` values, with no missing values in those two identifiers.

| Verified sample column | Intended meaning |
|---|---|
| SK_ID_PREV | Previous loan/application identifier |
| SK_ID_CURR | Current application/applicant identifier |
| NUM_INSTALMENT_VERSION | Installment schedule version |
| NUM_INSTALMENT_NUMBER | Installment number |
| DAYS_INSTALMENT | Scheduled payment timing in relative days |
| DAYS_ENTRY_PAYMENT | Actual payment timing in relative days |
| AMT_INSTALMENT | Scheduled installment amount |
| AMT_PAYMENT | Actual payment amount |

**Business use of the full file:** late-payment frequency, delay days, underpayment, missed-payment indicators and historical repayment consistency. Multiple payment records may relate to a single installment; group by the appropriate loan/schedule/installment grain and account for partial payments before counting missed or late payments. Validate the exact grain and missing-date semantics against the full file.

**Important limitation:** this is a convenience sample supplied for schema documentation, not a verified random sample. It cannot be used to estimate population-level default, delinquency, missing-payment or late-payment rates, model performance, full row counts or full key coverage. The full `installments_payments.csv` is required locally before population-level feature engineering.

### 4.8 Column-description metadata

The previously uploaded CSV and Excel versions are intended to provide source field definitions and identify the owning tables. Neither was readable in the current session. Therefore business meanings in this overview are working interpretations rather than a line-by-line confirmation against the official dictionary. Re-upload one accessible version to reconcile its rows, repeated entries, names, and coverage against source headers. Preserve the official descriptions as reference rather than replacing them with AI-generated definitions.

## 5. Data relationships and grain

The following logical ER model is **proposed**. Solid relationships represent intended join paths, not enforced foreign-key constraints. Train and test are parallel partitions of the current-application entity, not tables to join on identical IDs.

```mermaid
erDiagram
    APPLICATION ||--o{ BUREAU : "SK_ID_CURR"
    BUREAU ||--o{ BUREAU_BALANCE : "SK_ID_BUREAU"
    APPLICATION ||--o{ PREVIOUS_APPLICATION : "SK_ID_CURR"
    PREVIOUS_APPLICATION ||--o{ POS_CASH_BALANCE : "SK_ID_PREV"
    PREVIOUS_APPLICATION ||--o{ CREDIT_CARD_BALANCE : "SK_ID_PREV"
    PREVIOUS_APPLICATION ||--o{ INSTALLMENTS_PAYMENTS : "SK_ID_PREV"
```

The three Home Credit historical child tables are siblings, not sequential joins through one another. Each also contains `SK_ID_CURR`. Bureau balance has only `SK_ID_BUREAU` and needs the bureau table to map records back to an applicant.

### 5.1 Verified identifier statistics

The following counts are distinct non-null IDs from the accessible complete CSVs (and the installment sample). A repeated ID is natural in a one-to-many or monthly table; it is not automatically a duplicate record.

| File | Distinct SK_ID_CURR | Distinct SK_ID_PREV | Distinct SK_ID_BUREAU | Missing identifiers checked |
|---|---:|---:|---:|---|
| `application_test.csv` | 48,744 | — | — | 0 in listed ID fields |
| `bureau.csv` | 305,811 | — | 1,716,428 | 0 in listed ID fields |
| `bureau_balance.csv` | — | — | 817,395 | 0 in listed ID fields |
| `previous_application.csv` | 338,857 | 1,670,214 | — | 0 in listed ID fields |
| `POS_CASH_balance.csv` | 337,252 | 936,325 | — | 0 in listed ID fields |
| `credit_card_balance.csv` | 103,558 | 104,307 | — | 0 in listed ID fields |
| `installments_payments_sample.xlsx` | 965 | 970 | — | 0 in listed ID fields (sample only) |

Uniqueness is directly established for `application_test.SK_ID_CURR`, `bureau.SK_ID_BUREAU` and `previous_application.SK_ID_PREV` in the verified files since their distinct non-null counts equal their row counts. Composite monthly and installment keys, complete-row duplicates and train key uniqueness are not validated.

### 5.2 Cross-file key coverage — verified exceptions

The checks below compare sets of distinct child identifiers against the corresponding available parent file. These are counts of distinct IDs, not counts of unmatched child rows.

| Child file | Parent | Join key | Distinct child IDs | Child IDs not found in parent |
|---|---|---|---:|---:|
| `bureau_balance.csv` | `bureau.csv` | `SK_ID_BUREAU` | 817,395 | 43,041 (5.27%) |
| `POS_CASH_balance.csv` | `previous_application.csv` | `SK_ID_PREV` | 936,325 | 37,422 (4.00%) |
| `credit_card_balance.csv` | `previous_application.csv` | `SK_ID_PREV` | 104,307 | 11,372 (10.90%) |
| `installments_payments_sample.xlsx` | `previous_application.csv` | SK_ID_PREV | 970 | 93 (9.59%; sample only) |

These exceptions must be investigated during the Data Quality Assessment. They may reflect coverage differences, source filtering, or incomplete relationships; no root cause is established. Do not discard unmatched history without documenting a policy and quantifying the affected records. Preserve the current application's grain with left joins and record missing-history indicators. Validate customer/account pair consistency and orphan row counts before creating final features. Current-application coverage across train and test cannot be assessed fully because train is unavailable.

## 6. Analytical base table design (planned)

The model and dashboard should not use a flat raw join of the multi-grain files. A direct join of bureau history to previous applications and monthly/payment records would multiply records and distort denominators and monetary totals.

1. Validate `application_train.SK_ID_CURR` and preserve one row per current application (the intended training grain).
2. Aggregate bureau monthly status to `SK_ID_BUREAU`, then attach to bureau accounts, then aggregate to `SK_ID_CURR`.
3. Aggregate POS/cash, credit-card and installment records independently at the previous-account and/or customer level; document time windows and treatment of unmatched historical IDs.
4. Summarize previous applications and join only validated applicant-level tables on `SK_ID_CURR`.
5. Assert that each aggregate is unique at the intended key and that left joins preserve the exact application row count.
6. Preserve original raw tables; output a reproducible analytical base table and a separate model feature matrix. Exclude identifiers and target from model features.
7. Fit preprocessing and models on training folds only; validate performance on held-out labelled training records. Reserve the unlabeled test file for optional scoring, not validation.

| Feature group | Illustrative features (not yet calculated) |
|---|---|
| Applicant/application | Age derived from relative birth days; employment tenure after sentinel handling; requested-credit-to-income ratio; annuity-to-income ratio with compatible periods |
| External credit | Prior credit count; active credit count; debt exposure; overdue amount; monthly delinquency indicators |
| Previous applications | Count; approved/refused proportions; recent application timing; requested/offered amount ratio |
| Repayment | Late-payment share; days late; installment amount shortfall; payment frequency (full file required) |
| POS/cash and credit-card | Recent utilization; maximum observed past-due days; outstanding-installment indicators; account status history |

Ratios require valid denominators, appropriate units, and source definition checks. Treat all derived features as proposals requiring validation, not verified business findings. Restrict model inputs to information available at the current application date to prevent leakage. Investigate relative timing fields and any sentinel values before training.

## 7. Project-level analytical opportunities and boundaries

| Analysis | Questions / intended outputs | Supporting files |
|---|---|---|
| Applicant and portfolio profiling | Application counts, income and credit distributions, repayment-difficulty share by segment | application_train (pending) |
| Credit exposure and historical obligations | Prior credits, active accounts, observed debt/overdue amounts | bureau |
| Previous application behaviour | Previous approval/refusal patterns, product and amount summaries | previous_application |
| Historical delinquency | Monthly status patterns, past-due indicators and installment delay metrics | bureau_balance, POS_CASH_balance, credit_card_balance, full installments_payments (pending) |
| Feature engineering and prediction | Compare predictive models, calibration, precision/recall, PR-AUC and ROC-AUC on held-out labelled data | Application training and applicant-level historical aggregates |
| Explainable AI and business reporting | Global/individual model explanations, cohort dashboards, aggregate risk summaries | Validated analytical table and held-out model results |

For fairness, demographic, regional and other potentially sensitive proxy fields may be investigated to audit disparate outcomes, but their use in training requires a documented policy and review. Model explanations show associations in the model, not proven causes. The generative-AI prototype should summarize verified model outputs rather than invent borrower facts, risk scores or lending decisions.

**Not established by this dataset overview:** actual repayment-difficulty rates, class distribution, approved-loan rate for current applications, real account-level transactions, verified conventional credit score, recovery/LGD, EAD at default, named geographic regions, actual business loss savings or future model performance. Any expected-loss scenario would need separately justified PD, LGD and EAD assumptions and must be labelled hypothetical.

## 8. File selection and local repository organization

| Priority | Files | Purpose |
|---|---|---|
| Core | application_train, bureau, previous_application, full installments_payments | Initial labelled analytical dataset and historical risk features |
| Advanced | bureau_balance, POS_CASH_balance, credit_card_balance | Monthly behavioural feature enrichment |
| Optional | application_test | Unlabeled scoring demonstration |
| Schema reference | installments_payments_sample.xlsx | Documentation only, never a substitute for full population |
| Metadata | HomeCredit_columns_description (CSV or XLSX) | Official field interpretation after retrieval |

Recommended repository paths, retaining the project's existing phase numbering:

```text
AI-Credit-Risk-Analytics/
├── README.md
├── 01_Business_Understanding/
├── 02_Domain_Knowledge/
├── 03_Data_Understanding/
│   ├── Dataset_Overview.md
│   ├── Data_Inventory.md
│   ├── Full_Data_Dictionary.xlsx
│   ├── Analytical_Data_Dictionary.md
│   ├── Entity_Relationship_Model.md
│   ├── Data_Mapping_and_Feature_Plan.md
│   └── Data_Quality_Assessment.md
├── 04_Data_Preparation/
└── data/
    ├── raw/             # Original files kept locally
    ├── samples/         # Documentation sample, subject to source terms
    └── processed/       # Reproducible analytical outputs
```

Keep original datasets unchanged. Do not publish raw or row-level derived data unless competition rules and privacy considerations permit it. Add local raw/processed data and secrets to `.gitignore`; publish source acquisition instructions, profiling scripts, aggregate results, documentation and permitted artifacts. Store API credentials outside the repository.

## 9. Verification checklist and next steps

| Check | Status | Required action |
|---|---|---|
| Six accessible CSVs read and counted | Complete | Retain exact counts for Data Inventory |
| Test target absence and key uniqueness | Complete | Compare schema with train once available |
| Sample worksheet structure | Complete | Retain sample-only restriction |
| Selected parent-key uniqueness | Complete for bureau, previous application and test | Check train key and candidate composite keys |
| Distinct child-key coverage | Partial; unmatched IDs observed | Investigate orphan records and pair consistency |
| Training CSV schema/row counts/target distribution | Pending | Re-upload or profile full original locally |
| Official metadata definitions and column count | Pending | Re-upload accessible CSV or XLSX version and compare to headers |
| Full installment CSV counts and key coverage | Pending | Profile original file locally; no full upload necessary if reproducible counts are supplied |
| Types, missing values outside IDs, duplicate rows, sentinels, outliers | Pending | Execute full profiling in Data Quality Assessment |
| Feature definitions, chronology and data leakage | Pending | Validate before modelling |
| Dataset license/redistribution terms | Pending | Check competition rules before publishing |

**Immediate next deliverable:** `Data_Inventory.md` (Step 3.2), incorporating the verified measurements above and a reproducible local profiling procedure for the missing training, metadata and installment files. Follow with the full data dictionary, analytical feature selection, ER model and data-quality report.

## 10. Conclusion

The accessible Home Credit files provide a substantial, multi-grain foundation for the planned end-to-end credit risk analytics project. The data collection is not yet fully verified: the training file and official metadata are inaccessible in this session, the full installment file remains local, and the verified historical files show material parent-key coverage gaps. These limitations are deliberately disclosed so that future insights, models, and GitHub documentation can be supported by reproducible evidence.

## Appendix A. Observed schema reference

The following lists are exact header names in their original order for all six accessible CSVs and the installment sample. The test header is not a verified training header. Field descriptions and inferred data types belong in the separate data dictionary.

### application_test.csv (121 fields)

```text
SK_ID_CURR, NAME_CONTRACT_TYPE, CODE_GENDER, FLAG_OWN_CAR, FLAG_OWN_REALTY, CNT_CHILDREN,
AMT_INCOME_TOTAL, AMT_CREDIT, AMT_ANNUITY, AMT_GOODS_PRICE, NAME_TYPE_SUITE, NAME_INCOME_TYPE,
NAME_EDUCATION_TYPE, NAME_FAMILY_STATUS, NAME_HOUSING_TYPE, REGION_POPULATION_RELATIVE, DAYS_BIRTH,
DAYS_EMPLOYED, DAYS_REGISTRATION, DAYS_ID_PUBLISH, OWN_CAR_AGE, FLAG_MOBIL, FLAG_EMP_PHONE,
FLAG_WORK_PHONE, FLAG_CONT_MOBILE, FLAG_PHONE, FLAG_EMAIL, OCCUPATION_TYPE, CNT_FAM_MEMBERS,
REGION_RATING_CLIENT, REGION_RATING_CLIENT_W_CITY, WEEKDAY_APPR_PROCESS_START,
HOUR_APPR_PROCESS_START, REG_REGION_NOT_LIVE_REGION, REG_REGION_NOT_WORK_REGION,
LIVE_REGION_NOT_WORK_REGION, REG_CITY_NOT_LIVE_CITY, REG_CITY_NOT_WORK_CITY,
LIVE_CITY_NOT_WORK_CITY, ORGANIZATION_TYPE, EXT_SOURCE_1, EXT_SOURCE_2, EXT_SOURCE_3,
APARTMENTS_AVG, BASEMENTAREA_AVG, YEARS_BEGINEXPLUATATION_AVG, YEARS_BUILD_AVG, COMMONAREA_AVG,
ELEVATORS_AVG, ENTRANCES_AVG, FLOORSMAX_AVG, FLOORSMIN_AVG, LANDAREA_AVG, LIVINGAPARTMENTS_AVG,
LIVINGAREA_AVG, NONLIVINGAPARTMENTS_AVG, NONLIVINGAREA_AVG, APARTMENTS_MODE, BASEMENTAREA_MODE,
YEARS_BEGINEXPLUATATION_MODE, YEARS_BUILD_MODE, COMMONAREA_MODE, ELEVATORS_MODE, ENTRANCES_MODE,
FLOORSMAX_MODE, FLOORSMIN_MODE, LANDAREA_MODE, LIVINGAPARTMENTS_MODE, LIVINGAREA_MODE,
NONLIVINGAPARTMENTS_MODE, NONLIVINGAREA_MODE, APARTMENTS_MEDI, BASEMENTAREA_MEDI,
YEARS_BEGINEXPLUATATION_MEDI, YEARS_BUILD_MEDI, COMMONAREA_MEDI, ELEVATORS_MEDI, ENTRANCES_MEDI,
FLOORSMAX_MEDI, FLOORSMIN_MEDI, LANDAREA_MEDI, LIVINGAPARTMENTS_MEDI, LIVINGAREA_MEDI,
NONLIVINGAPARTMENTS_MEDI, NONLIVINGAREA_MEDI, FONDKAPREMONT_MODE, HOUSETYPE_MODE, TOTALAREA_MODE,
WALLSMATERIAL_MODE, EMERGENCYSTATE_MODE, OBS_30_CNT_SOCIAL_CIRCLE, DEF_30_CNT_SOCIAL_CIRCLE,
OBS_60_CNT_SOCIAL_CIRCLE, DEF_60_CNT_SOCIAL_CIRCLE, DAYS_LAST_PHONE_CHANGE, FLAG_DOCUMENT_2,
FLAG_DOCUMENT_3, FLAG_DOCUMENT_4, FLAG_DOCUMENT_5, FLAG_DOCUMENT_6, FLAG_DOCUMENT_7,
FLAG_DOCUMENT_8, FLAG_DOCUMENT_9, FLAG_DOCUMENT_10, FLAG_DOCUMENT_11, FLAG_DOCUMENT_12,
FLAG_DOCUMENT_13, FLAG_DOCUMENT_14, FLAG_DOCUMENT_15, FLAG_DOCUMENT_16, FLAG_DOCUMENT_17,
FLAG_DOCUMENT_18, FLAG_DOCUMENT_19, FLAG_DOCUMENT_20, FLAG_DOCUMENT_21, AMT_REQ_CREDIT_BUREAU_HOUR,
AMT_REQ_CREDIT_BUREAU_DAY, AMT_REQ_CREDIT_BUREAU_WEEK, AMT_REQ_CREDIT_BUREAU_MON,
AMT_REQ_CREDIT_BUREAU_QRT, AMT_REQ_CREDIT_BUREAU_YEAR
```

### bureau.csv (17 fields)

```text
SK_ID_CURR, SK_ID_BUREAU, CREDIT_ACTIVE, CREDIT_CURRENCY, DAYS_CREDIT, CREDIT_DAY_OVERDUE,
DAYS_CREDIT_ENDDATE, DAYS_ENDDATE_FACT, AMT_CREDIT_MAX_OVERDUE, CNT_CREDIT_PROLONG, AMT_CREDIT_SUM,
AMT_CREDIT_SUM_DEBT, AMT_CREDIT_SUM_LIMIT, AMT_CREDIT_SUM_OVERDUE, CREDIT_TYPE, DAYS_CREDIT_UPDATE,
AMT_ANNUITY
```

### bureau_balance.csv (3 fields)

```text
SK_ID_BUREAU, MONTHS_BALANCE, STATUS
```

### previous_application.csv (37 fields)

```text
SK_ID_PREV, SK_ID_CURR, NAME_CONTRACT_TYPE, AMT_ANNUITY, AMT_APPLICATION, AMT_CREDIT,
AMT_DOWN_PAYMENT, AMT_GOODS_PRICE, WEEKDAY_APPR_PROCESS_START, HOUR_APPR_PROCESS_START,
FLAG_LAST_APPL_PER_CONTRACT, NFLAG_LAST_APPL_IN_DAY, RATE_DOWN_PAYMENT, RATE_INTEREST_PRIMARY,
RATE_INTEREST_PRIVILEGED, NAME_CASH_LOAN_PURPOSE, NAME_CONTRACT_STATUS, DAYS_DECISION,
NAME_PAYMENT_TYPE, CODE_REJECT_REASON, NAME_TYPE_SUITE, NAME_CLIENT_TYPE, NAME_GOODS_CATEGORY,
NAME_PORTFOLIO, NAME_PRODUCT_TYPE, CHANNEL_TYPE, SELLERPLACE_AREA, NAME_SELLER_INDUSTRY,
CNT_PAYMENT, NAME_YIELD_GROUP, PRODUCT_COMBINATION, DAYS_FIRST_DRAWING, DAYS_FIRST_DUE,
DAYS_LAST_DUE_1ST_VERSION, DAYS_LAST_DUE, DAYS_TERMINATION, NFLAG_INSURED_ON_APPROVAL
```

### POS_CASH_balance.csv (8 fields)

```text
SK_ID_PREV, SK_ID_CURR, MONTHS_BALANCE, CNT_INSTALMENT, CNT_INSTALMENT_FUTURE, NAME_CONTRACT_STATUS,
SK_DPD, SK_DPD_DEF
```

### credit_card_balance.csv (23 fields)

```text
SK_ID_PREV, SK_ID_CURR, MONTHS_BALANCE, AMT_BALANCE, AMT_CREDIT_LIMIT_ACTUAL,
AMT_DRAWINGS_ATM_CURRENT, AMT_DRAWINGS_CURRENT, AMT_DRAWINGS_OTHER_CURRENT,
AMT_DRAWINGS_POS_CURRENT, AMT_INST_MIN_REGULARITY, AMT_PAYMENT_CURRENT, AMT_PAYMENT_TOTAL_CURRENT,
AMT_RECEIVABLE_PRINCIPAL, AMT_RECIVABLE, AMT_TOTAL_RECEIVABLE, CNT_DRAWINGS_ATM_CURRENT,
CNT_DRAWINGS_CURRENT, CNT_DRAWINGS_OTHER_CURRENT, CNT_DRAWINGS_POS_CURRENT,
CNT_INSTALMENT_MATURE_CUM, NAME_CONTRACT_STATUS, SK_DPD, SK_DPD_DEF
```

### installments_payments_sample.xlsx (8 fields)

```text
SK_ID_PREV, SK_ID_CURR, NUM_INSTALMENT_VERSION, NUM_INSTALMENT_NUMBER, DAYS_INSTALMENT,
DAYS_ENTRY_PAYMENT, AMT_INSTALMENT, AMT_PAYMENT
```

## Appendix B. Reproducibility note

Counts were computed by parsing CSV headers and reading selected identifier/target/status fields in Pandas chunks of 500,000 rows; record counts are parsed data rows, and unique identifiers are distinct non-null values. The installment workbook was read using Pandas with the Excel engine to obtain worksheet dimensions and identifier counts. Parent-key comparisons used set differences of distinct non-null IDs. This is not a full cell-level data validation; no all-column null-rate, duplicate-row or distribution claims are made.

*End of dataset overview.*

