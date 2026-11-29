# PhiUSIIL Phishing Detection: A Domain-Disjoint Feature Comparison

## Project Overview

This project investigates machine learning-based phishing website detection using the **PhiUSIIL Phishing URL Dataset**.

The study compares three feature configurations:

- **URL-only features:** Information extracted from website URLs.
- **Page-only features:** Information extracted from webpage content and structure.
- **All features:** A combination of URL and webpage features.

The objective is to evaluate how these feature groups perform across multiple machine learning models and to investigate whether high detection performance remains consistent when websites from the same domain are kept together during validation.

## Research Focus

The project examines the following questions:

1. How do URL-only and page-only features compare in phishing detection?
2. Does combining both feature groups improve model performance?
3. How do different machine learning algorithms perform under domain-grouped validation?
4. How much do selected dominant features contribute to detection performance?
5. How does model performance compare with simple baseline approaches?

## Dataset

The project uses the **PhiUSIIL Phishing URL Dataset**, containing approximately 235,795 records.

The dataset is included in the `Dataset/` directory.

The original dataset labels are recoded in the analysis notebook as follows:

| Class | Encoded label |
|---|---:|
| Legitimate | 0 |
| Phishing | 1 |

Raw text fields such as URL, Domain, Title and FILENAME are not used directly as model input features. The Domain field is used for grouping during validation.

Please refer to the original dataset source and its licence before redistributing the dataset. If redistribution is not permitted, download it from the original source and place it in the `Dataset/` directory.

## Machine Learning Models

The study evaluates five machine learning algorithms:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Multi-Layer Perceptron (MLP)

## Experimental Methodology

The main evaluation uses **5-fold Stratified Group Cross-Validation**, with website domains used as groups. This helps prevent records belonging to the same domain from appearing in both the training and validation portions of a fold.

The experiments compare the URL-only, page-only and all-feature configurations.

The evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Confusion matrix counts (TN, FP, FN and TP)

Additional analyses include:

- Majority-class and URLSimilarityIndex baseline comparisons
- Feature ablation experiments
- Nested hyperparameter tuning for XGBoost
- SHAP-based feature importance analysis
- Tree-based feature importance analysis
- Misclassification and error analysis

## Repository Structure

```text
PhiUSIIL-Phishing-Detection/
│
├── Notebooks/
│   ├── PhiUSIIL_Phishing_Detection_Master_Final.ipynb
│   ├── PhiUSIIL_Common_5Fold_Evaluation.ipynb
│   ├── PhiUSIIL_Logistic_Regression.ipynb
│   └── Decision_Tree_Random_Forest_Phishing_Detection.ipynb
│
├── Result CSVs/
|
|   ├──Feature Importance and SHAP results/
|   |  ├──Mean_Absolute_SHAP.png
|   |  ├──SHAP_value.png
|   |  ├──shap_importance_by_fold.csv
|   |  ├──shap_importance_mean_std.csv
|   |  ├──tree_feature_importance_by_fold.csv
|   |  └──tree_feature_importance_summary.csv
│   ├── ablation_fold_results_checkpoint.csv
│   ├── all_models_fold_results_checkpoint.csv
│   ├── group_ablation_xgboost.csv
│   ├── model_summary.csv
│   ├── model_fold_results.csv
│   ├── ablation_summary.csv
│   ├── url_page_misclassified_examples.csv
│   ├── ablation_fold_results.csv
│   ├── xgboost_nested_tuning_v1_results.csv
│   ├── xgboost_nested_tuning_v1_checkpoint.csv
│   └──all_features_misclassified_examples.csv
│
├── Graphs and Figures/
│   ├── Figure_3_Five_Fold_F1_Boxplots.png
│   ├── pipeline.png
│   ├── fig_confusion.png
│   ├── fig_ablation.png
│   ├── fig_eda.png
│   ├── fig_roc_pr.png
│   ├── fig_learning_curve.png
│   ├── F1_Boxplot_All_features.png
│   ├──  F1_Boxplot_Page_only.png
│   ├──  F1_Boxplot_URL_only.png
│   └── PhiUSIIL_Methodology_Flowchart.png
│
├── Research Paper/
│   ├── Phishing_Website_Detection_Research_Paper.pdf
├── README.md
└── requirements.txt
```

## Requirements

The main notebook uses Python and the following libraries:

- pandas
- NumPy
- scikit-learn
- XGBoost
- SHAP
- Matplotlib
- SciPy
- psutil

Install the required libraries using:

```bash
pip install pandas numpy scikit-learn xgboost shap matplotlib scipy psutil
```

Some notebook cells also use Google Colab-specific functionality. If running locally, those cells may need to be adapted.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Make sure the dataset is available in the `Dataset/` directory.
4. Open the `Notebooks/PhiUSIIL_Phishing_Detection_Final.ipynb` notebook in Jupyter Notebook, JupyterLab or Google Colab.
5. Run the notebook cells in sequence.
6. Check the `Result CSVs/` directory for exported experimental results and the `Graphs and Figures/` directory for visualizations.

**Note:** Some notebooks may contain separate or earlier experiments. The final notebook should be treated as the primary workflow for the main study.

## Results and Visualizations

The repository contains figures and exported CSV files supporting the experimental analysis, including:

- Five-fold F1-score comparisons
- Confusion matrices
- ROC and Precision-Recall curves
- Learning curves
- Feature importance and SHAP analysis
- Feature ablation results

The exported CSV files provide the underlying fold-level and summary results for further inspection.

## Limitations

The results should be interpreted within the scope of the dataset and experimental setup.

- Evaluation is based on the PhiUSIIL dataset.
- Domain-grouped cross-validation does not, by itself, establish performance on every real-world phishing environment.
- Performance on unseen datasets, future phishing campaigns and changing attacker behaviour requires additional external and temporal evaluation.
- Very high validation scores should not automatically be interpreted as guaranteed real-world detection performance.

## Contributors

- Minahil Akhtar
- Javeria Anwar
- Zainab Sarwar
- Nafar Fatima

## Acknowledgements

We acknowledge the creators and providers of the PhiUSIIL dataset and the developers of the open-source libraries used in this research.
