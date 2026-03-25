# Uplift Modeling for Email Campaign Targeting

This project uses the Hillstrom MineThatData email marketing dataset to estimate the **incremental effect** of email treatment on user conversion. Instead of predicting which users are most likely to convert overall, the project focuses on **uplift modeling**: identifying which users are most likely to convert **because they receive an email**.

## Project Objective

The goal is to move from average campaign evaluation to **user-level targeting**. A baseline T-learner framework is used to estimate each user's probability of conversion under treatment and under control, then rank users by predicted uplift.

## Dataset

- **Dataset:** Kevin Hillstrom MineThatData E-Mail Analytics
- **Rows:** 64,000 users
- **Original groups:** `Mens E-Mail`, `Womens E-Mail`, `No E-Mail`

### Variables used

**Features**
- `recency`
- `history_segment`
- `history`
- `mens`
- `womens`
- `zip_code`
- `newbie`
- `channel`

**Treatment**
- `treatment = 1` if the user received any email
- `treatment = 0` if the user received no email

**Outcome**
- `conversion`

## Methodology

### 1. Exploratory analysis
The project first compares conversion rate and spending across the three original campaign groups to establish an average treatment benchmark.

### 2. Binary treatment construction
The two email groups are combined into a binary treatment indicator:
- treatment = received email
- control = no email

### 3. Data preparation
- selected behavioral and categorical user features
- one-hot encoded categorical variables
- train-test split
- aligned train/test feature columns

### 4. Baseline uplift model
A **T-learner** baseline is implemented using two logistic regression models:
- one model trained on treatment users
- one model trained on control users

Predicted uplift is defined as:

`uplift(x) = P(Y=1 | T=1, X=x) - P(Y=1 | T=0, X=x)`

### 5. Targeting evaluation
Users are ranked by predicted uplift. The project compares:
- overall treatment-control uplift in the test set
- observed uplift among the top-decile users ranked by predicted uplift

## Key Results

- **Overall uplift:** 0.0050
- **Top-decile uplift:** 0.0118
- **Lift multiple:** 2.34x

This means the top 10% of users ranked by predicted uplift show an observed treatment effect about **2.34 times higher** than the overall test population.

## Business Insight

The results suggest that email targeting can be improved by focusing on users with high predicted incremental response rather than treating all users equally. Even a simple baseline uplift model can identify a segment with substantially stronger treatment responsiveness.

## Notebook Structure

1. Dataset and problem setup
2. Load data
3. Exploratory analysis
4. Construct binary treatment and outcome variables
5. Prepare modeling table
6. Train-test split and feature encoding
7. Baseline model: T-learner with logistic regression
8. Inspect predicted uplift
9. Targeting evaluation
10. Visualization
11. Conclusion

## Next Improvements

Possible extensions include:
- trying stronger base learners such as random forest or gradient boosting
- comparing T-learner with S-learner or X-learner
- adding Qini or uplift curve evaluation
- separating mens and womens email treatments into a multi-treatment setting
- rewriting the analysis as a portfolio-style business case

## Files

- `kevin-hillstrom-minethatdata-e-mailanalytics.ipynb`: main analysis notebook

## Summary

This project builds a clean baseline uplift modeling pipeline on a randomized marketing dataset and shows that user-level targeting can outperform average untargeted campaign decisions.
