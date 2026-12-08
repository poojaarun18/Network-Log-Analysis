
# Network Log Analysis and False Positive Identification

## Internship
Swynex Technologies - Security Analyst Internship
Task 02

## Objective
Analyze supplied fictional network logs, group alerts by asset,
and identify potential false-positive candidates.

## Technologies
- Python
- Google Colab
- Pandas
- NumPy

## Methodology
1. Load the supplied CSV datasets.
2. Inspect missing values and duplicate records.
3. Group alerts by asset.
4. Identify potential false-positive candidates.
5. Perform three validation tests.
6. Export analysis results.

## Assumption
Low-severity alerts with an allow decision are marked as
potential false-positive candidates for manual verification.
They are not confirmed false positives.

## Validation
T01: Normal input - PASS
T02: Empty input - PASS
T03: Invalid severity - PASS

## Limitations
The supplied data contains no confirmed false-positive labels.
This is a fictional practice dataset, not a production security audit.

## Outputs
- log_analysis.csv
- asset_summary.csv
- false_positive_candidates.csv
- validation_results.csv
- data_dictionary.csv

## Execution
Upload the three original CSV files to Google Colab
and execute the notebook cells in order.
