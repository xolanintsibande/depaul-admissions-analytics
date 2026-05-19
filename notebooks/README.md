# Week 1 — Exploratory Data Analysis

## 1. Load the dataset
- pd.read_csv() or pd.read_excel()
- df.shape → confirm 7,543 rows, 80 columns

## 2. Profile the data
- df.dtypes
- df.isnull().sum() → identify missing fields
- df.duplicated().sum() → confirm ~800 duplicate count at this stage

## 3. Analyse distributions
- Value counts by country
- Value counts by program
- Value counts by intake term

## 4. Document quality issues
- Markdown cell for each of the 6 issues found:
  duplicates, missing fields, phone format,
  country casing, combined fields, structural errors

## 5. Export summary charts
- plt.savefig('../figures/country_distribution.png')
- plt.savefig('../figures/program_distribution.png')
- plt.savefig('../figures/intake_distribution.png')

# Week 2 — Data Cleaning

## 1. Load raw data
## 2. Apply 7 cleaning steps in sequence (one code cell per step)
   - Step 1: Drop empty columns
   - Step 2: Fix misspelled headers
   - Step 3: Remove 2,543 duplicate rows
   - Step 4: Standardise country name casing
   - Step 5: Convert date columns from milliseconds
   - Step 6: Split Intake into Program + Term
   - Step 7: Convert phone numbers to text

## 3. Second pass — 9 data type corrections
   - One code cell per correction with comment explaining why

## 4. Before vs after comparison
   - Print df.shape before and after each major step
   - Final summary table: 7,543 → 5,000 rows, 80 → 44 columns

## 5. Export cleaned dataset
   - df.to_csv('../data/cleaned/admissions_cleaned.csv', index=False)

## 6. Export before/after charts
   - plt.savefig('../figures/duplicate_removal.png')
   - plt.savefig('../figures/missing_data_before_after.png')

# Week 3 — Analysis and Dashboard Preparation

## 1. Load cleaned dataset
## 2. Application volume by term
   - Bar chart: Fall 2023 → Fall 2025
## 3. Channel split
   - Non Study Group (84.2%) vs Study Group (15.8%)
## 4. Country conversion table
   - Group by country: total applications, total admitted
   - Calculate conversion rate = admitted / total
   - Highlight India 77.5% vs West African countries 28.6%
## 5. Counselor workload
   - Value counts on counselor column
   - Jagdeep 68.9%, Swarna 17.2%, Ayesha 9.2%, Lavnaya 4.7%
## 6. Outreach outcome analysis
   - Value counts on outcome column
   - Isolate 148 follow-up records → confirm all 148 admitted
   - Isolate 895 missing transcript records
## 7. Export all charts to visuals/
   - plt.savefig('../figures/volume_by_term.png')
   - plt.savefig('../figures/conversion_by_country.png')
   - plt.savefig('../figures/counselor_workload.png')
   - plt.savefig('../figures/outcome_distribution.png')
