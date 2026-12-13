# Healthcare Operations & Financial Intelligence

**An end-to-end healthcare analytics project using SQL, Python and Power BI to examine healthcare encounter activity, procedure utilisation, recorded claim costs and payer coverage, translating operational data into management decision support.**

## Project Overview

Healthcare organisations need reliable information about service demand, resource utilisation and financial patterns to support operational planning and prioritisation.

This project analyses five related healthcare datasets to develop an integrated view of encounter activity, encounter classes, procedure utilisation, recorded claim costs and payer coverage.

The objective is to help healthcare operations managers, finance and billing teams, and management identify patterns that require attention, understand how costs and recorded payer contributions are distributed, and prioritise further operational investigation.

The analysis is descriptive. It identifies patterns and potential areas for review; it does not establish clinical causation, actual cash received or verified provider expenditure.

## Business Questions

The project investigates the following questions:

1. How have healthcare encounter volumes changed over time?
2. Which encounter classes account for the largest proportion of healthcare activity?
3. How long do encounters typically last, and how many exceed 24 hours?
4. How are recorded claim costs distributed across encounter classes?
5. What proportion of encounters have zero recorded payer coverage?
6. Which procedures are performed most frequently?
7. Which procedures have the highest average base costs, and how does their frequency affect aggregate cost?
8. How do recorded claim costs and payer coverage vary across payers?

**Additional business objective:** Understand patient return visits and distinguish repeat encounters from clinically defined readmissions. A dedicated return-visit analysis remains to be completed and validated.

## Dataset Overview

Five datasets were used to support the analysis.

| Dataset | Records | Columns | Purpose |
|---|---:|---:|---|
| Encounters | 27,891 | 14 | Encounter dates, classes, costs and payer coverage |
| Patients | 974 | 20 | Patient-level information and demographic attributes |
| Procedures | 47,701 | 9 | Procedure utilisation and base costs |
| Payers | 10 | 7 | Payer identification and details |
| Organizations | 1 | 8 | Healthcare organisation information |

The **Encounters** dataset serves as the central analytical table. It connects to patient, organisation and payer information, while the Procedures dataset is linked to encounters using the encounter identifier.

### Data Quality Assessment

The inspection and validation process covered:

- Dataset structure, record counts and field types.
- Missing values and their potential analytical implications.
- Full-row duplicate checks.
- Primary key uniqueness.
- Foreign key and referential integrity checks.
- Date conversion and date-sequence validation.
- Financial field checks for missing, negative and zero values.
- Categorical profiling and procedure description review.
- Procedure-to-encounter patient ID consistency.

Reported validation results:

- No identical full-row duplicates were identified.
- No primary key uniqueness or missing-key issues were identified in the four assessed key-based tables.
- No unmatched records were identified in the tested dataset relationships.
- No procedure-to-encounter patient ID mismatches were identified.
- No invalid recorded dates or negative encounter/procedure date sequences were identified.
- No negative or missing values were identified in the assessed financial fields.

Missing values were not automatically replaced. Their meaning and impact were considered before deciding how they should be handled.

## Tools and Technologies

| Tool | Application |
|---|---|
| SQL | Database setup, querying and analytical investigation |
| Python | Data inspection, profiling and validation |
| Pandas / NumPy | Data manipulation and numerical analysis, where used |
| Power BI | Data modelling, KPI development and interactive reporting |
| Power Query | Data preparation and transformation |
| DAX | Dashboard measures and calculated KPIs |
| Excel | Supporting calculations and validation evidence |

## Analytical Approach

The project followed an end-to-end business intelligence workflow:

1. **Business understanding:** Defined the operational problem, intended users, analytical questions and success criteria.
2. **Data understanding:** Inspected the five datasets, their structures, fields and relationships.
3. **Data quality assessment:** Evaluated missing values, duplicates, identifiers, date validity and financial fields.
4. **Data preparation:** Prepared the datasets for analysis while preserving the original source records.
5. **Data modelling:** Established relationships between encounters and supporting datasets.
6. **Exploratory analysis:** Investigated encounter trends, service categories, costs, payer coverage and procedure utilisation.
7. **KPI development:** Defined operational and financial indicators for management reporting.
8. **Dashboard development:** Used Power BI to consolidate the analysis into an interactive reporting experience.
9. **Management recommendations:** Identified patterns requiring operational or financial follow-up.

## Key Findings

### 1. Encounter Activity

- **27,891** recorded encounters were analysed.
- The analysis covered January 2011 to February 2022.
- 2014 recorded the highest annual encounter volume, with **3,885 encounters**.
- Ambulatory encounters accounted for **12,537 (44.95%)** of total encounters.
- Outpatient encounters accounted for **6,300 (22.59%)**.
- Combined, ambulatory and outpatient services represented **67.54%** of recorded encounters.

**Management implication:** Ambulatory and outpatient services represent the largest share of activity. Their demand patterns should inform capacity, staffing and scheduling reviews.

### 2. Encounter Duration

- Average recorded encounter duration: **7.27 hours**.
- Encounters exceeding 24 hours: **75**.
- These represented **0.27%** of valid encounters.
- No negative encounter durations were identified.

**Management implication:** The 75 exceptional records warrant review to distinguish genuine extended encounters from documentation or timestamp issues.

### 3. Claim Cost Distribution

- Total recorded claim cost: **101,514,375.52**.
- Ambulatory encounters contributed **36,283,440.84**, representing **35.74%** of total recorded claim cost.
- Inpatient encounters had the highest average claim cost per encounter at **7,761.35**.
- Outpatient encounters had the lowest average at **2,237.30**.
- Urgent care contributed **23.00%** of total recorded claim costs.

**Management implication:** Aggregate cost and average cost provide different perspectives. Management should review both service volume and average cost when investigating resource utilisation and cost drivers.

### 4. Payer Coverage

- Total recorded payer coverage: **31,097,506.99**.
- Average recorded payer coverage per encounter: **1,114.97**.
- Encounters with zero recorded payer coverage: **13,586 (48.71%)**.
- Payer coverage represented approximately **30.63%** of total recorded claim cost.
- **13,497** encounters had positive claim costs but zero recorded payer coverage.

**Management implication:** The zero-coverage records warrant further investigation into payer registration, eligibility, billing processes and claim submission. Zero recorded coverage does not prove that a claim was rejected, unpaid or uncollectible.

### 5. Procedure Utilisation

The Procedures dataset contained **47,701 records** across **163 code-description combinations**.

The most frequently recorded procedure combinations included:

| Procedure | Records | Share |
|---|---:|---:|
| Assessment of health and social care needs | 4,596 | 9.64% |
| Hospice care | 4,098 | 8.59% |
| Depression screening — combination 1 | 3,614 | 7.58% |
| Depression screening — combination 2 | 3,614 | 7.58% |
| Assessment of substance use | 2,906 | 6.09% |

**Management implication:** Procedure utilisation reporting can help management monitor service demand and identify areas for further capacity and resource planning.

### 6. Procedure Cost Analysis

The analysis distinguished average procedure base cost from aggregate base cost.

Examples include:

- Admit to ICU: average base cost of **206,260.40** across 5 records.
- Coronary artery bypass grafting: average of **47,085.89** across 9 records.
- Hemodialysis: average of **29,299.56** across 27 records.
- Electrical cardioversion: average of **25,903.11** across 1,383 records, with aggregate base cost of **35,824,002**.

**Management implication:** Low-frequency procedures can have high average costs, while frequently performed procedures can contribute substantially to aggregate cost. Both measures should be monitored.

### 7. Payer-Level Cost Patterns

- Medicaid recorded the highest average claim cost at **6,205.22** across 1,443 encounters.
- NO_INSURANCE accounted for **8,807 encounters** and the largest aggregate claim cost at **49,259,290.16**.
- Medicare recorded the highest encounter volume, with **11,371 encounters**.
- Dual Eligible recorded the lowest average claim cost at **1,696.19**.

**Management implication:** Differences across payer categories warrant investigation alongside encounter mix, service complexity and patient characteristics. The observed differences do not establish that payer arrangements cause higher or lower costs.

## Management Recommendations

Based on the reported findings, four areas were identified for further review.

| Priority area | Evidence | Recommended management action |
|---|---|---|
| Payer coverage | 13,586 encounters had zero recorded coverage | Review payer registration, eligibility, billing and claim submission records |
| Encounter cost patterns | Ambulatory and urgent care contributed 58.74% of total recorded claim costs | Investigate service mix, resource utilisation and cost drivers |
| Procedure utilisation | 47,701 procedure records across 163 code-description combinations | Monitor high-frequency procedures alongside their costs and resource requirements |
| Extended encounters | 75 encounters exceeded 24 hours | Review exceptional cases for workflow delays, documentation issues and operational bottlenecks |

These are investigation priorities, not conclusions that the organisation has billing failures, inefficiencies or inappropriate clinical activity.

## Dashboard KPIs

The Power BI reporting model includes the following KPI definitions:

| KPI | Definition |
|---|---|
| Total Encounters | Distinct count of encounter IDs |
| Total Claim Cost | Sum of recorded encounter claim costs |
| Average Claim Cost | Total claim cost divided by total encounters |
| Total Payer Coverage | Sum of recorded payer coverage |
| Payer Coverage Rate | Total payer coverage divided by total claim cost |
| Zero-Coverage Encounters | Distinct encounters with zero recorded payer coverage |
| Total Procedures | Number of procedure records |
| Average Procedure Base Cost | Average recorded procedure base cost |
| Total Procedure Base Cost | Sum of procedure base costs |
| Average Encounter Duration | Average elapsed time between encounter start and stop |
| Encounters Over 24 Hours | Number of encounters with elapsed duration exceeding 24 hours |
| Procedures per Encounter | Total procedures divided by total encounters |
| Distinct Procedure Types | Unique procedure code-description combinations |

An additional calculated indicator, **Uncovered Claim Cost**, is defined as total claim cost less recorded payer coverage. It represents a coverage-gap indicator, not confirmed patient debt or an unpaid balance.

## Data Limitations and Responsible Interpretation

The findings must be interpreted within the limitations of the available data.

1. **Missing reason fields:** Approximately 70.06% of encounter reason codes and 77.45% of procedure reason codes were missing. Reason-based analysis may therefore be incomplete.
2. **Missing death dates:** Missing patient death dates do not establish that those patients were alive.
3. **Zero payer coverage:** Zero recorded coverage does not establish that the encounter was uninsured, rejected or unpaid.
4. **Claim costs:** Recorded claim costs may not represent actual provider expenditure or final amounts paid.
5. **Currency:** The currency associated with the recorded financial values has not yet been confirmed. No currency symbol is assigned.
6. **Single organisation:** Only one healthcare organisation is represented, preventing meaningful organisation-level comparisons.
7. **Repeat encounters:** Multiple encounters for the same patient cannot automatically be interpreted as readmissions or poor care outcomes.
8. **Procedure costs:** Procedure base costs are not necessarily billed amounts or reimbursed amounts. Low-frequency procedure averages may also be less stable.
9. **Partial calendar years:** 2011 and 2022 are incomplete years and should not be compared directly with complete calendar years without adjustment.
10. **Clinical context:** The analysis does not establish clinical necessity, quality of care, treatment outcomes or causality.

Patient names, addresses and unnecessary identifying information should not be included in public reports or repository files. Only data that is appropriately authorised for public release should be uploaded.

## Repository Structure

The repository is organised to separate business understanding, data preparation, analysis, dashboard outputs and supporting documentation.

```text
healthcare-operations-financial-intelligence/
│
├── README.md
│
├── 01_business_understanding/
│   └── Business_Problem.md
│
├── 02_data_understanding/
│   ├── Dataset_Inventory.md
│   ├── Data_Quality_Assessment.md
│   └── data_dictionary.csv
│
├── 03_data_preparation/
│   └── Healthcare_Data_Inspection_and_Validation.ipynb
│
├── 04_sql/
│   ├── create_hospital_db.sql
│   └── hospital_analytics_questions.sql
│
├── 05_analysis/
│   └── Healthcare_Operations_Analysis.ipynb
│
├── 06_dashboard/
│   ├── Healthcare_Operations_Financial_Intelligence.pbix
│   └── screenshots/
│
├── 07_validation/
│   ├── KPI_Definitions.xlsx
│   └── Validation_Evidence.xlsx
│
├── 08_documentation/
│   ├── Success_Criteria.md
│   ├── Professional_Standards.md
│   └── Methodology_and_Limitations.md
│
└── 09_management_reporting/
    └── Executive_Summary.md
```

*This represents the intended repository organisation. File names and folders should be adjusted to match the actual published contents.*

## How to Explore the Project

1. Start with this README to understand the business problem and key findings.
2. Review the business problem and dataset documentation.
3. Explore the data inspection and validation notebook.
4. Review the SQL scripts for database setup and analytical queries.
5. Follow the analysis notebook to understand the calculations and findings.
6. Open the Power BI file to explore the dashboard and interactive reporting.
7. Review KPI definitions, validation evidence and management recommendations.

**Database safety:** Inspect `create_hospital_db.sql` before execution. It drops and recreates a database named `hospital_db`; execute it only in an isolated practice environment, never against a production or important existing database.

## Project Status

The business problem, dataset assessment, analytical questions, reported findings and KPI definitions have been documented.

The following items require final confirmation before the project is presented as fully validated:

- Reconciliation of dataset inventory totals against the original CSV files.
- Independent validation of dashboard KPIs against source calculations.
- Confirmation of dashboard filter behaviour.
- Completion or explicit exclusion of the patient return-visit analysis.
- Confirmation of the currency and dataset source attribution.
- Final review of public data-sharing permissions and repository contents.

## Conclusion

This project demonstrates how healthcare operational and financial datasets can be transformed into structured management information.

By combining encounter trends, service utilisation, procedure costs and recorded payer coverage, the analysis identifies areas that healthcare operations and finance teams can investigate further.

The intended outcome is a more informed approach to service demand monitoring, resource planning, cost review and payer-coverage follow-up, supported by transparent calculations and documented limitations.

---

**Project:** Healthcare Operations & Financial Intelligence  
**Tools:** SQL | Python | Power BI | Excel  
**Focus:** Healthcare BI | Operations Analytics | Financial Analytics | Management Reporting
