# Classification of B-Cell Acute Lymphoblastic Leukemia Subtypes Using Logistic Regression and Deep Learning

## Project Overview

This project was completed as part of my M.S. in Bioinformatics and Computational Biology at George Mason University under the guidance of Dr. Christopher Lockhart.

The objective of this research was to investigate the effectiveness of traditional machine learning and deep learning approaches in classifying B-cell acute lymphoblastic leukemia (B-ALL) subtypes using gene-expression profiling.

This study compares Logistic Regression and a one-dimensional Convolutional Neural Network (1D CNN), evaluating their predictive performance, generalization capabilities, and interpretability.

## Research Objectives

- Develop a multiclass classification pipeline for four B-ALL subtypes.
- Compare traditional machine learning and deep learning approaches.
- Address class imbalance through class-weighted model training.
- Evaluate model performance using stratified five-fold cross-validation and held-out testing.
- Investigate model overfitting and generalization.
- Identify important gene-expression features using SHAP analysis.

## Dataset

- Source: NCBI Gene Expression Omnibus (GEO)
- Accession: GSE13159
- Original dataset: 2,096 leukemia samples
- Selected dataset: 442 B-ALL samples
- Data type: Microarray gene-expression profiles
- Training and cross-validation samples: 353
- Held-out testing samples: 89

Dataset: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE13159

### Leukemia Subtypes

1. Pro-B-ALL with t(11q23)/MLL
2. c-ALL/Pre-B-ALL with t(9;22)
3. c-ALL/Pre-B-ALL without t(9;22)
4. Mature B-ALL with t(8;14)

## Methodology

### Data Preprocessing

- Gene-expression data extraction
- Sample ID and phenotype matching
- Missing-value handling
- Numerical encoding of subtype labels
- Feature standardization
- Stratified 80/20 train-test splitting
- Class-weight calculation
- Prevention of data leakage during feature scaling

### Logistic Regression

The Logistic Regression model was implemented using PyTorch for multiclass classification.

Model characteristics:

- Multiclass classification
- L2 regularization
- LBFGS optimization
- Class-weighted loss function
- Regularization strength evaluation
- Five-fold stratified cross-validation

### 1D Convolutional Neural Network

The deep learning model was developed using PyTorch to investigate whether convolutional feature extraction could improve leukemia subtype classification.

Model architecture:

- Two one-dimensional convolutional layers
- 16 and 32 convolutional filters
- ReLU activation functions
- Max pooling
- Dropout regularization
- Fully connected classification layer
- Adam optimizer
- 25 training epochs
- Class-weighted loss function

## Model Evaluation

Both models were evaluated using:

- Training accuracy
- Validation accuracy
- Generalization gap
- Weighted precision
- Macro recall
- Weighted F1-score
- Macro F1-score
- ROC-AUC
- PR-AUC
- Confusion matrices
- Subtype-specific ROC and precision-recall curves

## Five-Fold Cross-Validation Results

| Metric | Logistic Regression | 1D CNN |
|---|---:|---:|
| Training Accuracy | 100.00% ± 0.00% | 92.50% ± 2.34% |
| Validation Accuracy | 89.23% ± 2.64% | 85.26% ± 4.31% |
| Generalization Gap | 10.77% ± 2.64% | 7.24% ± 2.19% |
| Weighted Precision | 89.55% ± 2.74% | 86.91% ± 3.22% |
| Macro Recall | 88.23% ± 1.84% | 83.51% ± 5.81% |
| Weighted F1-score | 89.19% ± 2.77% | 85.16% ± 4.04% |
| Macro F1-score | 91.45% ± 2.84% | 87.46% ± 3.74% |
| ROC-AUC | 96.65% ± 1.04% | 95.29% ± 1.69% |
| PR-AUC | 94.88% ± 1.45% | 92.13% ± 4.42% |

Values represent mean ± standard deviation across five cross-validation folds. PR-AUC values use the averaging conventions implemented in the respective model notebooks.

## Held-Out Test Performance

| Model | Test Accuracy |
|---|---:|
| Logistic Regression | 92.13% |
| 1D CNN | 88.76% |

Logistic Regression demonstrated higher predictive accuracy on the held-out test dataset, while the CNN demonstrated a smaller training-validation generalization gap.

## Model Interpretability

SHAP (Shapley Additive Explanations) was used to investigate the contribution of individual gene-expression features to Logistic Regression predictions.

The analysis identified 20 highly influential expression probes, including probes associated with genes such as:

- WFS1
- GPRIN3
- S100Z

Probe-to-gene annotation was performed to support biological interpretation of the model's predictions.

These findings represent model-associated features rather than experimentally validated clinical biomarkers.

## Results and Visualizations

The project includes:

- Model performance comparison table
- Logistic Regression confusion matrix
- CNN confusion matrix
- ROC curves
- Precision-recall curves
- Subtype-specific ROC curves
- Subtype-specific precision-recall curves
- Random-classifier performance baselines
- SHAP feature importance visualization
- Final research poster

## Key Findings

- Logistic Regression achieved higher validation and held-out test accuracy than the CNN.
- A more complex deep learning architecture did not necessarily improve classification performance.
- The CNN demonstrated a smaller training-validation generalization gap.
- Class imbalance presented challenges for evaluating minority subtypes.
- Classification errors were particularly evident between c-ALL/Pre-B-ALL subtypes with and without t(9;22).
- SHAP analysis provided insight into gene-expression features contributing to model predictions.

## Limitations

- Relatively small sample size for deep learning.
- Unequal representation of leukemia subtypes.
- Only 13 Mature B-ALL samples were available.
- Evidence of Logistic Regression overfitting.
- Evaluation was limited to a single gene-expression dataset.
- External validation and experimental verification of important genes are needed.

## Future Directions

- External validation using independent leukemia datasets.
- Evaluation of additional machine learning architectures.
- Feature selection and dimensionality reduction.
- Further hyperparameter optimization.
- Investigation of biologically relevant gene-expression signatures.
- Evaluation using larger and more balanced datasets.

## Technologies and Tools

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- SHAP
- MyGene.info
- Jupyter Notebook
- Google Colab
- NCBI GEO

## Research Areas

Bioinformatics | Computational Biology | Cancer Genomics | Gene Expression Analysis | Machine Learning | Deep Learning | Explainable AI | Precision Medicine

## Disclaimer

This project was conducted for academic research purposes and is not intended for clinical diagnosis or medical decision-making.

## Author

Aavash Pant

M.S. Bioinformatics and Computational Biology

George Mason University

Research Advisor: Dr. Christopher Lockhart

Completed: December 2026

## Acknowledgments

I would like to thank Dr. Christopher Lockhart for his guidance and support throughout this research project, as well as George Mason University's School of Systems Biology.
