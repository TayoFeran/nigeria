# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.1.0] — 2026-08-30

### Added
- Extended refined dataset coverage from July 2024 through April 2026 (`YEARS_TO_LOAD` now includes 2025 and 2026)
- 21 new/updated monthly files: Aug–Dec 2024 (minus Oct, not published by NBS), all 12 months of 2025, Jan–Apr 2026

### Fixed
- **Transfer of 50% to NDDC/HYPPADEC bug**: the Deduction sheet's NDDC/HYPPADEC transfer column was populated with the full Ecology Fund value instead of the raw source's actual 50%-transfer figure. Affected 21 months (Jul–Dec 2024, all of 2025, Jan–Apr 2026), inherited from a pre-existing bug in the original Jun 2024 refined file used as a template. Also corrected in the original Jun 2024 file itself.
- **2020 Jan LAGOS VAT Deduction gap**: LAGOS's VAT Deduction cell was blank instead of ₦1,000,000,000, causing an exact ₦1B reconciliation gap against the raw source. Corrected to match raw.
- **Duplicate July 2024 file**: `2024 Jul Disbursement.xlsx` was previously a byte-identical copy of the June 2024 file. Regenerated from the actual raw July 2024 source.

### Validation
- Every refined file, Jan 2020 – Apr 2026, was checked against its raw source using: `sum(Income Total Gross Amount) − sum(Deduction Total Gross Amount)` per state, compared to the raw file's own "Total Net Amount" column. 74 of 75 months reconcile exactly; the one remaining diff (Apr 2021, ₦630 against a ~₦200B total) is immaterial floating-point rounding, not a data error.
- Non-state rows encountered in some raw files (`SOKU`, `FCT ABUJA`, `SUKO DERIVATION`, `HYPPADEC`) are intentionally excluded from the refined 36-state output; this is expected and accounted for in validation, not a bug.

---

## [1.0.0] — 2025

### Added
- Initial PySpark ingestion pipeline (`pipeline/faac_pipeline.py`)
- Reads monthly FAAC Excel files (NBS format) from Microsoft Fabric Lakehouse
- Parses `Income` sheet with case-insensitive sheet name matching
- Extracts month from filename — supports full names and 3-letter abbreviations
- Filters to 37 valid state beneficiaries; discards subtotal and summary rows
- Cleans numeric columns: removes thousand separators, converts dashes to zero
- Enriches each row with: `disbursement_date`, `year`, `month_number`, `month_name`, `president`, `source_file`
- Writes merged output to `tayo_feran_wh.dbo.faac_monthly_income` in overwrite mode
- Fallback to Lakehouse Delta table if direct warehouse write fails
- Path verification block at startup — reports file count per year before processing begins
- Uses `os.walk()` for file listing (compatible with OneLake; replaces broken `wholeTextFiles` approach)
- Coverage: January 2020 – July 2024 (55 monthly files, 2,035 rows)
- Full documentation: README, SETUP_GUIDE, DATA_DICTIONARY, CHANGELOG

### Known Issues
- Deduction sheet not yet ingested
- Pre-2020 data not yet included
- Pipeline runs in full overwrite mode only (no incremental load)

---

## [Planned] — Phase 2

- Deduction sheet pipeline → `dbo.faac_monthly_deductions`
- Net allocation view: income minus deductions

## [Planned] — Phase 3

- PDF extraction pipeline for pre-2020 historical data (1999–2019)
- Integration with annual totals seed dataset

## [Planned] — Phase 4

- `Dim_Calendar` table with fiscal year logic (April-start), Nigerian public holidays
- `Dim_State` table with geopolitical zone, oil-producing flag, LGA count

## [Planned] — Phase 5 & 6

- Power BI data model and DAX measures
- Public-facing dashboard: cross-administration allocation comparison
