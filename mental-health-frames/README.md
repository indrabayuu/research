# Mental Health Frames in Indonesian Tweets

```mermaid
flowchart LR
    raw[("29,068 raw tweets")] -->|random selection| unl[("3,828 tweets<br/>unlabeled")]
    frames["Frames (Pavlova & Berkers, 2020):<br/>Accessibility and Funding · Awareness · Classification ·<br/>Feelings and Problematization · Service · Stigma · Youth<br/>+ Others"] -.-> lab
    unl --> lab["Manual labeling<br/>3,828 tweets labeled"]
    lab --> pre[Data preprocessing]
    lab -->|paraphrase each tweet| gpt[GPT-4] --> aug[Augmented data]

    pre --> topic
    pre --> s1
    pre --> s2
    aug --> s3

    subgraph topic ["Topic detection (paper only)"]
        direction TB
        t1[LDA]
        t2[LSI]
        t3[HDP]
    end
    topic --> kw[Keyword analysis]

    subgraph cls ["Classification"]
        direction TB
        s1["Stage 1<br/>Others vs. non-Others"]
        s2["Stage 2<br/>7 frames"]
        s3["Stage 3<br/>7 frames + augmented data"]
    end
    tech["BoW / TF-IDF / n-grams<br/>FastText / GloVe / BPE<br/>BERT"] -.-> cls
    cls --> eval[Performance evaluation]
```

**Paper:** Automatic Categorization of Mental Health Frame in Indonesian X (Twitter) Text using Classification and Topic Detection Techniques
**Authors:** Rizky Indrabayu, Nico Ardia Effendy, Setio Basuki
**Venue:** Khazanah Informatika, Vol. 10 No. 2, February 2025 · [DOI 10.23917/khif.v10i2.3328](https://doi.org/10.23917/khif.v10i2.3328)

## Overview

Detects the *mental health frame* of Indonesian tweets. Frames: Awareness, Classification, Feelings and Problematization, Accessibility and Funding, Stigma, Service, Youth, plus **Others**.

## Data

- 29,068 tweets collected with the keywords "mental health" and "kesehatan mental"; 3,828 randomly sampled and manually labeled.
- [`data/original.xlsx`](data/original.xlsx): the 3,828 labeled tweets. [`data/augmented.xlsx`](data/augmented.xlsx): 7,028 rows after GPT-4 augmentation.
- Columns: `Datetime`, `Like Counts`, `Tweet`, `Class`, `cleanText`. Account handles (`Username`) were removed.

## Method

| Group | Models |
|---|---|
| Classical | BoW, TF-IDF, 2-/3-grams |
| Non-contextual (BiLSTM) | FastText (id, 300d), BPE (id, 100d), GloVe (Twitter, 200d) |
| Contextual | `indolem/indobert-base-uncased`, `indolem/indobertweet-base-uncased` |

Three experiment stages, one notebook folder each:

| Stage | Task | Notebooks |
|---|---|---|
| 1 | Others vs. non-Others (2 classes) | [`notebooks/1-binary-others`](notebooks/1-binary-others) |
| 2 | 7 frames, original data | [`notebooks/2-seven-class-original`](notebooks/2-seven-class-original) |
| 3 | 7 frames, original + augmented data | [`notebooks/3-seven-class-augmented`](notebooks/3-seven-class-augmented) |

## Key results (best model: IndoBERTweet)

| Stage | Accuracy |
|---|---|
| 1. Others vs. non-Others | 0.81 |
| 2. 7 frames | 0.80 |
| 3. 7 frames, with augmentation | 0.92 |

Full tables for all models are in the paper. Topic detection (LDA, LSI, HDP) is reported in the paper; **its code is not in this repository.**

## Run

Notebooks use TensorFlow (non-contextual) and PyTorch + `transformers` (BERT). Non-contextual notebooks expect pretrained vectors in `embeddings/` (not committed):

- [`cc.id.300.bin`](https://fasttext.cc/docs/en/crawl-vectors.html) (FastText Indonesian)
- [`glove.twitter.27B.200d.txt`](https://nlp.stanford.edu/projects/glove/) (GloVe Twitter)
- BPE vectors are downloaded automatically by `bpemb`.

The original notebooks read intermediate files (`dataset.xlsx`, `clean-2.xlsx`, `dataset(augmented)2.xlsx`) that were not kept. They now point to `data/original.xlsx` and `data/augmented.xlsx`.

## Cite

```bibtex
@article{indrabayu2025mentalhealth,
  author  = {Indrabayu, Rizky and Effendy, Nico Ardia and Basuki, Setio},
  title   = {Automatic Categorization of Mental Health Frame in Indonesian X (Twitter) Text using Classification and Topic Detection Techniques},
  journal = {Khazanah Informatika},
  volume  = {10},
  number  = {2},
  year    = {2025},
  doi     = {10.23917/khif.v10i2.3328}
}
```
