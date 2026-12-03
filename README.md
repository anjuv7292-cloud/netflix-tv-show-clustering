# Grouping Netflix TV Shows with Clustering

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anjuv7292-cloud/netflix-tv-show-clustering/blob/main/netflix_tv_show_clustering.ipynb)

Unsupervised machine learning on a public streaming catalogue: can ~2,400 TV shows be sorted into natural groups using only numbers, with no genre labels?

**Tools:** Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib
**Methods:** K-Means, hierarchical clustering (Ward linkage), elbow method, dendrogram

## Project goal

1. Find out whether TV shows fall into a few natural groups.
2. Choose how many groups make sense and name each one from its numbers.
3. Compare two methods (K-Means vs hierarchical) to see which groups are solid and which are fuzzy.

## Data

[Netflix Movies and TV Shows dataset (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows). It is a snapshot of what was available, not what people watched. The CSV is not included in this repo: download it and place it next to the notebook as `netflix_titles.csv`.

2,410 TV shows, 2,408 after dropping shows with no age rating.

**Features used (5):** number of seasons, release year, age level (0 = kids to 3 = adults), number of genres, number of countries. Genre tags were never used to build the groups.

## Method

1. **Prepare:** cleaned and built the five features, then scaled them with `StandardScaler`. Without scaling, release year (large numbers) dominates the distance and the other columns barely count.
2. **K-Means:** used the elbow method (inertia for k = 1 to 8). The curve has no sharp corner, so I chose **k = 4**, where the next group adds clearly less.
3. **Hierarchical clustering:** built a Ward tree on a 40-show sample (dendrogram below), then ran Ward clustering on all shows.
4. **Compare:** cross-tabulated K-Means groups against Ward groups.
5. **Check the effect of one feature:** re-ran K-Means without `n_countries`.

![Dendrogram](dendrogram.png)

## Results (k = 4)

| Group | Name | Shows | Avg seasons | Avg release year | Avg age level | Avg genres | Avg countries | "Kids' TV" tag |
|---|---|---|---|---|---|---|---|---|
| 0 | ADD YOUR NAME | 1,586 | 1.4 | 2017.0 | 2.5 | 2.6 | 1.1 | 0.9% |
| 1 | ADD YOUR NAME | 596 | 1.7 | 2016.0 | 0.5 | 1.6 | 1.1 | 58.9% |
| 2 | Long-running shows | 160 | 6.3 | 2010.4 | 2.1 | 2.2 | 1.1 | 8.8% |
| 3 | ADD YOUR NAME | 66 | 2.0 | 2013.9 | 1.2 | 2.0 | 3.5 | 51.5% |

**Key findings**
- Group 3 (the multi-country shows) is the most solid: 65 of its 66 shows land in the same Ward group.
- Group 2 (long-running shows) is also solid: 139 of 160 match.
- The biggest group is fuzzy: 454 of the 1,586 shows in K-Means group 0 are placed in a different Ward group.
- Removing `n_countries` changed the group sizes only slightly (1,594 / 593 / 162 / 59 vs 1,586 / 596 / 160 / 66).
- The groups are a rough guide, not true categories, and they cannot say anything about what viewers watched or liked.

## How to run

1. Download `netflix_titles.csv` from the Kaggle link above.
2. Open `netflix_tv_show_clustering.ipynb` in Google Colab (or Jupyter) and upload the CSV.
3. Run all cells top to bottom.

```bash
pip install -r requirements.txt
```

## Repository structure

```
├── README.md
├── netflix_tv_show_clustering.ipynb
├── requirements.txt
└── dendrogram.png
```

## Author

**Anju V** | PharmD | AI/ML certification (IIT Patna Vishlesan I-Hub Foundation, with Masai School) | Moving into healthcare data science
[GitHub](https://github.com/anjuv7292-cloud) · [LinkedIn](https://www.linkedin.com/) into healthcare data science
