# Email Spam Detection Using Machine Learning

## Project Overview
This project uses machine learning algorithms to classify email-related records as spam or non-spam using the UCI Spambase dataset.

The objective is to train and evaluate multiple machine learning models and identify the best-performing model.

## Dataset
- **Source:** UCI Machine Learning Repository – Spambase
- **Original records:** 4,601
- **Features:** 57 numerical features
- **Target column:** `spam`
- **0:** Non-spam
- **1:** Spam

After preprocessing, 4,210 records remained.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle
- Google Colab
- Git and GitHub

## Data Preprocessing
- Checked missing values.
- Identified and removed 391 duplicate records.
- Checked target labels.
- Separated features and target.
- Split the dataset into 80% training and 20% testing data.

## Machine Learning Models
Three models were trained and evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 93.71% | 92.75% | 91.37% | 92.05% |
| Decision Tree | 90.74% | 88.17% | 88.69% | 88.43% |
| Random Forest | **94.54%** | **93.67%** | **92.56%** | **93.11%** |

Random Forest achieved the best overall performance among the three tested models.

## Best Model
The trained Random Forest model was saved as:

`spam_detection_model.pkl`

The saved model was loaded and tested using a sample from the test dataset.

## Project Files

- `email_spam_detection.ipynb` – Complete machine learning notebook.
- `spambase.csv` – Cleaned dataset.
- `spam_detection_model.pkl` – Trained Random Forest model.
- `Email_Spam_Detection_Project_Report.pdf` – Project documentation.
- `README.md` – Project overview and instructions.

## How to Run
1. Download or clone this repository.
2. Install the required Python libraries.
3. Open `email_spam_detection.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells in order.

Install the main libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Project Limitation
The UCI Spambase dataset contains numerical email-related features rather than original email text. Therefore, this model classifies numerical feature records and does not directly accept raw email messages.

## Conclusion
This project demonstrates data preprocessing, machine learning model training, performance evaluation, model comparison, and model saving. Random Forest achieved the highest accuracy of 94.54% among the tested models.