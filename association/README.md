# Association Rules – MovieLens Recommender

## Folder structure
```
association/
├── Movielens-Dataset/                  # raw input (ratings, movies, links, tags)
├── Diagrams/                           # EDA figures (stage 1)
├── T&T (Association)/                  # train_basket.csv, test_basket.csv, movies_clean.csv (stage 1 output)
└── notebooks/
    ├── preprocessing_association.ipynb         # stage 1
    ├── Rule extraction.ipynb                   # stage 2
    ├── Recommendation and Evaluation.ipynb     # stage 3
    ├── dm_association.py                       # script export of stage 1
    ├── Rule extraction outputs/
    └── Recommendation and Evaluation outputs/
```

## How to run
Run the notebooks in order (1 → 2 → 3) from `notebooks/`. Stage 3 can also be run on its own because
all of its inputs are included in the ZIP.
Every notebook starts with the same **Project setup** cell, which auto-detects the project folder
(the one containing `Movielens-Dataset/`) – no path editing is needed. On Colab: unzip, then `%cd association/notebooks`.

| Stage | Reads | Writes |
|---|---|---|
| 1 Preprocessing | `Movielens-Dataset/ratings.csv`, `movies.csv` | `T&T (Association)/*`, `Diagrams/*.png` |
| 2 Rule extraction | `T&T (Association)/train_basket.csv` | `Rule extraction outputs/` |
| 3 Recommendation & Evaluation | `T&T (Association)/test_basket.csv`, `train_basket.csv`, `Rule extraction outputs/best_association_rules.csv` | `Recommendation and Evaluation outputs/` |

Requirements: `pandas numpy matplotlib seaborn scikit-learn mlxtend networkx`

## Evaluation outputs (`Recommendation and Evaluation outputs/`)
| File | Content |
|---|---|
| `evaluation_summary.csv` | Mean Precision@10, Recall@10, Hit Rate@10, coverage |
| `recommendation_evaluation.csv` | Metrics per test user |
| `recommendations.csv` | Input / hidden / recommended / correct movies per user |
| `baseline_comparison.csv` / `.png` | Apriori rules vs. popularity baseline |
| `evaluation_metrics.png` | Bar chart of the main metrics |
| `recommendations_distribution.png` | Number of recommendations per user |
| `example_recommendations.png` | Top-10 recommendations for one example user |
| `actual_vs_predicted.png` | Hidden (actual) movies vs. correct predictions |

### Results (114 test users, K = 10, 70 % of each user's likes as input / 30 % hidden)
| Metric | Popularity baseline | Apriori rules |
|---|---|---|
| Precision@10 | 0.158 | 0.218 |
| Recall@10 | 0.127 | 0.206 |
| Hit Rate@10 | 0.640 | 0.833 |

### Reading `actual_vs_predicted.png`
* **Left:** for 15 sample users, the grey bar is the number of movies the user really liked but we hid; the green part is how many of them
  appeared in the top-10 recommendations ("2 of 9" = 2 hits out of 9 hidden movies).
* **Right:** distribution of hits per user over all 114 test users.
* **Title:** overall 248 of 1419 hidden movies recovered (17.5 %); 95 of 114 users got at least one hit.
