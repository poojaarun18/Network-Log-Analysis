# Network Log Analysis and False Positive Identification

## Internship
Swynex Technologies – Security Analyst Internship

## Task
Task 02 – Analyze Supplied Network Logs

## Project Objective
Analyze fictional network logs, group security alerts by asset, and identify potential false-positive candidates.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy

## Project Workflow
1. Upload network log CSV files.
2. Inspect missing values and duplicate records.
3. Group alerts by asset.
4. Identify potential false-positive candidates.
5. Perform validation tests.
6. Export analysis reports.

## Dataset
- practice-data.csv
- data-dictionary.csv
- validation-template.csv

## Validation Results
| Test | Result |
|---|---|
| Normal Input | PASS |
| Empty Input | PASS |
| Invalid Severity | PASS |

## Project Outputs
- log_analysis.csv
- asset_summary.csv
- false_positive_candidates.csv
- validation_results.csv

## Assumption
Low-severity alerts with an allow decision are marked as potential false-positive candidates for manual verification. They are not confirmed false positives.

## Limitations
The supplied data does not contain confirmed false-positive labels. This project uses fictional practice data and is not a production security assessment.

## Conclusion
Successfully completed the network log analysis workflow using Python and Google Colab.
