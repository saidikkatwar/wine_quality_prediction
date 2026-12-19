# Wine Quality Prediction using Machine Learning

## Project Overview
This project uses machine learning regression algorithms to predict the quality of red wine based on its physicochemical properties.

The objective is to analyze the dataset, preprocess the data, train multiple regression models, and compare their performance using evaluation metrics.

## Dataset
- Dataset: Red Wine Quality Dataset
- File: `winequality-red.csv`
- Total records after removing duplicates: 1,359
- Input features: 11
- Target variable: `quality`

### Features
1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Algorithms
The following six regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. K-Nearest Neighbors (KNN) Regressor
5. Support Vector Regressor (SVR)
6. AdaBoost Regressor

Random Forest and AdaBoost are ensemble learning algorithms.

## Project Workflow
1. Dataset Understanding
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Feature Selection
5. Train-Test Split
6. Feature Scaling
7. Model Training
8. Model Evaluation
9. Performance Comparison

## Model Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Random Forest | 0.4674 | 0.6173 | 0.4620 |
| SVR | 0.4655 | 0.6302 | 0.4393 |
| AdaBoost | 0.4931 | 0.6306 | 0.4386 |
| Linear Regression | 0.5041 | 0.6565 | 0.3915 |
| KNN | 0.5397 | 0.7129 | 0.2825 |
| Decision Tree | 0.6507 | 0.9452 | -0.2612 |

## Best Performing Model
Random Forest Regressor achieved the highest R² score of **0.4620** and the lowest RMSE of **0.6173**.

Therefore, Random Forest was the best-performing model among the six algorithms tested on the given test set.

## How to Run the Project

1. Clone or download this repository.
2. Open `wine_quality_prediction.ipynb` using Google Colab or Jupyter Notebook.
3. Upload `winequality-red.csv` to your working environment.
4. Run the notebook cells sequentially.

## Conclusion
This project demonstrates how machine learning regression algorithms can be used to predict wine quality. Different algorithms were compared, and Random Forest achieved the best overall performance in this experiment.

## Author
GitHub: [@saidikkatwar](https://github.com/saidikkatwar)
