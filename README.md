# Telco Customer Churn Analysis

An Advanced Data Analytics course project: an end-to-end look at why telecom customers leave, and the data preparation a churn model would need.

**Dataset:** [IBM Telco Customer Churn](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv) - 7,043 customers, 21 columns, churn rate about 26.5%.

## What's inside

- `Telco_Churn_Analysis.ipynb` - the full analysis, in ten steps, with the reasoning written next to each step.
- `Telco_Churn_Report.html` - the same analysis as a single web page, readable without Jupyter.
- `Visuals/` - the nine charts from the notebook as PNG files.

What the notebook goes through:

1. **Loading and profiling** - reads the CSV straight from the IBM URL, then profiles every column: dtype, unique values, memory.
2. **Data quality** - checks blank strings and not just nulls (11 blank `TotalCharges`, 0.16%), duplicates (none by ID, 22 rows identical once `customerID` is dropped, kept because they are different customers) and illogical values (none found). The blank charges all belong to customers with `tenure = 0`, so they are set to 0 instead of imputed.
3. **Outliers** - boxplots and the IQR rule on tenure, monthly charges and total charges. The rule finds no outliers, so no rows are removed.
4. **Cleaning** - `TotalCharges` converted to numeric, `SeniorCitizen` relabelled to Yes/No, `customerID` dropped. 7,043 rows and 20 columns stay, and the cleaned frame is also written out as `telco_churn_clean.csv`.
5. **Preprocessing** - churn mapped to 0/1 and categoricals one-hot encoded (30 features), then an 80/20 stratified split (5,634 train / 1,409 test), `StandardScaler` fit on the training set only, and SMOTE on the training set only to balance the classes.
6. **Descriptive statistics** - mean, median, mode, range, variance and standard deviation for the numeric columns, plus covariance and correlation matrices. Tenure and total charges move together (0.83), and tenure is the column most negatively correlated with churn (-0.35).
7. **Visualization** - histograms, bar charts for every categorical column, scatter plots and boxplots split by churn. Churn comes out at 42.7% for month-to-month contracts against 11.3% and 2.8% for one and two year contracts, 41.9% on fiber optic, and 45.3% for electronic check payments.
8. **Inferential statistics** - a Welch t-test on monthly charges for churned against retained customers: 74.44 against 61.27, difference 13.18, 95% CI [11.77, 14.58], t = 18.41, p around 8.6e-73, Cohen's d 0.45 (small to medium). The notebook says plainly that this is an association, not a cause.
9. **Dimensionality reduction** - PCA built by hand from the covariance matrix, then compared with scikit-learn, which gives the same projection. PC1 holds 33.18% of the variance and PC2 11.98%, 15 components reach 90% and 17 reach 95%. Seven eigenvalues are zero because of redundant one-hot columns ("No internet service" repeats `InternetService_No`, and "No phone service" is the opposite of `PhoneService`), so the 30 features really carry 23 independent dimensions. The section closes with PCA and UMAP side by side, with the note that two dimensions are for looking at, not for classifying.

## How to open it

If you only want the results, open `Telco_Churn_Report.html` in a browser.

To run the notebook:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn imbalanced-learn umap-learn jupyter
jupyter notebook Telco_Churn_Analysis.ipynb
```

The data downloads inside the notebook from the IBM link above, so nothing has to be placed by hand. Uploading the notebook to Google Colab and running all cells works too; the `!pip install` line is already at the top for that.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn, imbalanced-learn, UMAP.
