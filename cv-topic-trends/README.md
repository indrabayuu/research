# Computer Vision Research Trends

![Architecture](figures/architecture.png)

**Paper:** Detecting Research Evolution and Trends in the Computer Vision Domain using Topic Modeling and Large Language Models
**Authors:** Setio Basuki, Zamah Sari, Rizky Indrabayu, Masatoshi Tsuchiya
**Venue:** Jurnal ELTIKOM, Vol. 10 No. 1, June 2026, pp. 24-36 · [DOI 10.31961/eltikom.v10i1.2098](https://doi.org/10.31961/eltikom.v10i1.2098)

## Overview

Finds how computer vision research topics evolve from 2013 to 2023, using only paper titles and abstracts. Topic modeling produces keywords; an LLM turns them into short readable topic labels.

## Data

[`data/cvf-conferences.csv`](data/cvf-conferences.csv): 21,146 papers (`CVF Conferences`, `Title`, `Abstract`) from CVPR, ICCV and WACV, 2013-2023.

![Distribution](figures/distribution-conferences.png)

## Method

| Step | Notebook / script |
|---|---|
| BERTopic (Cohere embeddings), main model | [`notebooks/bertopic/main-model.ipynb`](notebooks/bertopic/main-model.ipynb) |
| BERTopic + LLM topic representation | [`notebooks/bertopic/`](notebooks/bertopic) (`*-llm-topic-representation`) |
| LDA baseline with coherence scores | [`notebooks/lda/`](notebooks/lda) |
| Gemini 1.5 Pro topic labels from keywords | [`scripts/`](scripts) |

Full per-topic outputs: [`results/bertopic.xlsx`](results/bertopic.xlsx), [`results/lda.xlsx`](results/lda.xlsx). Plots are in [`figures/`](figures/).

## Key findings

- BERTopic beats LDA on coherence for every conference, and on human judgment.
- Trends are easier to read from abstracts than from titles.
- Topics move from traditional image processing, to deep learning (CNNs), to generative models (GANs, transformers).

![Coherence](figures/coherence-title.png)

## Run

Create `.env` from `.env.example` and add your own `COHERE_API_KEY` and `GEMINI_API_KEY`. Never commit this file.

Note: the scripts in `scripts/` were written against an early `google-generativeai` release (Gemini 1.5 Pro, 2024). Current SDK versions use different calls (e.g. `generate_content`), so they are kept as in the original work and may need updating to run today.

## Cite

```bibtex
@article{basuki2026cvtrends,
  author  = {Basuki, Setio and Sari, Zamah and Indrabayu, Rizky and Tsuchiya, Masatoshi},
  title   = {Detecting Research Evolution and Trends in the Computer Vision Domain using Topic Modeling and Large Language Models},
  journal = {Jurnal ELTIKOM},
  volume  = {10},
  number  = {1},
  pages   = {24--36},
  year    = {2026},
  doi     = {10.31961/eltikom.v10i1.2098}
}
```
