# Country Investment Preparedness: A Cluster Analysis

Grouping 122 countries by their investment climate using hierarchical clustering and K-means, then turning the clusters into investment profiles and a recommendation.

**Tools:** Python, pandas, scikit-learn, SciPy, matplotlib, seaborn

## The question

Which countries offer a *similar* environment for foreign investment, and which group gives the best balance of institutional safety and economic growth?

## Approach

1. **Exploration:** distributions, outliers, missing data and correlations across 14 variables.
2. **Feature selection:** one variable for each part of the investment climate:

   | Dimension | Variable |
   |---|---|
   | Institutional integrity | `Corruption_Index` |
   | Legal and property rights | `Legal_Risk` |
   | Peace and security | `Peace_Index` |
   | Economic growth | `GDP_Growth` |
   | Political environment | `V_Dem_Regime` (ordinal-encoded 0–3) |

   All five are standardized to z-scores. Population, geography and history are left out of the model and used afterwards to stress-test the clusters.
3. **Hierarchical clustering:** Euclidean distances, with Ward, average and centroid linkage compared. Ward at k = 6 gives the most balanced and interpretable groups.
4. **K-means:** k = 6, checked against an elbow chart.
5. **Comparison:** cross-tabs and the Adjusted Rand Index between methods.
6. **Recommendation:** investment profiles, then a check of the recommendation against variables the model never saw.

## Key findings

**Six investment profiles (K-means):**

| Profile | Countries | Example members | Avg GDP growth |
|---|---|---|---|
| Mature Liberal Democracies | 23 | Canada, Germany, Japan, Nordics | 2.1% |
| Solid-Institution Steady Growers | 24 | Poland, Spain, Malaysia, Botswana, UAE | 2.9% |
| High-Growth Autocracies | 34 | China, India, Vietnam, Indonesia | 4.6% |
| Slow-Growth Electoral Democracies | 26 | Brazil, Mexico, Argentina, Peru | 1.5% |
| Conflict-Exposed Fragile States | 12 | Russia, Ukraine, Turkey, Nigeria | 0.9% |
| Crisis Economies | 3 | Venezuela, Yemen, Chad | −11.4% |

![K-means cluster profiles](images/kmeans_profiles.png)

- **There's a trade-off between stability and growth.** The strongest-institution countries grow the slowest, and the fastest growers have weaker legal protection and are mostly autocracies.
- **The two methods mostly agree.** Ward and K-means find the same broad structure (ARI = 0.53, far above average linkage at 0.40 and centroid at 0.29). They disagree mainly on borderline countries such as the US, France and the UAE.
- **They split the middle differently.** Ward separates mid-tier countries by **political regime**, while K-means separates them by **growth rate**.
- **Recommendation:** *Solid-Institution Steady Growers* offer the best balance of solid institutions, good security and above-average growth. *High-Growth Autocracies* suit investors who want maximum growth and can manage political and legal risk.
- **Caveat:** although geography was left out of the model, the clusters still follow regions closely. A single year of GDP growth and the strong correlation between corruption and legal risk (r = 0.92) also limit the model, so it's a first screen, not a substitute for country-level due diligence.

<details>
<summary>More charts</summary>

**Ward dendrogram, cut at 6 clusters**

![Ward dendrogram](images/ward_dendrogram.png)

**Elbow chart for K-means**

![Elbow chart](images/elbow_chart.png)

</details>


## How to run

```bash
git clone https://github.com/nadeer4/country-investment-clustering.git
cd country-investment-clustering
pip install -r requirements.txt
jupyter notebook country_investment_clustering.ipynb
```

## Repository structure

```
├── country_investment_clustering.ipynb   # Full analysis: exploration → clustering → profiles → recommendation
├── data/countryriskdata.csv              # 122 countries × 14 variables
├── images/                               # Figures used in this README
└── requirements.txt
```

## Data

`data/countryriskdata.csv`: 122 countries × 14 variables.

| Column | Description |
|---|---|
| `Abbrev`, `Country` | ISO code and country name |
| `Corruption_Index` | Perceived corruption score, 0–100 (higher = cleaner) |
| `Peace_Index` | Peace/security score (lower = more peaceful) |
| `Legal_Risk` | Legal and property-rights score (higher = stronger protection) |
| `GDP_Growth` | Annual real GDP growth (%) |
| `Total_Population` | Population |
| `Continent`, `UN_Subregion` | Geographic region |
| `Landlocked` | Yes / No |
| `Independence_Year`, `Independence_Era` | Year and era of independence (blank year for countries with no single modern independence date) |
| `Government_Form` | Constitutional form of government |
| `V_Dem_Regime` | V-Dem regime type: Closed Autocracy, Electoral Autocracy, Electoral Democracy, Liberal Democracy |

