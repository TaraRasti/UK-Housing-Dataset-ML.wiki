Welcome to the UK-Housing-Dataset-ML wiki!
🏡 UK Housing Dataset – ML Project Overview

Welcome to the documentation wiki for the UK Housing Dataset - ML project!
This project uses machine learning to analyze and predict house prices in the UK using a real-world property dataset.

📦 Dataset Description
Source: [UK House Price Dataset](https://github.com/TaraRasti/UK-Housing-Dataset-ML/blob/main/pp-monthly-update-new-version.csv)
Time Range: Monthly data from 1995 to 2024
Size: Over 28 million transactions
Key columns:
price: Sale price of the property
postcode, town, district, county: Location details
property_type: Detached, Semi-detached, etc.
date_of_transfer: Date sold
🔍 Project Goals
Perform Exploratory Data Analysis (EDA) to understand housing trends
Build machine learning models to predict property prices
Evaluate performance and visualize model results
Share insights from UK housing data
📊 Exploratory Data Analysis (EDA)
EDA steps include:

Filtering unrealistic values (e.g., prices above £2M)
Plotting:
House price distributions (log-transformed)
Boxplots by property type, town, and district
Heatmaps of correlation using Cramér's V
Identifying most expensive towns and outliers
🧠 Machine Learning Models
Models tested so far:

Linear Regression
Random Forest
Gradient Boosting (XGBoost, LightGBM)
Neural Network with TensorFlow
Performance was evaluated using:

Mean Squared Error (MSE)
R² Score
Cross-validation
📈 Key Improvements
✅ Improved model accuracy from 15% to 90%
✅ Applied log transformation for skewed data
✅ Encoded categorical features effectively
✅ Tuned hyperparameters and used ensemble models
<h3 data-start="2024" data-end="2048" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🗂 Project Structure</h3><div class="_tableContainer_80l1q_1" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Folder/File | Description
-- | --
eda/ | Jupyter notebooks for data cleaning and analysis
models/ | ML model training and evaluation scripts
data/ | Placeholder folder for local datasets
README.md | Project overview and setup instructions

</div></div>
