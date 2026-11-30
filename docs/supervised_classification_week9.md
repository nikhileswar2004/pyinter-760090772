# Week 9: Supervised Classification Workflow

**Author:** Paul Hewson

## Goal for the week

In this practical you will implement several functions that form part of a reproducible machine-learning workflow. The completed workflow trains classification models and produces a report investigating whether houses can be classified as old or new from a limited set of measurements.

## Learning objectives

By the end of this practical you should be able to:

- Prepare features for a supervised classification model.
- Split data into training and test sets.
- Train several classification algorithms.
- Generate predictions and predicted probabilities.
- Evaluate performance using classification metrics and ROC curves.
- Understand the role of train/test validation in supervised learning.

## Overview of the workflow

In supervised learning we use existing observations, where the outcome is known, to build a model that predicts the outcome for new observations.

```text
Raw data
    ↓
prepare_features()
    ↓
perform_split()
    ↓
get_classifier()
    ↓
train_model()
    ↓
generate_predictions()
    ↓
get_metrics_df()
    ↓
compute_roc_data()
    ↓
quarto render report
```

### Key concepts

- **Features (`X`)** are the predictor variables.
- **Labels (`y`)** are the outcomes we want to predict.
- The **training set** is used to fit the model.
- The **test set** is held back until the model is complete.
- Predictions made on the test set are compared with the true outcomes to evaluate performance.

## Working through the exercises

Each function contains instructions describing what it should do. Initially, most functions contain:

```python
raise NotImplementedExercise
```

or

```python
return NotImplementedExercise
```

These functions are wrapped with a decorator:

```python
@fallback_to(...)
```

### What does the fallback mechanism do?

If your implementation is missing, the decorator automatically runs a reference implementation from `stubs.py`.

This means:

- The workflow can still run even if some exercises are unfinished.
- You can implement and test functions one at a time.
- Once your function is working, your code is used instead of the stub.

## Producing the final report

Once the exercises are working, you can build the report:

```bash
dvc repro supervised_report
```

This will run the required stages of the workflow and render a Quarto report summarising the analysis.

### Research question

The dataset contains measurements taken from houses.

Our goal is to investigate whether a house can be classified as:

- **Old**
- **New**

using only a limited number of measured characteristics.

### What the report includes

The report combines:

- Exploratory visualisations.
- Classification model results.
- Performance metrics.
- ROC curves.

These outputs help us assess how much information about the age of a house is captured by the available variables.

### Thinking like a data scientist

As you read the report, consider:

- Which variables appear to separate old and new houses?
- Which classifier performs best?
- Is the classification good enough to be useful in practice?
- Would you trust a model built from these measurements to classify houses it has never seen before?
- What additional information might improve performance?

Remember that the goal is not simply to obtain a high score. The broader aim is to understand whether the available data contain enough information to distinguish old and new houses reliably.

## Details on specific exercises

### Exercise 1: `prepare_features()`

**Goal:** Separate the predictor variables from the target variable and prepare the feature matrix for modelling.

**Tasks**

1. Store the target variable in `y`.
2. Store all remaining columns in `X_pre`.
3. Convert any categorical predictors into dummy variables using `pd.get_dummies()`.
4. Return `X` and `y`.

**Useful methods**

```python
df.drop()
pd.get_dummies()
```

**Checks**

```python
print(X.shape)
print(y.shape)
print(X.head())
```

Make sure:

- The target variable is not present in `X`.
- Categorical variables have been converted into numeric columns.

**Common mistake:** Including the target variable in the predictor matrix.

### Exercise 2: `perform_split()`

**Goal:** Create training and test datasets.

**Tasks**

1. Use `train_test_split()`.
2. Create a 70/30 split.
3. Stratify on `y`.
4. Use a random state of `1999`.

**Useful method:** `train_test_split()`

**Checks**

```python
print(len(X_train))
print(len(X_test))
```

Expect approximately 70% training observations and 30% test observations.

**Why stratify?** Stratification preserves the class balance in both the training and test datasets. Without stratification, one dataset may contain disproportionately many examples from one class.

**Common mistake:** Using `stratify=None` instead of `stratify=y`.

### Exercise 3: `get_classifier()`

**Goal:** Return the correct classifier object from the `MODELS` dictionary.

| Name | Classifier |
|---|---|
| `"lda"` | Linear Discriminant Analysis |
| `"qda"` | Quadratic Discriminant Analysis |
| `"logistic"` | Logistic Regression |
| `"tree"` | Decision Tree |

**Check**

```python
clf = get_classifier("lda")
print(clf)
```

**Common mistake:** Returning the model name instead of the model object.

Incorrect:

```python
return model_type
```

Correct:

```python
return MODELS[model_type]
```

**Extension:** Try adding another classifier to the `MODELS` dictionary.

### Exercise 4: `train_model()`

**Goal:** Fit a classifier to training data.

**Tasks**

1. Call the model’s `fit()` method.
2. Return the fitted model.

**Useful method:** `model.fit()`

**Check**

```python
model = train_model(X_train, y_train, model)
print(model)
```

No error should occur.

**Common mistake:** Forgetting to return the fitted model.

### Exercise 5: `generate_predictions()`

**Goal:** Use a fitted model to generate predictions.

**Tasks**

1. Generate predicted class labels.
2. Generate predicted class probabilities.
3. Return both.

**Useful methods**

```python
model.predict()
model.predict_proba()
```

**Checks**

```python
print(y_pred[:5])
print(y_prob[:5])
```

You should see a vector of class predictions and a two-column matrix of class probabilities.

**Common mistake:** Using `predict()` twice instead of using `predict_proba()` for the probabilities.

### Exercise 6: `get_metrics_df()`

**Goal:** Create a classification summary table.

**Tasks**

1. Generate a classification report.
2. Convert it to a DataFrame.
3. Transpose the DataFrame.
4. Round values to two decimal places.

**Useful method:** `classification_report()`

The report must be generated with:

```python
output_dict=True
```

Otherwise the result is returned as formatted text rather than a dictionary.

**Check**

```python
metrics = get_metrics_df(y_test, y_pred)
print(metrics)
```

You should see columns similar to precision, recall, f1-score, and support.

**Common mistake:** Forgetting `output_dict=True`.

### Exercise 7: `encode_labels()`

**Goal:** Convert class labels into numeric values. Many machine learning metrics require labels encoded as integers.

**Tasks**

1. Create a `LabelEncoder`.
2. Fit it to the labels.
3. Transform the labels.
4. Return the encoded values.

**Useful class:** `LabelEncoder`

**Example**

```python
["old", "new", "old"]
```

might become:

```python
[1, 0, 1]
```

**Check**

```python
print(y_encoded[:10])
```

You should see integers.

**Common mistake:** Calling `fit()` but forgetting `transform()`.

### Exercise 8: `compute_roc_data()`

**Goal:** Calculate the information required to draw an ROC curve.

**Tasks**

1. Calculate the False Positive Rate (FPR).
2. Calculate the True Positive Rate (TPR).
3. Calculate the Area Under the Curve (AUC).
4. Return a DataFrame containing `fpr`, `tpr`, and `auc`.

**Useful methods:** `roc_curve()` and `auc()`

For binary classification:

```python
y_prob[:, 1]
```

contains the probability of belonging to the positive class. This is the quantity required by `roc_curve()`.

**Check**

```python
roc_df.head()
```

The DataFrame should contain FPR and TPR values.

**Common mistake:** Passing `y_prob` instead of `y_prob[:, 1]` to `roc_curve()`.

## Understanding the evaluation metrics

### Precision

Of all observations predicted to be positive: how many were actually positive?

### Recall

Of all observations that were actually positive: how many did the classifier find?

### F1 score

A balance between precision and recall.

### ROC curve

Shows the trade-off between the True Positive Rate and False Positive Rate across all possible decision thresholds.

### AUC

The Area Under the ROC Curve.

- 0.5 indicates random guessing.
- 1.0 indicates perfect discrimination.

| AUC | Interpretation |
|---|---|
| 0.50 | No predictive power |
| 0.60–0.70 | Weak |
| 0.70–0.80 | Reasonable |
| 0.80–0.90 | Strong |
| >0.90 | Excellent |

## Running the workflow

Activate the course environment:

```bash
conda activate pycw
```

Run the supervised workflow:

```bash
./run supervised
```

Rebuild the entire pipeline:

```bash
dvc repro
```

If DVC reports that nothing needs rebuilding, force rerunning a stage using the appropriate DVC command introduced in class.

> Note: These are the commands stated in the practical notes. The repository environment currently used for this coursework may have a different environment name; use the environment configured for your repository.

## Suggested development strategy

Do not attempt to complete all functions at once. A sensible order is:

1. `prepare_features()`
2. `perform_split()`
3. `get_classifier()`
4. `train_model()`
5. `generate_predictions()`
6. `get_metrics_df()`
7. `encode_labels()`
8. `compute_roc_data()`

Run the workflow after each completed exercise.

Because of the fallback mechanism, unfinished exercises will continue using the provided reference implementations.

## Stretch activities

### Compare classifiers

Run LDA, QDA, Logistic Regression, and Decision Tree. Which has the highest AUC?

### Modify the tree

Change:

```python
max_depth=5
```

to:

```python
max_depth=2
```

and then:

```python
max_depth=10
```

How do the results change?

### Add a new classifier

For example:

```python
from sklearn.ensemble import RandomForestClassifier
```

Add it to the `MODELS` dictionary and compare performance.

### Investigate class balance

Remove stratification from the train/test split. How does this affect the results?

### Think statistically

Consider a classification problem where false negatives are more costly than false positives. Examples include disease screening, fraud detection, and safety-critical systems.

Would you focus most on precision, recall, F1 score, or AUC? Why?

## Before you finish

You should be able to explain:

- What supervised learning is.
- Why we split data into training and test sets.
- The difference between predictions and probabilities.
- What an ROC curve shows.
- Why AUC is useful.
- The strengths and weaknesses of at least two classification methods used in this practical.
