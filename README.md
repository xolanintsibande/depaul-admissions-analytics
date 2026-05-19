# International Student Admissions Analysis
### Cleaned and analysed 5,000 international student applications to uncover barriers blocking 35% of admissions. Built an interactive Looker Studio dashboard enabling the recruitment team to filter by country, term, and counselor in seconds.

---

## Key Highlights

- Removed 33.7% duplicate records and resolved 9 data type errors across 80 columns
- Identified 100% conversion rate on follow-up contacts — 148 follow-ups produced 148 admissions
- Mapped 895 missing transcripts as recoverable volume through an automated reminder system
- Built a 4-filter interactive dashboard exposing country-level conversion gaps (28.6% vs 77.5%)

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset](#dataset)
3. [Repository Structure](#repository-structure)
4. [Methodology](#methodology)
5. [Key Findings](#key-findings)
6. [Recommendations](#recommendations)
7. [Tools and Skills](#tools-and-skills)
8. [Limitations and Known Gaps](#limitations-and-known-gaps)
9. [How to Run](#how-to-run)

---

## Project Overview

This project analyses an international student application dataset from the higher education sector, covering intake cycles from 2023 to 2025. The goal was to move from a raw, uncleaned dataset to a live interactive dashboard and four data-backed recruitment recommendations — across three weeks of structured analytical work.

**Business questions answered:**
- Which countries, programs, and intake terms drive application volume?
- Where do applications fail to convert to admissions, and why?
- Is counselor workload distributed sustainably?
- Which outreach actions produce the highest admission yield?

---

## Dataset

| Attribute | Raw | Cleaned |
|---|---|---|
| Total records | 7,543 | 5,000 |
| Total columns | 80 | 44 |
| Duplicate rows | 2,543 (33.7%) | 0 |
| Null rate (shared columns) | 60.5% | 35.8% |
| Empty columns | 38 | 0 |
| Intake cycles covered | 2023–2025 | 2023–2025 |
| Countries represented | 10+ | 10+ |

All institution names, applicant names, contact details, and reference numbers have been removed. The methodology, findings, and outputs are fully preserved.

**Source:** Internal CRM export from a higher education institution (anonymised for public release).

---

## Repository Structure

```
international-student-admissions-analysis/
│
├── data/
│   ├── raw/                        # Original export (not redistributed)
│   └── cleaned/                    # Cleaned 5,000-record dataset
│
├── notebooks/
│   ├── 01_week1_eda.ipynb          # Exploratory data analysis
│   ├── 02_week2_cleaning.ipynb     # All 7 cleaning steps + data type pass
│   └── 03_week3_analysis.ipynb     # Final analysis supporting dashboard
│
├── reports/
│   ├── week1_data_exploration_report.pdf
│   ├── week2_data_cleaning_report.pdf
│   └── week3_dashboard_insight_report.pdf
│
├── dashboard/
│   └── looker_studio_link.txt      # Live dashboard URL
│
├── figures/                        # Charts exported from notebooks
│
└── README.md
```

---

## Methodology

### Week 1 — Exploratory Data Analysis
- Loaded and profiled 7,543 records across 80 columns using Python (pandas, matplotlib)
- Identified six categories of data quality issues blocking reliable analysis
- Produced directional findings on geographic concentration, program demand, and intake distribution
- All Week 1 figures are provisional — based on raw, uncleaned data

**Issues identified:**
- 10.7% duplicate rate (system-level capture problem, not re-applications)
- High missing-data rates in four critical fields: counselor name, degree type, admission date, region
- Phone numbers stored in scientific notation
- Country names stored with mixed casing (e.g. `India` and `india` treated as separate values)
- Combined fields requiring splitting (program name and intake term bundled in one column)
- Structural errors: misspelled headers, misaligned rows, multi-row address entries

### Week 2 — Data Cleaning
Seven cleaning steps applied in sequence, followed by a full data type audit (nine corrections):

| Step | Action | Problem Fixed |
|---|---|---|
| 1 | Removed 38 completely empty columns | Schema inflation |
| 2 | Fixed 3 misspelled column headers | Field reference errors in all downstream scripts |
| 3 | Removed 2,543 duplicate rows | All metrics overstated by 33.7% |
| 4 | Standardised country name casing | Mixed values split one country into multiple |
| 5 | Converted 7 date columns from milliseconds to dates | Date filters and time-series charts would fail |
| 6 | Split combined Intake field into Program + Term | Could not filter either dimension independently |
| 7 | Converted 176 phone numbers from integer to text | Leading zeros dropped; invalid arithmetic possible |

**Result:** 5,000 unique records, 44 usable columns, zero structural errors.

### Week 3 — Dashboard and Insight Report
- Built a single-page interactive dashboard in Looker Studio
- Four filter controls: Term, Country, Application Source, Counselor
- All headline KPIs update on filter change (no analyst required to answer standard queries)
- Conversion rate calculated as admitted records divided by total records, per country
- Five findings translated into four concrete, data-backed recommendations

---

## Key Findings

**Finding 1 — Fall dominates intake volume**
Fall 2023: 227 applications. Fall 2024: 1,459 applications (542% increase year-on-year). Fall 2025: 1,292 with intake still open. Spring and Summer combined across all years: fewer than 800 total.

**Finding 2 — One recruitment channel drives 84.2% of volume**
Non Study Group: 4,212 applications (84.2%). Study Group: 788 applications (15.8%). Study Group applicants concentrate in Business Analytics MS and Computer Science MS.

**Finding 3 — Geographic concentration with uneven conversion**

| Country | Applications | Conversion Rate |
|---|---|---|
| India | 2,684 (53.7%) | 77.5% |
| China | 82 | 79.3% |
| Two West African countries combined | 773 | 28.6% |
| United States | 489 | ~67% |

**Finding 4 — Counselor workload is dangerously concentrated**

| Counselor | Contacts | Share |
|---|---|---|
| Jagdeep | 1,244 | 68.9% |
| Swarna | 311 | 17.2% |
| Ayesha | 166 | 9.2% |
| Lavnaya | 85 | 4.7% |

**Finding 5 — Follow-up contacts convert at 100%**
148 follow-up contacts produced 148 admitted students. 895 applicants have missing or incomplete transcripts — the primary admission blocker, not rejection.

---

## Recommendations

**1. Build a transcript reminder system**
Trigger automated emails at 7, 14, and 21 days post-submission when the admission date is blank and the outcome shows a missing transcript. Assign one counselor specifically to the two low-converting countries.
*Evidence: 895 missing transcript records. Recovering 50% of the 773 low-converting applicants adds approximately 220 admitted students per intake cycle.*

**2. Rebalance counselor workload**
Assign the two lowest-volume counselors (Ayesha: 166 contacts, Lavnaya: 85 contacts) as primary contacts for the two low-converting countries. Target distribution: lead counselor reduced to 45%, others at 25%, 20%, and 10%.
*Evidence: One counselor at 68.9% is a single point of failure for the entire outreach operation.*

**3. Concentrate campaigns on Fall and Winter**
Focus marketing spend in the three months before each Fall deadline. Spring and Summer do not require the same counselor capacity or budget.
*Evidence: Fall 2024: 1,459 applications vs Summer 2025: 50 applications.*

**4. Apply the follow-up protocol to all pending applicants**
Apply the follow-up workflow to every applicant where the admission date is blank and the outcome is not a hard rejection.
*Evidence: 148 follow-up contacts produced 148 admissions — a 100% conversion rate consistent across the full dataset.*

---

## Tools and Skills

| Tool / Skill | Application |
|---|---|
| Python — pandas | Deduplication, data type correction, standardisation, descriptive statistics |
| Python — matplotlib | All charts in Week 1 and Week 2 reports |
| Microsoft Excel | Initial data inspection, pivot tables, duplicate identification |
| Looker Studio | Dashboard design, filter configuration, conditional colour formatting, calculated fields |
| Exploratory Data Analysis (EDA) | Distribution analysis, missing value assessment, structural profiling |
| Data Quality Assessment | Six-category classification and resolution of structural problems |
| Tidy Data principles | Informed the decision to split the combined Intake field into Program and Term |
| ISO 3166 / E.164 | Reference standards for country name and phone number normalisation |
| Data Storytelling | Technical findings translated into stakeholder-ready language and numbered recommendations |

---

## Limitations and Known Gaps

Four data gaps could not be resolved through cleaning alone. A re-export from the source CRM system is required before the following analyses proceed:

| Field | Issue | Analysis Blocked |
|---|---|---|
| Status column | 100% empty | Admissions funnel, conversion rate by stage |
| Counselor column | 100% empty (pre-dashboard re-export) | Workload analysis per counselor |
| Admit Date | 13.9% missing | Decision timeline analysis applies to 86.1% of records only |
| Region | 14.0% missing | Sub-national geographic breakdown is partial |

Country-level geographic analysis is unaffected (only 0.2% null on Country).

The `College` and `First Choice College` fields differ in nearly every row. Their exact meaning requires clarification from the source system before either field enters analysis.

---

## How to Run

**Requirements**
```
pandas
matplotlib
numpy
jupyter
```

Install with:
```bash
pip install pandas matplotlib numpy jupyter
```

**Run the notebooks in order:**
```bash
jupyter notebook notebooks/01_week1_eda.ipynb
jupyter notebook notebooks/02_week2_cleaning.ipynb
jupyter notebook notebooks/03_week3_analysis.ipynb
```

The raw data file is not included in this repository. To reproduce results, provide a CSV or Excel export with equivalent field structure. See `data/raw/README.md` for the expected schema.

The Looker Studio dashboard requires a Google account. The live link is in `dashboard/looker_studio_link.txt`.

---

Dataset covers 2023–2025 intake cycles. All identifying information removed.*
- - 
