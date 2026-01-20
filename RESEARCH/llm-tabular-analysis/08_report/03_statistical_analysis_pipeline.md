# Statistical Analysis Pipeline: Regression and Feature Importance

## scikit-learn Regression Implementation

### Linear Regression Pipeline

```python
from sklearn.linear_model import LinearRegression, Ridge, Lasso
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.metrics import r2_score, mean_squared_error
import numpy as np

def create_regression_pipeline(numeric_features: list, categorical_features: list = None):
    """Create a regression pipeline with preprocessing."""

    transformers = [
        ('num', StandardScaler(), numeric_features)
    ]

    if categorical_features:
        from sklearn.preprocessing import OneHotEncoder
        transformers.append(
            ('cat', OneHotEncoder(handle_unknown='ignore', sparse_output=False),
             categorical_features)
        )

    preprocessor = ColumnTransformer(transformers)

    pipeline = Pipeline([
        ('preprocessor', preprocessor),
        ('regressor', Ridge(alpha=1.0))  # Ridge for regularization
    ])

    return pipeline

def fit_and_evaluate(pipeline, X, y):
    """Fit pipeline and return evaluation metrics."""
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )

    pipeline.fit(X_train, y_train)
    y_pred = pipeline.predict(X_test)

    return {
        'r2': r2_score(y_test, y_pred),
        'rmse': np.sqrt(mean_squared_error(y_test, y_pred)),
        'cv_scores': cross_val_score(pipeline, X, y, cv=5)
    }
```

### Random Forest for Feature Importance

```python
from sklearn.ensemble import RandomForestRegressor
from sklearn.inspection import permutation_importance
import pandas as pd

def analyze_feature_importance(X, y, feature_names: list):
    """
    Compute feature importance using both MDI and permutation methods.

    Returns dict with importance rankings and recommendations.
    """

    # Train Random Forest
    rf = RandomForestRegressor(n_estimators=100, random_state=42, n_jobs=-1)
    rf.fit(X, y)

    # Method 1: Mean Decrease Impurity (MDI) - built-in
    mdi_importance = pd.DataFrame({
        'feature': feature_names,
        'importance_mdi': rf.feature_importances_
    }).sort_values('importance_mdi', ascending=False)

    # Method 2: Permutation Importance (more reliable)
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
    rf.fit(X_train, y_train)

    perm_importance = permutation_importance(
        rf, X_test, y_test,
        n_repeats=30,
        random_state=42,
        n_jobs=-1
    )

    perm_df = pd.DataFrame({
        'feature': feature_names,
        'importance_perm': perm_importance.importances_mean,
        'importance_std': perm_importance.importances_std
    }).sort_values('importance_perm', ascending=False)

    # Combine results
    combined = mdi_importance.merge(perm_df, on='feature')

    return {
        'combined_importance': combined,
        'top_features_mdi': mdi_importance.head(10)['feature'].tolist(),
        'top_features_perm': perm_df.head(10)['feature'].tolist(),
        'model_r2': rf.score(X_test, y_test)
    }
```

## Feature Importance Methods Comparison

### Mean Decrease Impurity (MDI)
- **Pros**: Fast, built-in, no additional computation
- **Cons**: Biased toward high-cardinality features, only for tree models
- **Use When**: Quick exploration, initial feature screening

### Permutation Importance
- **Pros**: Model-agnostic, unbiased, works on test set
- **Cons**: Slower (requires multiple model evaluations), affected by correlated features
- **Use When**: Final reporting, any model type, production systems

### SHAP Values (Alternative)
```python
# For deeper interpretability (optional dependency)
import shap

def explain_with_shap(model, X):
    """Generate SHAP explanations for feature importance."""
    explainer = shap.TreeExplainer(model)
    shap_values = explainer.shap_values(X)

    # Summary plot
    shap.summary_plot(shap_values, X, show=False)

    return shap_values
```

## Handling Correlated Features

**Warning from sklearn docs**: When features are strongly correlated, permuting one doesn't reduce performance because the model accesses its information through the correlated feature.

```python
from sklearn.cluster import AgglomerativeClustering
from scipy.stats import spearmanr

def handle_correlated_features(X, threshold=0.7):
    """Cluster correlated features and select representatives."""

    # Compute correlation matrix
    corr = spearmanr(X).correlation

    # Cluster features
    clustering = AgglomerativeClustering(
        n_clusters=None,
        distance_threshold=1-threshold,
        metric='precomputed',
        linkage='complete'
    )
    clustering.fit(1 - np.abs(corr))

    # Select one feature per cluster (highest variance)
    feature_clusters = {}
    for i, label in enumerate(clustering.labels_):
        if label not in feature_clusters:
            feature_clusters[label] = []
        feature_clusters[label].append(i)

    # Select representative features
    representatives = []
    for cluster_features in feature_clusters.values():
        if len(cluster_features) == 1:
            representatives.append(cluster_features[0])
        else:
            # Pick feature with highest variance
            variances = X[:, cluster_features].var(axis=0)
            representatives.append(cluster_features[np.argmax(variances)])

    return representatives
```

## Complete Analysis Function

```python
def run_statistical_analysis(df, target_column: str, feature_columns: list):
    """
    Run complete statistical analysis pipeline.

    Returns dict with regression metrics and feature importance.
    """
    import polars as pl

    # Handle Polars DataFrame
    if isinstance(df, pl.DataFrame):
        X = df.select(feature_columns).to_numpy()
        y = df.select(target_column).to_numpy().ravel()
    else:
        X = df[feature_columns].values
        y = df[target_column].values

    # Linear Regression
    linear_results = fit_linear_regression(X, y)

    # Feature Importance
    importance_results = analyze_feature_importance(X, y, feature_columns)

    # Combine
    return {
        'regression': {
            'r2': linear_results['r2'],
            'rmse': linear_results['rmse'],
            'cv_mean': linear_results['cv_scores'].mean(),
            'cv_std': linear_results['cv_scores'].std()
        },
        'feature_importance': importance_results['combined_importance'],
        'top_features': importance_results['top_features_perm'],
        'model_quality': 'good' if importance_results['model_r2'] > 0.7 else 'moderate'
    }
```

## LLM Integration for Interpretation

```python
def generate_analysis_narrative(results: dict, llm) -> str:
    """Use LLM to generate human-readable analysis narrative."""

    prompt = f"""
    Based on the following statistical analysis results, provide a clear interpretation:

    ## Regression Results
    - R-squared: {results['regression']['r2']:.3f}
    - RMSE: {results['regression']['rmse']:.3f}
    - Cross-validation: {results['regression']['cv_mean']:.3f} (+/- {results['regression']['cv_std']:.3f})

    ## Top Features by Importance
    {results['top_features'][:5]}

    Write a 3-4 sentence summary explaining:
    1. How well the model fits the data
    2. Which features are most predictive
    3. Any caveats or limitations
    """

    return llm.query(prompt)
```

## Sources
- [scikit-learn Permutation Importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
- [scikit-learn Random Forest Feature Importance](https://scikit-learn.org/stable/auto_examples/ensemble/plot_forest_importances.html)
- [Machine Learning Mastery - Feature Importance](https://machinelearningmastery.com/calculate-feature-importance-with-python/)
