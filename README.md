
 # Global Climate Events and Economic Impacts (2020–2025)
📘 Project Overview

This project analyzes global climate events between 2020 and 2025 and their corresponding economic impacts.
The goal is to predict the economic loss caused by different types of climate events using various machine learning models.

The dataset contains information such as event type, year, region, affected population, and economic loss (in million USD).

🎯 Objective

To explore how climate events affect the global economy.

To develop a predictive model that estimates the economic impact of future events.

To compare different regression algorithms and identify the most accurate one.

📊 Dataset Details

Source: GitHub Raw CSV Link

Columns Used:

Year – Year of occurrence

Event_Type – Type of climate event (Flood, Drought, Storm, etc.)

Region – Geographic region affected

Deaths – Number of deaths

Injuries – Number of people injured

Economic_Loss – Estimated loss in million USD

Target Variable:
Economic_Loss

🔍 Exploratory Data Analysis (EDA)
🔹 Univariate Analysis

Distribution of Economic_Loss showed right skewness (2.12), indicating a few extreme high-loss events.

Frequent events: Floods and Storms were most common.

🔹 Bivariate Analysis

Scatter plot between Economic_Loss and Deaths showed a moderate positive relationship.

Box plot showed that Storms caused higher median losses compared to other events.

🔹 Correlation Heatmap

Strong correlation between Deaths and Economic_Loss, suggesting fatalities impact total loss.

🧠 Machine Learning Models Used
S.No	Model	Description
1	Linear Regression (Ridge)	Simple and interpretable baseline model
2	Decision Tree Regressor	Captures non-linear relationships
3	Random Forest Regressor	Ensemble model providing high accuracy
⚙️ Model Evaluation using GridSearchCV

Each model was tuned using GridSearchCV for optimal hyperparameters.
The performance was evaluated using  R² Score.

Model	Best Parameters		R² ↑
Ridge Regression	α=1, fit_intercept=True		0.31
Decision Tree Regressor	max_depth=15, min_samples_split=5, min_samples_leaf=2	0.29
Random Forest Regressor	n_estimators=200, max_depth=15, min_samples_split=5, min_samples_leaf=2, max_features='sqrt'	0.36
🏁 Conclusion

The Random Forest Regressor performed the best, achieving:

✅ Highest R² (0.36)

It accurately predicts economic losses caused by climate events.

The model can be further improved by including additional environmental or socioeconomic features.

🧾 Tech Stack

Language: Python

Libraries Used:

pandas, numpy, matplotlib, seaborn

scikit-learn (for model building and GridSearchCV)

Environment: Jupyter Notebook / Google Colab

 👨‍💻 Author

Praveen Kumar
📧 Contact: rpk832013@gmail.com
📅 Project Duration: 2020–2025 Data Analysis
