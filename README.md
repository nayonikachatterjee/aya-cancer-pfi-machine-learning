# Machine Learning for Cancer Survivorship: An Analysis of Progression-Free Interval Events Among AYA Cancer Patients

## Project Overview

Adolescent and young adult (AYA) cancer patients face unique challenges throughout treatment and survivorship. Understanding the characteristics associated with progression-related outcomes can help inform future research into this population.

This project explores the application of machine learning to classify recorded progression-free interval (PFI) events among AYA cancer patients using clinical and demographic characteristics from The Cancer Genome Atlas Clinical Data Resource (TCGA-CDR).

Originally developed as a final project for my Applied Machine Learning course as part of my MS in Data Analytics at McDaniel College, this project brings together my interests in cancer survivorship research and quantitative data analysis. The analysis was subsequently refined for this portfolio to improve methodological rigor, reproducibility, and interpretability.

## Research Questions

1. How effectively can machine learning models classify recorded PFI events among AYA cancer patients using available clinical and demographic characteristics?
2. Which clinical and demographic characteristics contribute most to model performance?

## Dataset

The analysis uses the TCGA Pan-Cancer Clinical Data Resource (TCGA-CDR).

[Official Dataset and Documentation](https://gdc.cancer.gov/about-data/publications/PanCan-Clinical-2018)

| Dataset Characteristic | Value |
|---|---:|
| Original dataset | 11,160 patients |
| AYA population (ages 18–39) | 1,136 patients |
| Final analytical sample | 1,097 patients |
| Training sample | 877 patients |
| Test sample | 220 patients |
| Recorded PFI events | 30.1% |

### Predictor Variables

- Age at initial pathologic diagnosis
- Gender
- Race
- Cancer type
- Pathologic tumor stage

### Outcome Variable

Progression-free interval (PFI) event status:

- **0:** No PFI event recorded by the last available follow-up
- **1:** Recorded PFI event

This analysis focuses on binary event classification rather than time-to-event prediction.

## Methodology

### Exploratory Data Analysis

- Missing data assessment
- Outcome distribution and class imbalance
- Cancer-type distribution
- Variation in recorded PFI events across clinical and demographic characteristics

### Data Preprocessing

- Missing-value handling
- Tumor stage consolidation
- Rare cancer-type grouping
- One-hot encoding of categorical variables
- Standardization of numerical features
- Stratified 80/20 training-test split

### Machine Learning Models

Three supervised classification algorithms were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

A majority-class baseline was established for comparison.

### Model Optimization

- GridSearchCV with five-fold stratified cross-validation
- F1-score as the primary optimization metric
- Class weighting to address outcome imbalance
- Hyperparameter tuning to manage model complexity
- Fold-specific preprocessing pipelines to reduce information leakage

### Model Evaluation and Interpretation

- Accuracy, precision, recall, F1-score, and ROC-AUC
- Confusion matrix comparison
- Precision-recall curves and average precision
- Classification threshold analysis using out-of-fold training predictions
- Permutation importance

## Key Findings

### Model Performance

The tuned Random Forest achieved the strongest overall performance across the primary evaluation metrics among the optimized models.

| Model (Tuned) | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.664 | 0.457 | 0.636 | 0.532 | 0.734 |
| Decision Tree | 0.632 | 0.426 | 0.652 | 0.515 | 0.701 |
| Random Forest | 0.659 | 0.456 | 0.712 | 0.556 | 0.752 |

### Impact of Model Optimization

Following hyperparameter optimization and revised preprocessing, Random Forest demonstrated:

- An increase in recall from 37.9% to 71.2%
- An increase in F1-score from 0.417 to 0.556
- A reduction in false negatives from 41 to 19
- An average precision of 0.612, compared with a no-skill baseline of 0.300

These improvements came at the expense of increased false positives, illustrating the importance of evaluating multiple performance metrics when working with imbalanced health outcomes.

### Feature Importance

Cancer type was the most influential predictor in the tuned Random Forest model, followed by pathologic tumor stage.

| Feature | Mean Permutation Importance |
|---|---:|
| Cancer Type | 0.150 |
| Tumor Stage | 0.024 |
| Race | 0.010 |
| Age at Diagnosis | 0.004 |
| Gender | -0.006 |

Permutation importance reflects model reliance on individual predictors rather than their causal or clinical significance.

## Visualizations

### 1. Initial vs. Tuned Model Performance

![Initial vs. Tuned F1-Scores](images/f1_score_comparison.png)

*All three models demonstrated improvements in F1-score following hyperparameter optimization and revised preprocessing, with Random Forest showing the largest improvement.*

### 2. Random Forest Classification Performance

![Random Forest Confusion Matrix Comparison](images/random_forest_confusion_matrices.png)

*The tuned Random Forest identified 22 additional recorded PFI events, increasing recall from 37.9% to 71.2%, although this came at the expense of increased false positives.*

### 3. Permutation Feature Importance

![Permutation Feature Importance](images/permutation_feature_importance.png)

*Cancer type emerged as the most influential predictor, followed by pathologic tumor stage. Error bars represent one standard deviation across 20 permutations.*

Additional visualizations, including exploratory data analysis, precision-recall curves, and classification threshold analysis, are available in the complete notebook.

[View the Complete Analysis Notebook](AYA_PFI_Machine_Learning.ipynb)

## Limitations and Future Directions

- Substantial missingness in tumor stage information
- Small sample sizes for certain cancer types
- Exclusion of patients with missing PFI outcomes
- Limited clinical, treatment-related, and socioeconomic predictors
- Binary classification does not account for follow-up duration or censoring
- Hyperparameter optimization and threshold selection used the same training dataset
- Reuse of the original test dataset during portfolio revisions
- Absence of independent external validation

Future research could incorporate additional clinical and socioeconomic variables, explore survival analysis methods, and evaluate performance using independent AYA cancer datasets.

This project is exploratory and educational. It is not intended for clinical decision-making.

## Tools and Technologies

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- scikit-learn

## Repository Structure

- `AYA_PFI_Machine_Learning.ipynb` — Complete analysis, visualizations, and interpretations
- `README.md` — Project overview and documentation
- `requirements.txt` — Python package dependencies
- `.gitignore` — Repository exclusion rules
- `images/` — Selected visualizations from the machine learning analysis

## Reproducing the Analysis
The analysis was developed and executed using Python 3.11.7. The package versions used in the original environment are documented in `requirements.txt`.

1. Download or clone this repository.
2. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Download Supplemental Table S1 from the [official TCGA-CDR data source](https://gdc.cancer.gov/about-data/publications/PanCan-Clinical-2018).
4. Save the dataset as `TCGA-CDR-SupplementalTableS1.xlsx` in the same directory as the Jupyter Notebook.
5. Open `AYA_PFI_Machine_Learning.ipynb` in Jupyter Notebook or JupyterLab.
6. Restart the kernel and run all cells.

The original patient-level dataset is not redistributed in this repository.

## References

Liu, J., et al. (2018). An integrated TCGA pan-cancer clinical data resource to drive high-quality survival outcome analytics. *Cell, 173*(2), 400–416.e11.

https://doi.org/10.1016/j.cell.2018.02.052

[TCGA Pan-Cancer Clinical Data Resource](https://gdc.cancer.gov/about-data/publications/PanCan-Clinical-2018)

[Scikit-learn Documentation](https://scikit-learn.org/stable/)

## Acknowledgements

This analysis is based on data generated by the [TCGA Research Network](https://www.cancer.gov/tcga) and made available through the National Cancer Institute's Genomic Data Commons.

I gratefully acknowledge the patients who contributed their data and the researchers whose efforts made this resource available to the scientific community.

## About the Author

**Nayonika Chatterjee**

As a trained anthropologist and data analyst, I am passionate about bridging the gap between qualitative insights and quantitative analysis to advance interdisciplinary research and inform public policy.

My research interests lie in cancer survivorship, particularly the experiences of adolescent and young adult cancer survivors and the social, cultural, and structural factors that shape their health outcomes and access to care.

I am interested in integrating ethnography, statistical analysis, and computational methods to better understand patient experiences, amplify diverse voices, and contribute to more equitable healthcare practices.

This project reflects my growing interest in applying machine learning and other quantitative approaches to cancer survivorship research, an area I hope to continue exploring through future doctoral research.
