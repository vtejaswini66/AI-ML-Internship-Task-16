## Hyperparameter Tuning using GridSearchCV

### Objective
To improve model performance using GridSearchCV.

### Tools Used
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

### Dataset
Breast Cancer Dataset (sklearn built-in)

Dataset Link:
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html

### Steps Performed
1. Loaded dataset
2. Split into train and test sets
3. Trained default RandomForest model
4. Defined parameter grid
5. Applied GridSearchCV with 5-fold cross validation
6. Extracted best parameters
7. Compared default and tuned model performance

### Output Files
- breast_cancer.csv
- best_parameters.txt
- performance_comparison.csv

### Result
Tuned model achieved better accuracy than default model.
