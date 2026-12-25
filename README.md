# Customer Churn – Customer History Preparation

**SWYNEX Technologies – Data Science Internship**  
**Task 01: Prepare Customer History**

## 1. Project Overview

This project focuses on preparing customer history for a simulated customer churn analysis. The objective is to inspect, clean, encode, split and validate customer data while preventing data leakage.

The supplied dataset contains synthetic practice data and does not represent real customers.

## 2. Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab
- GitHub

## 3. Dataset Description

The dataset contains 160 records and 6 columns.

| Column | Description |
|---|---|
| customer_id | Customer identifier |
| tenure_months | Customer tenure in months |
| monthly_charge | Monthly subscription charge |
| tickets | Number of support tickets |
| contract | Customer contract type |
| churn | Binary churn indicator (0 or 1) |

## 4. Methodology

### Data Inspection and Cleaning

- Inspected dataset dimensions, missing values and column types.
- Preserved customer identifiers as text.
- Removed unnecessary whitespace from contract labels.
- Checked valid contract categories and churn values.
- Preserved repeated customer IDs for group-based splitting.

### Group-Based Splitting

Used GroupShuffleSplit to prevent records belonging to the same customer from appearing in both training and testing datasets.

| Metric | Result |
|---|---:|
| Total records | 160 |
| Training records | 120 |
| Testing records | 40 |
| Training customers | 6 |
| Testing customers | 2 |
| Split ratio | 75:25 |
| Random state | 42 |
| Customer overlap | None |

### One-Hot Encoding

The contract column was converted into numerical features using OneHotEncoder.

The encoder was fitted exclusively on training data and then applied to testing data to prevent preprocessing leakage.

Customer IDs were excluded from predictive features and retained for auditing and grouping.

## 5. Validation Results

| Test case | Expected result | Observed result | Status |
|---|---|---|---|
| Normal dataset | No errors | No errors | PASSED |
| Empty dataset | Dataset is empty | Dataset is empty | PASSED |
| Invalid churn value | Invalid churn value found | Invalid churn value found | PASSED |

All three validation tests produced the expected results.

## 6. Assumptions and Decisions

- The supplied dataset is treated as synthetic practice data.
- Valid contract categories are Monthly, Annual and Quarterly.
- Churn is represented by binary values 0 and 1.
- Repeated customer IDs are preserved rather than automatically removed.
- Group-based splitting is used to prevent customer overlap.
- Encoding is fitted on training data only.

## 7. Limitations

- The dataset contains only 160 records and eight distinct customer IDs.
- The testing dataset contains only two independent customer groups.
- The absence of timestamps prevents chronological reconstruction of customer history.
- Synthetic data may not fully represent real-world customer behaviour.
- Validation covers selected data-quality conditions rather than every possible error.
- Model training and performance evaluation are outside the scope of this task.

## 8. Project Files

| File | Purpose |
|---|---|
| practice-data.csv | Original synthetic input dataset |
| clean_customer_history.csv | Cleaned customer data |
| train_encoded.csv | Encoded training dataset |
| test_encoded.csv | Encoded testing dataset |
| split_plan.csv | Train/test splitting details |
| validation-results.csv | Validation evidence |
| customer_history_preparation.ipynb | Complete implementation notebook |
| README.md | Project documentation |

## 9. How to Reproduce

1. Open customer_history_preparation.ipynb in Google Colab.
2. Upload practice-data.csv to the Colab environment.
3. Run all notebook cells sequentially.
4. Inspect the generated cleaned and encoded datasets.
5. Review the split plan and validation results.

## 10. Conclusion

The customer history preparation workflow demonstrates data inspection, cleaning, group-based splitting, leakage-aware encoding and validation. The resulting datasets are prepared for subsequent stages of the simulated customer churn project.