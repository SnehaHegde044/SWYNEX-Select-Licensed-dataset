# SWYNEX Task 1 — Select Licensed Dataset

## Overview
- Project: Simulated gene expression dataset (practice-data.csv, 160 records, 5 fields).
- Provenance: Supplied synthetic data from SWYNEX (data-dictionary.csv and practice-data.csv). No real personal or confidential data used.
- Fields: sample_id, gene_id, condition, raw_count, library_size.

## Workflow & Tools
- Kept original practice-data.csv intact and saved a working copy (practice-data-working.csv).
- Used Google Sheets to fill out validation-template.csv with three test cases: T01 (normal input), T02 (missing input), and T03 (negative raw_count constraint violation).

## Assumptions & Limitations
- All values are simulated/fictional for educational use only, not experimental evidence.
- Missing values are flagged, not silently replaced.
