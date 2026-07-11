# 📈 S&P 500 Companies Regression Analysis

A machine learning project that performs **Exploratory Data Analysis (EDA)** and **Regression Analysis** on the **S&P 500 Companies Dataset** to understand the relationship between a company's **Market Capitalization** and **EBITDA**.

---

## 📌 Project Overview

This project demonstrates a complete machine learning workflow, including:

- Data preprocessing
- Missing value handling
- Exploratory Data Analysis (EDA)
- Data visualization
- Feature selection
- Regression model building
- Model evaluation

The objective is to predict **EBITDA** using **Market Capitalization** and compare different regression algorithms.

---

## 📂 Dataset

The dataset contains financial information for companies listed in the **S&P 500 Index**.

### Features include:

- Company Symbol
- Company Name
- Sector
- Industry
- Market Capitalization
- EBITDA
- Revenue Growth
- Full-Time Employees
- State
- Other financial indicators

---

## 🚀 Project Workflow

### 1. Data Loading
- Import dataset using Pandas
- Inspect dataset structure
- Check data types
- Explore missing values

### 2. Data Cleaning
- Handle missing values
- Fill numerical columns using mean values
- Fill categorical columns using mode
- Prepare data for analysis

### 3. Exploratory Data Analysis (EDA)

The notebook includes several visualizations such as:

- Sector-wise company distribution
- Top companies by Market Capitalization
- Distribution of EBITDA
- Revenue Growth distribution
- Scatter plot of Market Capitalization vs EBITDA
- Market Capitalization vs Number of Employees

---

## 🤖 Machine Learning Models

### Linear Regression

Used as the baseline model to predict:

- **Input Feature:** Market Capitalization
- **Target Variable:** EBITDA

### Random Forest Regressor

A tree-based regression model implemented for comparison with Linear Regression.

---

## 📊 Model Evaluation

The models are evaluated using standard regression metrics such as:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📁 Project Structure

```
.
├── Regr_Project.ipynb
├── sp500_companies.csv
├── README.md


## 📈 Results

This project demonstrates how financial variables can be analyzed using regression techniques to estimate company EBITDA.

Key outcomes include:

- Effective data preprocessing
- Insightful visualizations
- Linear Regression implementation
- Random Forest Regression implementation
- Performance comparison between models

---

## 🔮 Future Improvements

- Use multiple features instead of a single predictor.
- Apply feature engineering.
- Perform hyperparameter tuning.
- Implement Cross Validation.
- Experiment with Gradient Boosting, XGBoost, and CatBoost.
- Deploy the trained model using Streamlit or Flask.

---

## 📚 Libraries

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```
---

## 📷 Sample Visualizations

You can add screenshots of your graphs inside an `images/` folder and display them here.

Example:

```markdown
![Market Cap vs EBITDA](images/scatter_plot.png)

![Top Companies](images/top_companies.png)
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

If you'd like to improve this project, feel free to fork the repository and submit a pull request.

---

## 👨‍💻 Author

Chahat Ahuja
