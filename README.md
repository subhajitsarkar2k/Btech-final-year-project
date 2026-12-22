# Rainfall Prediction Using Machine Learning

A B.Tech Final-Year Project focused on predicting rainfall using machine learning techniques and historical weather data.

The project explores how machine learning algorithms can be applied to meteorological data to identify patterns and predict the possibility of rainfall. It uses Python and popular data science libraries to perform data analysis, visualization, model development, and prediction.

## Project Overview

Rainfall prediction is important in areas such as agriculture, water resource management, flood prevention, and disaster preparedness.

Weather conditions are influenced by several meteorological factors. By analyzing historical weather data, machine learning models can learn patterns that may help predict rainfall occurrence.

The objective of this project is to explore rainfall prediction using machine learning algorithms, with a focus on the Random Forest Classifier.

## Objectives

- Explore and understand historical weather data.
- Perform data analysis and visualization.
- Prepare the dataset for machine learning.
- Develop and evaluate machine learning classification models.
- Explore the application of Random Forest and Logistic Regression for rainfall prediction.
- Save the trained model for future use.

## Technologies & Libraries

**Programming Language**
- Python

**Data Analysis and Manipulation**
- NumPy
- Pandas

**Data Visualization**
- Matplotlib
- Seaborn

**Machine Learning**
- Scikit-learn
- Random Forest Classifier
- Logistic Regression

**Development Environment**
- Jupyter Notebook

## Project Workflow

The project follows a machine learning workflow:

1. **Data Collection:** Work with historical weather datasets.
2. **Data Exploration:** Understand the dataset and examine its characteristics.
3. **Data Preprocessing:** Prepare the data for machine learning.
4. **Data Visualization:** Use charts and plots to explore weather-related patterns.
5. **Model Development:** Apply machine learning classification algorithms.
6. **Model Evaluation:** Evaluate the developed models to understand their predictive performance.
7. **Model Persistence:** Save the trained model using a Pickle file.

## Repository Structure

```text
Btech-final-year-project/
│
├── Prediction of rain.csv
├── weatherAUS.csv
├── Rain_Pred_RFC.ipynb
├── model.pkl
├── README.md
└── .gitattributes
```

| File | Description |
|---|---|
| `weatherAUS.csv` | Historical weather dataset |
| `Prediction of rain.csv` | Additional rainfall prediction dataset |
| `Rain_Pred_RFC.ipynb` | Jupyter Notebook containing the project implementation |
| `model.pkl` | Saved machine learning model |
| `README.md` | Project documentation |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/subhajitsarkar2k/Btech-final-year-project.git
```

### 2. Navigate to the Project Directory

```bash
cd Btech-final-year-project
```

### 3. Install the Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Rain_Pred_RFC.ipynb` and execute the notebook cells to explore the implementation.

## Machine Learning Algorithms

The project explores the following classification algorithms:

**Random Forest Classifier**

An ensemble learning algorithm that combines multiple decision trees to make predictions. It is used as the primary model in the project notebook.

**Logistic Regression**

A classification algorithm used to model the relationship between input features and a categorical outcome.

## Applications of Rainfall Prediction

- Agricultural planning and crop management.
- Water resource management.
- Flood risk assessment.
- Weather monitoring and forecasting.
- Disaster preparedness.

## Learning Outcomes

Through this project, I gained practical exposure to:

- Working with real-world weather datasets.
- Data analysis and visualization using Python.
- Machine learning classification techniques.
- Model development and persistence.
- Applying machine learning to a real-world prediction problem.

## Future Improvements

- Experiment with additional machine learning algorithms.
- Improve model evaluation and compare performance.
- Explore feature selection and hyperparameter tuning.
- Develop an interactive interface for rainfall prediction.
- Investigate the use of more recent weather data.

## Author

**Subhajit Sarkar**

B.Tech – Computer Science and Engineering

- GitHub: [subhajitsarkar2k](https://github.com/subhajitsarkar2k)
- LinkedIn: [Subhajit Sarkar](https://www.linkedin.com/in/subhajit-sarkar-89a120209)

---

*This project was developed as part of my B.Tech final-year academic work.*
