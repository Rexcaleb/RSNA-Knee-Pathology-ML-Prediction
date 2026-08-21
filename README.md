# RSNA-Knee-Pathology-ML-Prediction
## Explainable Machine Learning for Knee Pathology Score Prediction
Healthcare ML project analyzing 4,407 knee studies to validate and reconstruct 12 blended pathology scores from repeated LLM labeling passes, achieving 0.9731 R² with optimized LightGBM and incorporating SHAP explainability, data-quality analysis, cross-validation, and error analysis.

## Project Overview
This project investigates whether earlier LLM-generated knee pathology labels can be used to predict a final blended set of pathology scores.
The project combines data analysis, machine learning, feature engineering, model evaluation, hyperparameter optimization, and explainable AI to develop an end-to-end predictive workflow.

## The objective is not simply to achieve high model performance, but to understand:
1. How consistent the different labeling passes are
2. Which features contribute most to predictions
3. Which pathology targets are easier or harder to predict
4. Whether potential data-quality issues affect performance
5. How machine learning can provide interpretable insights into healthcare data
Important: This project evaluates prediction and consistency within an LLM-derived labeling framework. The results should not be interpreted as independently validated clinical diagnostic accuracy.

## Project Objectives
The main objectives were to:
● Explore and understand the knee pathology datasets
● Compare different LLM labeling passes
● Perform data-quality assessment
● Engineer predictive features
● Develop multi-output machine learning models
● Compare different ensemble algorithms
● Optimize the best-performing model
● Evaluate model stability using cross-validation
● Apply SHAP for explainable AI
● Investigate potential default/placeholder values
● Perform pathology-level error analysis
● Generate data-driven healthcare insights

## Dataset
https://github.com/Rexcaleb/RSNA-Knee-Pathology-ML-Prediction/blob/main/RSNA_Knee_Hospital_Healthcare_ML_Dataset.xlsx

## Pathology Targets
The model predicts scores for:
1. ACL
2. MCL
3. Medial Meniscus
4. Lateral Meniscus
5. Medial OA
6. Lateral OA
7. PF OA
8. Effusion
9. Synovitis
10. Baker's
11. Contusion
12. Fracture

# Methodology
The project follows an end-to-end machine learning workflow:
LLM Labeling Datasets
        ↓
Data Cleaning & Validation
        ↓
Exploratory Data Analysis
        ↓
Label Comparison
        ↓
Feature Engineering
        ↓
Train/Test Split
        ↓
Model Development
        ↓
Model Comparison
        ↓
Cross-Validation
        ↓
Hyperparameter Optimization
        ↓
SHAP & Feature Importance
        ↓
Error Analysis
        ↓
Insights & Recommendations

# Data Analysis & Quality Assessment
Before model development, the dataset was examined for:
* Missing values
* Duplicate records
* Data types
* Score distributions
* Descriptive statistics
* Correlations between pathologies
* Differences between labeling passes
* Potential default values
* Pathology-level variability
These helped establish the quality and structure of the data before applying machine learning.

## Machine Learning
Four ensemble learning approaches were evaluated:
## Random Forest
Used as a nonlinear tree-based baseline.
## XGBoost
Used to capture complex nonlinear relationships through gradient boosting.
## Gradient Boosting
Evaluated as an additional boosting-based regression model.
## LightGBM
Selected as the strongest-performing approach and subsequently optimized through hyperparameter tuning.
Model Performance

## The models were evaluated using:
R²
RMSE
MAE
Cross-validation
Best Baseline Model — LightGBM
| Metric              |     Result |
| ------------------- | ---------: |
| Test R²             | **0.9718** |
| Cross-Validation R² | **0.9702** |
| RMSE                |  **0.058** |
| MAE                 |  **0.020** |
After hyperparameter optimization:
Optimized LightGBM
Test R²: 0.9731
The improvement demonstrates that the optimized model was able to explain approximately 97.31% of the variance in the final blended scores within the test dataset.
This is a predictive performance metric for the LLM-derived target scores, not a 97.31% clinical diagnostic accuracy claim.

## Explainable AI — SHAP
A major component of this project was understanding why the model makes its predictions.
SHAP and feature-importance analysis were used to investigate the contribution of individual features.
Important Features
Some of the most influential features included:
1. Medial OA
2. Contusion
3. Medial Meniscus
4. PF OA
5. ACL
This analysis helps move the project beyond simply asking:
"How accurate is the model?"
to also asking:
"What is the model learning from the data?"

## Data Quality Experiment
I also investigated potential 0.50 default/placeholder values within the LLM-generated scores.
Additional indicators were created to identify these potential default values and evaluate whether explicitly representing them would improve model performance.

## Result
8 of 12 pathologies improved
4 of 12 declined
Overall mean performance change: approximately +0.00014
The very small overall change suggests that these potential default values had minimal impact on the overall model performance.

## Key Insights
1. Strong predictive performance:
The optimized LightGBM model achieved an R² of 0.9731, demonstrating strong predictive consistency within the dataset.
2. Stable model performance:
The cross-validation performance remained close to the test performance, suggesting good internal consistency.
3. Pathologies have different levels of predictability:
The model performed differently across pathology targets, demonstrating why pathology-level evaluation is important.
4. Feature importance matters:
Several pathology scores from the Full labeling pass were highly influential in predicting the final blended scores.
5. Explainability provides additional insight:
SHAP analysis helped identify how individual features contributed to model predictions.
6. Data-quality intervention had limited impact:
Explicitly flagging potential 0.50 default values produced only a minimal overall improvement.

## Healthcare Relevance
This type of machine learning workflow could potentially support:
● Healthcare data-quality monitoring
● LLM label validation
● Automated label reconciliation
● Identification of unusual cases
● Human-in-the-loop review
● Multi-pathology analysis
● Healthcare AI research
The project demonstrates how machine learning + explainability + data-quality analysis can be combined to create a more transparent healthcare AI workflow.

## Limitations
The most important limitation is that the model predicts LLM-derived pathology scores, rather than independently validated clinical diagnoses.
Therefore, the results do not establish clinical diagnostic accuracy.
For clinical deployment or validation, future research would need:
1. Actual knee medical images
2. Independent radiologist annotations
3. Clinical ground truth
4. External validation datasets
5. Prospective evaluation
6. Model calibration
7. Uncertainty estimation

## Future Work
Future improvements could include:
● Integrating the actual knee medical images
● Developing CNN or Transformer-based image models
● Comparing image-based predictions with LLM-generated labels
● Incorporating independent radiologist ground truth
● Performing external validation
● Developing calibrated pathology probabilities
● Building an interactive healthcare dashboard
● Implementing human-in-the-loop review for uncertain predictions

## Technologies Used
## Programming & Data Analysis
Python
Pandas
NumPy
## Machine Learning
Scikit-learn
Random Forest
XGBoost
Gradient Boosting
LightGBM
## Explainable AI
SHAP
## Visualization
Matplotlib
Seaborn
Plotly
## Data Profiling
YData Profiling
## Development Environment
Jupyter Notebook
Google Colab

## Final Takeaway
This project demonstrates an end-to-end healthcare machine learning workflow:
Data → EDA → Data Quality → Feature Engineering → Machine Learning → Evaluation → Optimization → Explainability → Error Analysis → Insights.
The key achievement was not simply obtaining a high R² score, but developing a workflow that investigates what the model learns, why it performs well, where it may struggle, and what additional validation would be required before moving toward clinical applications.
