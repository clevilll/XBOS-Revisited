# XBOS Revisited — m-XBOS

**<ins>M</ins>odified Cross (X)-Interaction-<ins>B</ins>ased <ins>O</ins>utlier <ins>S</ins>core**: A reproducible and computationally optimized implementation of the original Cross-Interaction-Based Outlier Score (XBOS), investigating clustering performance, vectorized scoring, and reproducible anomaly detection benchmarks.

## What is m-XBOS?

m-XBOS is a revisited and computationally optimized implementation of the original Cross-Interaction-Based Outlier Score (XBOS), introduced by Kanatoko in 2018.

XBOS is a cluster-based algorithm for unsupervised anomaly detection that considers both cluster populations and cross-interactions between clusters.

The fundamental principle is that a small cluster located near a large cluster should be considered less anomalous than an equally small but isolated cluster.

This project aims to improve the computational efficiency, robustness, and reproducibility of the original XBOS proof of concept while preserving its fundamental cross-interaction scoring mechanism.

## Research Motivation

The original XBOS implementation provides a compact proof of concept. However, opportunities exist to investigate and improve:

- K-Means clustering performance.
- Computational bottlenecks in cluster-interaction calculations.
- Observation-level scoring efficiency.
- Numerical robustness and edge-case handling.
- Experimental reproducibility.
- Computational scalability.

## Key Features

- Optimized Python implementation.
- Investigation of clustering performance.
- Vectorized cluster-interaction and anomaly scoring.
- Configurable clustering parameters.
- Reproducible experimental notebooks.
- Comparative anomaly detection benchmarks.
- Transparent AI-assisted development.

## Original XBOS vs. m-XBOS

| Component | Original XBOS | m-XBOS |
|---|:---:|:---:|
| Clustering | K-Means | Optimized K-Means configuration |
| Number of clusters | User-defined | User-defined |
| Cross-interaction | Original formula | Original formula |
| Scoring implementation | Original Python PoC | Vectorized scoring |
| Feature dependency | Independent features | Independent features |
| Reproducibility | Original PoC | Documented benchmarks and validation |
| Contribution | Kanatoko (2018) | Implementation optimization and reproducibility |

## Experimental Evaluation

The initial experiments use the Credit Card Fraud Detection dataset (MLG-ULB).

The following approaches are considered for comparative evaluation:

- Original XBOS
- m-XBOS
- HBOS (PyOD)
- HBOS (Kanatoko)
- m-HBOS
- Isolation Forest
- Other established unsupervised outlier detection algorithms

Evaluation metrics include AUROC, Average Precision (AP), TP@K, Precision@K, F1@K, and execution time.

## AI-Assisted Programming and Research Transparency

This project follows a human-led, AI-assisted software development approach to revisit and optimize the original XBOS implementation.

Generative AI was used as a supplementary programming and prototyping tool to investigate implementation flaws, identify computational bottlenecks in K-Means clustering and anomaly scoring, and propose minimal, targeted code modifications while preserving the original cross-interaction scoring principles.

The development process involved examining the original XBOS implementation, reviewing discussions with the original developer, and conducting comparative experiments.

Detailed information regarding AI tools, LLM versions, access dates, prompts, code modifications, and validation procedures is documented in [AI_USAGE.md](./AI_USAGE.md).

All methodological decisions, implementation validation, and scientific claims remain the responsibility of the project maintainer.

Relevant prompts, LLM model information, generated code modifications, and validation procedures will be documented.

## Relationship to Adaptive XBOS (AXBOS)

m-XBOS serves as a reproducible and optimized baseline for the development of Adaptive XBOS (AXBOS).

AXBOS is a separate research project investigating methodological extensions, including:

- Adaptive feature-specific cluster selection.
- Alternative clustering methods, including E-Means.
- Adaptive cross-interaction scoring.
- Feature-pair dependency analysis.
- Hybrid LLM-based contextual re-scoring.
- Robustness against concept drift.

## References and Acknowledgments

- [Original XBOS implementation — Kanatoko](https://github.com/Kanatoko/XBOS-anomaly-detection)
- [Original XBOS introduction (2018, Japanese)](https://www.scutum.jp/information/waf_tech_blog/2018/03/waf-blog-054.html)
- [Original HBOS paper — Goldstein and Dengel (2012)](https://www.goldiges.de/publications/HBOS-KI-2012.pdf)
- [Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## Maintainer

[Mehryar Majd](https://sec.hpi.de/en/team/mehryar-majd/)

## Research Status

This project focuses on revisiting, optimizing, and reproducing the original XBOS algorithm. Methodological extensions are investigated separately within the AXBOS research project.

## License

Pending verification of upstream licensing requirements.
