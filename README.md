# Ames Housing Price Pipeline: Imputation, Cross-Validation & Feature Selection

An end-to-end regression pipeline for **home sale prices in Ames, Iowa** (about 2,900 homes, 80 features), from messy raw data to a selected, tested model.

## Pipeline
1. **[Missing data and encoding](01_imputation_encoding_cross_validation.ipynb):** profiled nulls column by column, imputed with strategies matched to each feature type (most-frequent for categoricals, transformations for numerics), and one-hot encoded categoricals
2. **Validation design:** compared a single split, 5-fold, repeated 5-fold, and leave-one-out cross-validation, and showed how much the *same model's* estimated error moves with the validation scheme
3. **[Feature selection vs. regularization](02_feature_selection_and_ridge.ipynb):** forward selection (41 features), backward selection (34 features), and ridge regression (α = 300)

## Results
| Model | CV RMSE |
|---|---|
| Ridge (α = 300) | $31,154 |
| Forward selection (41 features) | $30,313 |
| **Backward selection (34 features)** | **$30,232** |

**Selected model on the held-out test set: RMSE $33,732.**

**Takeaway:** a 34-feature model beat ridge regression on all features. Fewer, better features gave equal or better accuracy with a model a person can actually explain.

**Skills:** data cleaning · imputation · cross-validation design · stepwise selection · regularization

<sub>Built for Machine Learning Fundamentals (DX603), M.S. in Data Science and Artificial Intelligence, Boston University, Spring 2026.</sub>
