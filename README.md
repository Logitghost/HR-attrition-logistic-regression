# Employee Attrition Prediction

A Machine Learning project to predict employee attrition using HR records, employee satisfaction surveys, and attendance patterns.

## Tech Stack
- Python, NumPy, Pandas
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

## Approach

- **Data Integration:** Combined five datasets containing employee information, survey responses, and attendance records.
- **Feature Engineering:** Created features such as average working hours, average check-in time, working-hour variability, late arrival ratio, and attendance rate.
- **Preprocessing:** Handled missing values, removed redundant columns, applied One-Hot Encoding and StandardScaler.
- **Model Development:** Built a Logistic Regression classification pipeline using Scikit-learn.

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | **85.83%** |
| Precision (Attrition) | 65% |
| Recall (Attrition) | 25% |
| F1-score (Attrition) | 0.37 |

*Evaluated on a held-out test set of 882 employees.*

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <repository-name>
```

### 2. Install dependencies

```bash
pip install numpy pandas scikit-learn matplotlib seaborn notebook
```

### 3. Download the dataset

Download the HR Analytics Case Study dataset from [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/hr-analytics-case-study).

Place all five CSV files in your project directory:

- `general_data.csv`
- `employee_survey_data.csv`
- `manager_survey_data.csv`
- `in_time.csv`
- `out_time.csv`

### 4. Run the notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells to preprocess the data, engineer features, and train the model.

**Note:** Update the dataset paths in the notebook to match your local directory.

## Key Learnings

- Integrating multiple datasets for machine learning.
- Feature engineering from employee attendance patterns.
- Building preprocessing pipelines using Scikit-learn.
- Applying classification techniques to HR analytics.
- Evaluating models on imbalanced datasets.

## Author

**Ridima Jain**

[GitHub](https://github.com/Logitghost)
