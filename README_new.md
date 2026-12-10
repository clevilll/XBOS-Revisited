# XBOS Revisited — m-XBOS

**<ins>M</ins>odified Cross (X)-Interaction-<ins>B</ins>ased <ins>O</ins>utlier <ins>S</ins>core**: A compatibility-focused revision of the original Cross-Interaction-Based Outlier Score (XBOS), supporting hyperparameter optimization, runtime analysis, and reproducible anomaly detection benchmarks.

## What is m-XBOS?

m-XBOS revisits the original Cross-Interaction-Based Outlier Score (XBOS), introduced by [Kanatoko in 2018](https://www.scutum.jp/information/waf_tech_blog/2018/03/waf-blog-054.html). XBOS is a cluster-based unsupervised outlier detection algorithm that considers cluster populations and distances between clusters. A small cluster near a large cluster may be considered less anomalous than an equally small but isolated cluster.

This project aims to improve implementation compatibility, correctness, computational efficiency, and scientific reproducibility through minimal, targeted modifications while preserving the original scoring mechanism.

## Implementation Improvements

| Component | Original XBOS | m-XBOS |
|---|:---:|:---:|
| Clustering | K-Means | K-Means |
| Cluster frequencies | Original Pandas implementation | `groupby('cluster').size()` |
| Centroid distances | Original NumPy calculation | Explicit scalar extraction and conversion |
| Cross-interaction scoring | Original | Unchanged |
| Observation scoring | Python loops | Unchanged |
| Computational performance | Original PoC | Bottleneck investigation; speedup not established |
| Reproducibility | Original PoC | Documented modifications and planned benchmarks |

### 1. Pandas compatibility

```python
cluster_score = assign.groupby('cluster').size().apply(lambda x: x / length)
```

This calculates relative cluster frequencies using group sizes.

### 2. NumPy compatibility

```python
dist = float(abs(kmeans.cluster_centers_[i] - kmeans.cluster_centers_[k])[0] / max_distance)
```

Explicit scalar extraction avoids implicit conversion of a one-dimensional NumPy array to a scalar.

### 3. Computational bottleneck investigation

K-Means configuration, convergence, nested cluster-interaction loops, and observation-level scoring are candidates for performance investigation. The documented version retains these loops and the original K-Means configuration. No vectorization or measured acceleration is claimed for this version.

## Algorithm Details

For feature $f$, let $p_{fi}$ denote the relative population of cluster $i$, and $d_{fik}$ the absolute distance between cluster centroids normalized by the maximum centroid separation. The original interaction-adjusted cluster score is:

```math
q_{fi}=p_{fi}+\sum_{k\ne i}p_{fk}E^{-d_{fik}}
```

Here $E$ is the effectiveness parameter. For an observation assigned to cluster $c_f(x)$ in each feature, the implementation returns:

```math
S(x)=\sum_{f=1}^{d}\log_{10}(q_{f,c_f(x)})
```

**Lower scores indicate more anomalous observations.** Negate the returned scores when using evaluation tools that expect higher scores for anomalies.

## Installation and Usage

Save the revisited implementation as `m_xbos.py` in your working directory (or repository root).

```bash
pip install numpy pandas scikit-learn
```

```python
import pandas as pd
from m_xbos import mXBOS

X = pd.DataFrame({
    'feature_1': [1, 2, 3, 4, 100],
    'feature_2': [2, 3, 4, 5, 90]
})

model = mXBOS(n_clusters=2, effectiveness=500, max_iter=2)

scores = model.fit_predict(X)
anomaly_scores = -scores

print(anomaly_scores)
```
The score inversion (`anomaly_scores = -scores`) is preserved to follow the conventional outlier detection scoring direction: higher scores indicate more anomalous observations, consistent with PyOD.
The original interface expects a numerical Pandas DataFrame. `fit_predict()` returns scores, not binary labels.

| Parameter | Default | Description |
|---|:---:|---|
| `n_clusters` | 15 | Number of K-Means clusters per feature |
| `effectiveness` | 500 | Distance-based interaction decay parameter |
| `max_iter` | 2 | Maximum K-Means iterations |

## Hyperparameter Optimization and Runtime Analysis

The following grid search evaluates 12 combinations of `n_clusters` and `max_iter`, keeping `effectiveness=500`. It supports selecting a configuration by Average Precision (AP) and investigating the trade-off between detection performance and runtime without modifying the original XBOS scoring mechanism.

| Parameter | Search values |
|---|:---:|
| `n_clusters` | 5, 10, 15, 20 |
| `max_iter` | 1, 5, 10 |
| `effectiveness` | 500 (default) |

### Grid-search example

This example assumes `X` is a numerical Pandas DataFrame containing validation features, `y` contains corresponding binary ground-truth labels (1 = anomaly), and `calculate_topk_metrics`, `K`, and `k_values` are defined in the experimental notebook. Use a dataset with sufficient distinct values per feature for the tested cluster counts; the five-row toy example above is not suitable.

```python
import time
import numpy as np
import pandas as pd
from sklearn.model_selection import ParameterGrid
from m_xbos import mXBOS

mxbos_grid = {
    "n_clusters": [5, 10, 15, 20],
    "max_iter": [1, 5, 10]
}

results_mxbos = []

for params in ParameterGrid(mxbos_grid):
    start = time.perf_counter()
    model = mXBOS(**params)

    # Lower raw scores indicate more anomalous observations.
    raw_scores = np.asarray(model.fit_predict(X)).ravel()
    scores = -raw_scores
    runtime = time.perf_counter() - start

    metrics = calculate_topk_metrics(scores, y, K, k_values)
    results_mxbos.append({
        **params,
        **metrics,
        "Runtime (s)": runtime
    })

results_mxbos_df = pd.DataFrame(results_mxbos)
ranked_results = results_mxbos_df.sort_values("AP", ascending=False)

print("m-XBOS Grid Search Results:")
print(ranked_results.to_string(index=False))

print("Best m-XBOS parameters (by AP):")
print(ranked_results.head(1).to_string(index=False))
```

The metric helper must return a dictionary containing `AP` and any other desired metrics. Runtime covers model construction, fitting, scoring, and score inversion, excluding metric evaluation.

### Usage with selected hyperparameters

```python
best = ranked_results.iloc[0]
model = mXBOS(
    n_clusters=int(best["n_clusters"]),
    max_iter=int(best["max_iter"]),
    effectiveness=500
)
model.fit(X_train)
anomaly_scores = -model.predict(X_test)
```

Here `X_train` and `X_test` are separate numerical DataFrames with matching feature columns. Select hyperparameters using validation labels, not final test labels. For a held-out evaluation with an independently fitted training model, adapt the grid search to fit on training features and predict on validation features rather than fitting and scoring the same validation data.

The current implementation does not explicitly set K-Means `random_state` or `n_init`. Record dependency versions and repeat experiments to assess variability. A best-by-AP configuration is not necessarily the fastest configuration; measured acceleration and numerical equivalence require separate validation.

## Research Motivation

The original XBOS implementation provides a compact proof of concept. However, opportunities exist to investigate and improve:

- K-Means clustering performance.
- Computational bottlenecks in cluster-interaction calculations.
- Observation-level scoring efficiency.
- Numerical robustness and edge-case handling.
- Experimental reproducibility.
- Computational scalability.

## Key Features

- Targeted Pandas and NumPy compatibility improvements.
- Investigation of clustering performance.
- Original cluster-interaction and anomaly scoring preserved.
- Configurable clustering parameters.
- Experimental notebooks for reproducible evaluation (planned).
- Comparative anomaly detection benchmarks.
- Transparent AI-assisted development.

## Experimental Evaluation

Initial comparative experiments use the [Credit Card Fraud Detection dataset (MLG-ULB)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), containing 284,807 transactions, 30 numerical input features and 492 fraud labels (approximately 0.173%). Labels are excluded from model fitting and used for evaluation and supervised hyperparameter selection.

The following approaches are considered for comparative evaluation:

- Original XBOS
- m-XBOS
- HBOS (PyOD)
- HBOS (Kanatoko)
- m-HBOS
- Isolation Forest
- Other established unsupervised outlier detection algorithms

Evaluation metrics include AUROC, Average Precision (AP), TP@K, Precision@K, F1@K, and execution time.


Use identical data, configurations and repeated runs for fair comparisons. Experimental notebooks will be added to the [notebooks](./notebooks/) directory.

## AI-Assisted Programming and Research Transparency

Generative AI was used as a supplementary programming and prototyping tool to investigate implementation issues, identify potential computational bottlenecks and propose minimal code modifications. The workflow includes reviewing available implementations and discussions with original algorithm developers, followed by human review and experimental validation.

See [AI_USAGE.md](./AI_USAGE.md) for model information, access dates, representative prompts and disclosure records. Historical model versions and exact prompts should be recorded where available. The project maintainer retains responsibility for implementation correctness and scientific claims.

## Limitations and Research Status

- The original K-Means configuration has no explicit random seed and uses only two iterations by default.
- Constant features, coincident centroids and missing cluster assignments may cause failures and require additional validation.
- Numerical equivalence, runtime improvements and compatibility across dependency versions have not been comprehensively established.

m-XBOS is an implementation-level revision, not a new outlier detection algorithm. Adaptive clustering, alternative clustering methods such as E-Means, adaptive interaction scoring and hybrid LLM scoring are investigated separately in the proposed AXBOS project.

## References and Acknowledgments

- [Original XBOS implementation — Kanatoko](https://github.com/Kanatoko/XBOS-anomaly-detection/blob/master/xbos.py)
- [Original XBOS introduction (2018, Japanese)](https://www.scutum.jp/information/waf_tech_blog/2018/03/waf-blog-054.html)
- [Original HBOS paper — Goldstein and Dengel (2012)](https://www.goldiges.de/publications/HBOS-KI-2012.pdf)
- [Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

**Original author:** Kanatoko ([profile](https://twitter.com/kinyuka))

**Revisited implementation and maintainer:** [Mehryar Majd](https://sec.hpi.de/en/team/mehryar-majd/)

## License

The supplied original XBOS source header identifies the BSD 3-Clause license. Preserve the original copyright notices, license terms and disclaimer when redistributing modified code. Confirm the full upstream license text before public release.
