AI & Machine Learning - Task 3

Model Validation, Overfitting Control & Hyperparameter Tuning

Internship Program | Maincrafts Technology


Overview

This project extends the House Price Prediction system from Task-2 by adding:


Cross-Validation based evaluation
Hyperparameter tuning for multiple models
Overfitting analysis and control
Final optimized model selection with justification



Dataset

California Housing Dataset


20,640 samples
Target: Median House Value (HousePrice)
Features: MedInc, HouseAge, AveRooms, AveBedrms, Population, AveOccup, Latitude, Longitude



Results Summary

ModelTest RMSECV RMSER² ScoreOverfittingLinear Regression0.62900.62890.6983NoRidge Regression0.62900.62890.6983NoDecision Tree (Baseline)0.64370.6378—SevereTuned Decision Tree0.47090.48280.8309Controlled ✅

Best Hyperparameters (GridSearchCV)

max_depth = 7
min_samples_split = 10


Key Findings


Overfitting Detected: Baseline Decision Tree had Train RMSE ≈ 0.0 vs Test RMSE 0.6437 — severe overfitting
Tuning Fixed It: Constraining max_depth=7 and min_samples_split=10 reduced Test RMSE by ~27%
Best Model: Tuned Decision Tree achieves R² = 0.83, explaining 83% of variance in house prices
Cross-Validation Trusted: 5-fold CV RMSE of 0.4828 confirms generalisation



Project Structure

├── AI_ML_Task3_Model_Validation_Tuning.ipynb   # Main Jupyter Notebook
├── model_comparison.png                         # Train vs Test RMSE & CV chart
├── gridsearch_heatmap.png                       # GridSearchCV results heatmap
├── actual_vs_predicted.png                      # Actual vs Predicted scatter plots
└── README.md                                    # This file


Tools & Technologies


Python 3.x
Jupyter Notebook
pandas, NumPy
scikit-learn (LinearRegression, Ridge, DecisionTreeRegressor, GridSearchCV, cross_val_score)
matplotlib



How to Run

bashgit clone https://github.com/anujjoga<img width="1934" height="732" alt="model_comparison" src="https://github.com/user-attachments/assets/595dde44-0042-4ea0-9e06-4d3ceefa7e31" />
<img width="1159" height="734" alt="gridsearch_heatmap" src="https://github.com/user-attachments/assets/9af595ee-699b-4f05-8bfb-9926f55451f3" />
<img width="1784" height="727" alt="actual_vs_predicted" src="https://github.com/user-attachments/assets/2635f6af-8809-425e-b8e3-f92a0aed9b70" />
/AI-ML-Task3-Maincrafts.git
cd AI-ML-Task3-Maincrafts
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook AI_ML_Task3_Model_Validation_Tuning.ipynb


Concepts Covered

ConceptPurposeOverfitting & UnderfittingIdentify poor generalisationCross-ValidationReliable performance estimationHyperparameter TuningImprove model behaviourGridSearchCVAutomated tuning processBias-Variance TradeoffModel stability understandingModel GeneralisationProduction readiness


Part of the AI & Machine Learning Internship at Maincrafts Technology
