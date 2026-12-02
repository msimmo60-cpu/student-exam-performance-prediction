# Predicting University Student Exam Performance Using Machine Learning

**Author:** Morgan Simmons

**University:** University of North Carolina at Charlotte

**Course:** ITCS 3156 - Introduction to Machine Learning

**Semester:** Fall 2026

## Project Overview

This project investigates the effectiveness of machine learning in predicting university students' final exam scores using academic, demographic, behavioral, and lifestyle characteristics. Multiple Linear Regression and Decision Tree Regression are implemented and compared to identify the more effective predictive model.

## Project Objectives

- Explore relationships between student characteristics and academic performance.
- Develop a comprehensive machine learning pipeline.
- Compare linear and nonlinear regression algorithms.
- Investigate the effects of model complexity and feature selection.
- Identify potential applications for student success initiatives.

## Dataset

The dataset contains 10,000 student records and 27 original columns. According to the publisher, it aggregates anonymized student survey responses collected with consent from multiple universities.

[University Students Performance & Study Habits2026](https://www.kaggle.com/datasets/asifxzaman/university-students-performance-and-study-habits2026)

**Target variable:** `final_exam_score`

## Machine Learning Algorithms

- Multiple Linear Regression
- Decision Tree Regression
- Dummy Regressor (baseline benchmark)

## Methodology

1. Data exploration and visualization
2. Data preprocessing and feature encoding
3. Training, validation, and testing split
4. Model development
5. Hyperparameter tuning
6. Feature selection experiments
7. Final model evaluation
8. Results interpretation

## Final Results

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Baseline | 5.2544 | 49.0886 | 7.0063 | -0.0009 |
| Linear Regression | 3.7569 | 27.2221 | 5.2175 | 0.4450 |
| Decision Tree Regression | 3.1933 | 25.8906 | 5.0883 | 0.4721 |

## Results Visualizations

### Final Model Comparison

![Model Comparison](Figures/final_rmse_comparison.png)

### Decision Tree Hyperparameter Tuning

![Tree Depth Experiment](Figures/tree_depth_experiment.png)

### Academic vs. Lifestyle Features

![Feature Group Experiment](Figures/feature_group_experiment.png)

### Feature Importance

![Feature Importance](Figures/feature_importance.png)

## Key Findings

- Decision Tree Regression achieved the strongest test performance.
- A maximum tree depth of five provided the lowest validation RMSE among the tested depths.
- Decision Tree Regression reduced test RMSE by approximately 27.38% compared to the baseline.
- Study hours and class attendance were the most influential Decision Tree predictors.
- Academic features provided stronger predictive performance than lifestyle features alone.
- The concentration of perfect exam scores introduced a potential ceiling effect.

## Repository Structure

- `Data/` - Original dataset
- `Figures/` - Generated visualizations
- `Results/` - Experimental results
- `exam_prediction.ipynb` - Main project implementation
- `requirements.txt` - Required Python libraries

## How to Run

1. Download or clone this repository.
2. Install the required dependencies using `pip install -r requirements.txt`.
3. Open `exam_prediction.ipynb` in Jupyter Notebook or Visual Studio Code.
4. Run all notebook cells from the repository root.

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook, and Visual Studio Code.

## Limitations

The dataset may contain self reporting bias and may not represent all university student populations. Predictive associations should not be interpreted as causal relationships. Additional external validation is necessary before applying these models in educational environments.

## Acknowledgments

OpenAI's ChatGPT was used as a supplementary resource throughout this project to assist with project organization, code development, debugging, and refinement of written explanations. AI was used to support the learning and development process rather than serve as a replacement for the author's independent work.

The author actively participated in the implementation, execution, and evaluation of the machine learning models. All AI assisted contributions were reviewed for accuracy, relevance, and understanding. The author takes full responsibility for the final implementation, experimental results, analysis, interpretations, and conclusions presented in this project.

## References

"University Students Performance & Study Habits2026." *Kaggle*, uploaded by asifxzaman, https://www.kaggle.com/datasets/asifxzaman/university-students-performance-and-study-habits2026. Accessed 2 Dec. 2026.
