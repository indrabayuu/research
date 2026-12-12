# Citation Count Prediction

```mermaid
flowchart LR
    iclr[("ICLR 2017-2020<br/>5,156 papers")] -->|keep accepted only| acc[("1,722 accepted papers")]
    ss[Semantic Scholar API] -->|citations 1 year after publication| tgt["Target: citation count"]
    acc --> tgt

    acc --> cs["Citing sentence features<br/>(20: BERT labels by citation function)"]
    acc --> rs["Regular sentence features<br/>(20: same labels, non-citing text)"]
    acc --> rf["Reference-based features<br/>(24: venue / type counts of references)"]
    cs & rs & rf --> comb["Combination<br/>(64 features)"]

    tgt --> norm["Normalize to scale 1-10"]
    cs & rs & rf & comb --> norm
    norm --> grp["Group by target:<br/>low 1-3 · medium 4-6 · high ≥7"]

    grp --> reg["Regression per group<br/>Feature selection + XGBoost Regressor"]
    grp --> clf["Classification low / medium / high<br/>Feature selection + XGBoost<br/>(oversampling on training data)"]
    reg --> m1["RMSE, MAE"]
    clf --> m2[Accuracy]
```

**Paper:** Predicting Citation Counts with Machine Learning: A Citation Function Approach
**Authors:** Setio Basuki, Reza Fauzan, Zamah Sari, Aulia Arif Wardhana, Rizky Indrabayu, Masatoshi Tsuchiya
**Venue:** 11th International Conference on Advanced Informatics: Concept, Theory and Application (ICAICTA), IEEE, 2024 · [DOI 10.1109/ICAICTA63815.2024.10763344](https://doi.org/10.1109/ICAICTA63815.2024.10763344)

## Overview

Estimates how many citations an accepted ICLR paper will get one year after publication, using *citation functions* (the author's intent when citing: introduce, compare, criticize, use, extend...). Framed as regression, and as classification into low / medium / high citation groups.

## Data

[`data/iclr-citation-features.csv`](data/iclr-citation-features.csv): 1,722 accepted ICLR 2017-2020 papers with Semantic Scholar citation counts (`citation_count`, `citedIn2018`...`citedIn2023`), reference features and citation-function features. The CSV is `latin-1` encoded.

Three predictor groups: **citing sentence**, **regular sentence**, **reference-based**, plus their combination.

## Method

Target and features are scaled to 1-10; papers are grouped as low (1-3), medium (4-6) or high (7+) by the scaled citation count. XGBoost with feature selection (F-test in the regression notebooks, Chi-square in the classification notebooks) and oversampling for classification (the notebooks use SMOTE; the paper describes random duplication of minority instances). 80/20 split, `random_state=123`.

| Notebook | Task |
|---|---|
| `regression` | Citation count regression, all papers |
| `regression-{low,medium,high}-citations` | Regression within each citation group |
| `classification` | Low / medium / high classification |
| `classification-oversampling` | Same, with SMOTE |

Result tables are in [`results/`](results/).

## Key results

- Classification: up to **98.33%** accuracy.
- Regression: RMSE and MAE of **0.3** (citing-sentence predictor, high-count papers).
- The `citing paper dominant` feature is very effective although rare in the data.

## Cite

```bibtex
@inproceedings{basuki2024citation,
  author    = {Basuki, Setio and Fauzan, Reza and Sari, Zamah and Wardhana, Aulia Arif and Indrabayu, Rizky and Tsuchiya, Masatoshi},
  title     = {Predicting Citation Counts with Machine Learning: A Citation Function Approach},
  booktitle = {2024 11th International Conference on Advanced Informatics: Concept, Theory and Application (ICAICTA)},
  year      = {2024},
  doi       = {10.1109/ICAICTA63815.2024.10763344}
}
```
