# Sales Prediction using Python

## 📌 Project Overview
This project is a Machine Learning based Sales Prediction system developed using Python.  
The model predicts product sales based on advertising expenditures on different platforms such as TV, Radio, and Newspaper.

The project includes:
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Machine Learning Model Training
- Sales Prediction
- Model Evaluation

---

## 📂 Dataset Information

The dataset contains advertising data with the following features:

| Feature | Description |
|----------|-------------|
| TV | Advertising budget spent on TV |
| Radio | Advertising budget spent on Radio |
| Newspaper | Advertising budget spent on Newspaper |
| Sales | Product sales generated |

---

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis (EDA)

Performed:
- Dataset inspection
- Missing value checking
- Statistical analysis
- Correlation analysis
- Scatter plots
- Pairplots
- Heatmap visualization

### Key Insights
- TV advertising has the strongest impact on Sales.
- Radio advertising also shows positive correlation with Sales.
- Newspaper advertising has comparatively weaker influence.

---

## 🤖 Machine Learning Model

### Model Used
- Linear Regression

### Workflow
1. Data Loading
2. Data Cleaning
3. Feature Selection
4. Train-Test Split
5. Model Training
6. Prediction
7. Model Evaluation

---

## 📈 Model Evaluation

The model performance was evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

The model achieved high prediction accuracy on the testing dataset.

---

## 🔮 Sales Prediction

The trained model can predict future sales based on advertising expenditure values provided by the user.

Example:

```python
new_data = [[230, 40, 70]]
prediction = model.predict(new_data)
```

---

## 📷 Project Screenshots

Add screenshots of:
- Heatmap
- Scatter plots
- Prediction graph
- Output results

inside the `images/` folder.

---

## 📁 Project Structure

```text
CodeAlpha_SalesPrediction
│
├── data
│   └── Advertising.csv
│
├── notebook
│   └── sales_prediction.ipynb
│
├── images
│
├── sales_model.pkl
├── requirements.txt
└── README.md
```
---

## 🎯 Project Outcome

This project successfully demonstrates how Machine Learning can be used to predict sales based on advertising budgets and analyze marketing effectiveness.

---

## 📌 Internship Task

This project was completed as part of the CodeAlpha Data Science Internship Program.

---

## 👨‍💻 Author

Divyata Maurya