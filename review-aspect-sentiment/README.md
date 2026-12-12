# Review Aspect Sentiment

```mermaid
flowchart LR
    p[("5,156 papers<br/>ICLR 2017-2020")] --> f["Citation functions and<br/>predictors extraction"]
    r[("5,156 peer review results<br/>(text and sentiment)")] --> a["Aspect sentiment extraction<br/>from review text"]
    f --> d[("Final dataset for predicting<br/>review aspect sentiment")]
    a --> d
    d --> train[("Training data")]
    d --> test[("Testing data")]

    subgraph xgb ["XGBoost settings"]
        direction TB
        m1["1. Original data + Chi-square"]
        m2["2. + Oversampling"]
        m3["3. + Hyperparameter tuning"]
    end

    train --> ml[ML algorithm] --> model[ML model]
    xgb -.-> ml
    test --> model
    model --> ev["Performance evaluation<br/>Accuracy and top-feature analysis"]
```

**Paper:** Predicting the Sentiment of Review Aspects in the Peer Review Text using Machine Learning
**Authors:** Setio Basuki, Zamah Sari, Masatoshi Tsuchiya, Rizky Indrabayu
**Venue:** Kinetik, Vol. 9 No. 4, November 2024, pp. 409-420 · [DOI 10.22219/kinetik.v9i4.2042](https://doi.org/10.22219/kinetik.v9i4.2042)

## Overview

Predicts whether a reviewer's sentiment on a review aspect (motivation, originality, clarity, soundness, substance, replicability, meaningful comparison) is positive or negative, using citation-function features of the paper.

## Data

One CSV per aspect in [`data/`](data/), built from the ICLR 2017-2020 paper and review dataset (5,156 papers; Yuan et al., 2022, as cited in the paper). Each paper has one to three reviews per aspect, so only papers with consistent sentiment are kept (see the first notebook cells). Columns: target aspect, reference features (`num_ref`, venue counts), and `atr0`-`atr39` citation-function features.

Predictors: **citing sentence** (`atr0-19`), **regular sentence** (`atr20-39`), **reference-based**, and their **combination**.

## Method

XGBoost classifier, Chi-square feature selection, 80/20 split. Each aspect has three notebooks, one per setting:

| Folder | Setting |
|---|---|
| [`notebooks/1-original`](notebooks/1-original) | Original data + feature selection |
| [`notebooks/2-oversampling`](notebooks/2-oversampling) | Random oversampling + feature selection |
| [`notebooks/3-hyperparameter-tuning`](notebooks/3-hyperparameter-tuning) | Oversampling + feature selection + tuned XGBoost (per-aspect hyperparameters) |

Notebook files are named after the aspect, e.g. `clarity.ipynb`.

## Key results (accuracy, best setting)

| Aspect | Accuracy |
|---|---|
| Replicability | 97.74% |
| Motivation | 94.03% |
| Meaningful comparison | 93.93% |
| Originality | 85.21% |
| Substance | 79.94% |
| Clarity | 61.22% |
| Soundness | 61.11% |

The combination predictor is best for 5 aspects; the other 2 are best with the regular-sentence or reference-based predictor (see paper).

## Cite

```bibtex
@article{basuki2024reviewaspect,
  author  = {Basuki, Setio and Sari, Zamah and Tsuchiya, Masatoshi and Indrabayu, Rizky},
  title   = {Predicting the Sentiment of Review Aspects in the Peer Review Text using Machine Learning},
  journal = {Kinetik},
  volume  = {9},
  number  = {4},
  pages   = {409--420},
  year    = {2024},
  doi     = {10.22219/kinetik.v9i4.2042}
}
```
