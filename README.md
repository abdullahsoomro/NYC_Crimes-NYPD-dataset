# NYC Complaint Records — Exploratory Data Analysis

**Historical source snapshot:** [2021-10-30 (79edbd1)](https://github.com/abdullahsoomro/NYC_Crimes-NYPD-dataset/commit/79edbd1bdc207799f679f62c5d07aa2a4956a79c). This README is a retrospective description of that revision, not a claim that documentation or deployment existed on that date.

A historical data-science experiment inspecting NYC reported crime complaints and practicing data cleaning, visualization, categorical feature engineering and a baseline classification workflow.

## Notebook
[NYC_Crimes NYPD dataset.ipynb](NYC_Crimes%20NYPD%20dataset.ipynb) — analysis of [NYPD complaint data](https://data.cityofnewyork.us/Public-Safety/NYPD-Complaint-Data-Current-YTD/5uac-w243) described in the original notebook as a 2018-era snapshot.

## Pipeline
1. Load complaint records into pandas, inspect columns, types and missing values, and select relevant fields.
2. Remove incomplete/redundant fields, filter complaint dates to 2016/2017, attempt selected missing-value repairs and convert categories to numeric codes.
3. Visualize complaint classifications, borough distributions and demographics with seaborn.
4. Demonstrate a historical-record classification task (Brooklyn versus other boroughs) using encoded features and a random 80/20 split (seed 42).
5. Fit an illustrative Keras dense network for five epochs and evaluate the split.

## Evaluation and limitations
This notebook is a historical exploratory study, not a validated crime forecasting system. The data reflect reporting practices rather than underlying incidence. Some chained assignments may not actually update the dataframe, categorical codes depend on category ordering, and the 50-output softmax does not match the binary target. Demographic variables can encode serious historical and sampling biases; the model must not be used for policing, individual risk assessment or decisions about people. No reliable deployment-ready benchmark or model artifact is included.

## Reproduce
Use the matching historical CSV snapshot (the live portal can have changed), adjust the notebook path, and install compatible pandas, seaborn, NumPy, scikit-learn and TensorFlow. The data itself is not committed.

## Engineering progression
The reusable lessons are data profiling, quality checks, visualization and honest validation boundaries. The [portfolio case study](https://www.soomro.site/projects/nyc-crime-analysis) presents an EDA experiment, not an operational public-safety tool.
