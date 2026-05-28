Triple-Negative Breast Cancer (TNBC) Survival Analysis
Project Overview
This project explored survival analysis and immune microenvironment patterns in Triple-Negative Breast Cancer (TNBC) using statistical modeling and visualization techniques in R.
The project focused on evaluating whether immune-related biomarkers and tumor architecture patterns could predict patient survival outcomes using Kaplan–Meier survival analysis and Cox proportional hazards modeling.
This work was completed as part of a collaborative graduate-level bioinformatics research project.

Research Objective
The primary goal of this project was to investigate whether immune microenvironment characteristics within Triple-Negative Breast Cancer tumors were associated with overall patient survival outcomes.
The analysis focused on:
	•	survival probability estimation
	•	hazard ratio modeling
	•	immune marker interpretation
	•	tumor architecture comparison
	•	statistical significance testing

Technologies Used
Statistical Analysis
	•	R
	•	RStudio
	•	survival
	•	survminer
	•	glmnet
	•	dplyr
	•	ggplot2
Methods
	•	Kaplan–Meier Survival Analysis
	•	Cox Proportional Hazards Modeling
	•	Ridge Regression
	•	Schoenfeld Residual Diagnostics
	•	Survival Curve Visualization

Data Sources
This project was inspired by the following study:
Keren, L., Bosse, M., Marquez, D., Angoshtari, R., Jain, S., Varma, S., et al. (2018). A Structured Tumor-Immune Microenvironment in Triple Negative Breast Cancer Revealed by Multiplexed Ion Beam Imaging. Cell, 174(6), 1373–1387.e19.
The repository contains my individual analytical contributions related to:
	•	survival analysis
	•	Cox proportional hazards modeling
	•	visualization development
	•	statistical interpretation

Repository Structure
TNBC-Survival-Analysis
├── data
├── figures
├── notebooks
├── presentation
├── reports
└── README.md

Key Analysis Components
Kaplan–Meier Analysis
Kaplan–Meier survival curves were used to compare survival outcomes across different patient groups and immune microenvironment classifications.
Cox Proportional Hazards Modeling
Cox regression models were used to estimate hazard ratios and evaluate whether specific immune-related variables were associated with survival outcomes.
Ridge Regression
Regularized Cox regression techniques were explored to address multicollinearity and improve model stability.
Diagnostic Testing
Schoenfeld residual testing was performed to evaluate proportional hazards assumptions.

Visualizations
This repository includes:
	•	Kaplan–Meier survival plots
	•	Ridge regression visualizations
	•	Schoenfeld residual diagnostic plots
	•	Statistical model outputs

Ethical Considerations
This project was conducted for educational and research purposes using previously published scientific datasets and analytical methods inspired by published TNBC immune microenvironment research.

Author
Derrick Suragh M.S. Data Science Ph.D. Student — Bioinformatics and Computational Biology George Mason University

Acknowledgment
This project was completed as part of a collaborative graduate-level research effort inspired by the study:
Keren, L., Bosse, M., Marquez, D., Angoshtari, R., Jain, S., Varma, S., et al. (2018). A Structured Tumor-Immune Microenvironment in Triple Negative Breast Cancer Revealed by Multiplexed Ion Beam Imaging. Cell, 174(6), 1373–1387.e19.
