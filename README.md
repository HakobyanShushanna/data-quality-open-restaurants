# Data Quality Assessment: NYC Open Restaurants Inspections

## Project Overview

This project presents a data quality assessment and validation workflow applied to the **NYC Open Restaurants Inspections** dataset published by the New York City Department of Transportation (DOT).

The goal of this project is to simulate a real-world data onboarding and migration scenario, where externally sourced data must be understood, validated, cleaned, and prepared for ingestion into a target data model. The work focuses on **data quality checks, schema interpretation, business-rule validation, and remediation strategies**, rather than exploratory data analysis.

---

## Dataset Description

* **Source:** NYC Open Data
* **Agency:** Department of Transportation (DOT)
* **Dataset:** Open Restaurants Inspections
* **Rows:** ~81,600
* **Columns:** 20
* **Update Frequency:** Daily
* **Unit of Analysis:** Each row represents a single inspection result

The dataset contains inspection records for restaurants participating in NYC’s Open Restaurants Program, including compliance indicators, seating configurations, inspection metadata, and location information.

Official metadata and a data dictionary were used to guide validation and interpretation decisions.

---

## Business Context

The Open Restaurants Program enables restaurants to operate outdoor seating on sidewalks and roadways. Inspection data determines whether establishments comply with regulatory requirements.

From a data engineering and onboarding perspective, this dataset represents a typical **third-party source system** that:

* Uses inconsistent data types
* Encodes business logic in free-text fields
* Requires interpretation before integration

Poor data quality in such datasets can block onboarding, delay implementation timelines, and lead to incorrect downstream reporting.

---

## Objectives

* Understand and interpret an unfamiliar dataset using official documentation
* Validate data types, value domains, and logical consistency
* Identify data quality risks that would impact ingestion or migration
* Apply remediation and standardization strategies
* Document assumptions and validation logic clearly

---

## Data Quality Checks Performed

### 1. Schema & Data Type Validation

Compared documented field types against observed values in the dataset.

Examples:

* Boolean fields (`IsSidewayCompliant`) delivered as text instead of bit values
* Numeric identifiers stored as strings
* Date-time fields requiring normalization

**Risk Identified:** Schema mismatches can cause ingestion failures or incorrect transformations.

---

### 2. Completeness Analysis

Assessed null, blank, and missing values across all columns, with emphasis on:

* Compliance indicators
* Inspection dates
* Location and geospatial fields

Results were summarized to highlight high-risk fields requiring remediation or business review.

---

### 3. Valid Value & Domain Checks

Validated categorical fields against expected values defined in the data dictionary, including:

* `Borough`
* `SeatingChoice`
* `AgencyCode`
* `SkippedReason`

Flagged unexpected values, formatting inconsistencies, and undocumented states.

---

### 4. Logical Consistency Checks

Applied cross-field business rules, such as:

* Seating configuration vs compliance status alignment
* Skipped inspections requiring a valid skip reason
* Roadway compliance states consistent with registration status

These checks mirror validation rules typically implemented during ETL and automated import processes.

---

## Data Cleaning & Remediation

Actions taken include:

* Standardizing boolean and categorical values
* Normalizing text fields for consistency
* Flagging records requiring manual review
* Creating validation indicators to track data quality status

All remediation steps were documented with clear reasoning and impact.

---

## Tools Used

* **Microsoft Excel**

  * Data validation formulas
  * Pivot tables for summarization
  * Conditional formatting for error detection

* **Official Data Dictionary & Metadata**

  * Used to infer developer intent and expected behavior

---

## Key Outcomes

* Produced a validated dataset ready for ingestion into a structured data model
* Identified systemic data quality issues common in externally sourced systems
* Demonstrated a repeatable data quality assessment workflow
* Documented validation logic suitable for cross-functional communication

---

## Repository Contents

* `Open_Restaurants_Inspections`
* `README.md`

---

## Notes

This project focuses on **data quality and ingestion readiness**, not predictive modeling or visualization. The emphasis is on correctness, consistency, and interpretability of external data sources.