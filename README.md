# Predicting Social Media Engagement Using Machine Learning

**Author:** Richard Lin  
**University:** University of Illinois Urbana-Champaign  
**Project:** IS 327 - Concepts of Machine Learning

## Project Overview

This project applies machine learning to predict social media engagement using historical Facebook post data. The analysis explores how content type and publication timing relate to audience engagement and compares multiple regression models.

## Dataset

- Source: UCI Machine Learning Repository
- Dataset: Facebook Live Sellers in Thailand
- Total records: 7,050
- Engineered features: 47
- Training records: 5,640
- Testing records: 1,410

[Original Dataset](https://archive.ics.uci.edu/dataset/488/facebook+live+sellers+in+thailand)

## Technologies Used

- Python 3.12
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## Methodology

1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Feature engineering and one-hot encoding
4. Training and testing data partitioning
5. Regression model development
6. Model performance evaluation and comparison

Only features available before publication were used for prediction to avoid target leakage.

## Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Ridge Regression | 532.51 | 996.87 | 0.1210 |
| Linear Regression | 533.46 | 997.27 | 0.1203 |
| Decision Tree | 482.26 | 1000.28 | 0.1150 |
| Random Forest | 467.91 | 1003.26 | 0.1097 |
| Baseline | 597.58 | 1063.71 | -0.0008 |

## Key Findings

- Ridge Regression achieved the lowest RMSE of 996.87.
- Reduced RMSE by 6.28% compared with the baseline model.
- Random Forest achieved the lowest MAE of 467.91.
- Video posts received approximately 5.2 times more average engagement than photo posts in the dataset.

## Visualizations

### Model Performance
![Model Performance](model_performance.png)

### Engagement by Content Type
![Engagement by Type](engagement_by_type.png)

### Engagement by Publication Hour
![Engagement by Hour](engagement_by_hour.png)

### Feature Importance
![Feature Importance](feature_importance.png)

### Actual vs. Predicted Engagement
![Actual vs. Predicted](actual_vs_predicted.png)

## Limitations and Future Improvements

The best RMSE model explained approximately 12.1% of the variation in engagement. Future improvements could include additional content and audience features, hyperparameter tuning, and time-based validation.

## How to Run

1. Download or clone this repository.
2. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Obtain Live_20210128.csv from the original dataset source and place it in the project folder.
4. Open Social_Media_Engagement.ipynb in Jupyter Notebook or Visual Studio Code.
5. Select a Python kernel and run all cells.