# Research

Code, data and results for my published research, one folder per paper.

| Folder | Paper | Venue | Topic |
|---|---|---|---|
| [`mental-health-frames`](mental-health-frames/) | Automatic Categorization of Mental Health Frame in Indonesian X (Twitter) Text using Classification and Topic Detection Techniques | Khazanah Informatika, 2025 | Tweet classification (IndoBERT, embeddings) |
| [`citation-count`](citation-count/) | Predicting Citation Counts with Machine Learning: A Citation Function Approach | IEEE ICAICTA, 2024 | Citation count regression/classification (XGBoost) |
| [`review-aspect-sentiment`](review-aspect-sentiment/) | Predicting the Sentiment of Review Aspects in the Peer Review Text using Machine Learning | Kinetik, 2024 | Peer-review aspect sentiment (XGBoost) |
| [`cv-topic-trends`](cv-topic-trends/) | Detecting Research Evolution and Trends in the Computer Vision Domain using Topic Modeling and Large Language Models | Jurnal ELTIKOM, 2026 | Topic modeling (BERTopic, LDA) + LLM labels |

## Layout

Every research folder follows the same shape:

```
<slug>/
├── README.md        overview, data, method, results, how to run, citation
├── data/
├── notebooks/       numbered in the order they were run
├── results/         result tables
└── figures/         (if any)
```

## License

[CC BY-NC 4.0](LICENSE). Third-party datasets (ICLR reviews, CVF papers, tweets) keep their original terms.
