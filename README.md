
# AI-Driven Crop Recommendation System
<p align="center">
  <img width="100%"
       alt="AI-Driven Crop Recommendation"
       src="https://github.com/user-attachments/assets/e5e415fe-0494-49b8-a4de-2ca024b0fe10" />
</p>

## 1. Project Overview

This project applies Artificial Intelligence (AI) and Machine Learning
to recommend suitable crops based on soil characteristics and climatic
conditions.

The system demonstrates the interdisciplinary application of artificial
intelligence, data science and agriculture to support informed crop
selection and sustainable agricultural decision-making.

## 2. Project Objectives

- Explore relationships between environmental conditions and crop types.
- Develop and compare supervised machine learning models.
- Optimise model performance through hyperparameter tuning.
- Identify influential environmental predictors.
- Develop a crop recommendation prototype.

## 3. Dataset

The project uses the publicly available
[Crop Recommendation Dataset](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset).

| Attribute | Description |
|---|---|
| Observations | 2,200 |
| Input features | 7 |
| Target variable | Crop type |
| Crop categories | 22 |
| Problem type | Multiclass classification |

### Variable Classification

| Soil Characteristics | Climatic Conditions | Target Variable |
|---|---|---|
| Nitrogen (N) | Temperature | Crop type |
| Phosphorus (P) | Humidity | |
| Potassium (K) | Rainfall | |
| Soil pH | | |

## 4. Methodology

The project follows a structured machine learning workflow:

1. Data acquisition and quality assessment
2. Exploratory data analysis
3. Data preprocessing
4. Model development and comparison
5. Hyperparameter optimisation
6. Model evaluation
7. Feature importance analysis
8. Crop recommendation prototype

## 5. Machine Learning Models

Four supervised classification algorithms were evaluated:

- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

Random Forest was selected based on its observed cross-validation
performance.

## 6. Key Results

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 99.55% |
| Macro Precision | 99.57% |
| Macro Recall | 99.55% |
| Macro F1-Score | 99.55% |
| ROC-AUC | 99.9995% |
| Correct Predictions | 438/440 |

The leading predictors identified through permutation importance were
humidity, nitrogen and rainfall.

These results reflect performance on the available dataset and do not
guarantee equivalent performance under real-world agricultural conditions.

## 7. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- SciPy

## 8. Repository Structure

```text
ai-crop-recommendation/
├── Crop Recommendation.ipynb
├── data/
│   └── Crop_recommendation.csv
├── images/
├── documentation/
├── requirements.txt
├── .gitignore
└── README.md
```

## 9. Installation and Usage

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Crop Recommendation.ipynb` and execute the cells sequentially.

## 10. Limitations and Future Improvements

- Validate the model using African agricultural datasets.
- Incorporate seasonal and geographical information.
- Verify soil nutrient measurement units.
- Integrate real-time weather and soil monitoring data.
- Explore crop rotation and yield prediction.
- Develop an accessible web-based recommendation application.

## 11. Academic Information

| Attribute | Details |
|---|---|
| University | Universal Technology and Management University (UTAMU) |
| Programme | Master of Artificial Intelligence and Data Science |
| Course Code | CAI 8100 |
| Course | AI for Interdisciplinary Applications |
| Course Lecturer | Dr. Rufai Yusuf Zakari |
| Submission | December 2026 |

## 12. Author

**Odeke Elijah Faith**

Research interests: Machine Learning, Predictive Analytics,
Explainable AI and Applied Data Science.

---

*Applying artificial intelligence to real-world agricultural challenges.*
