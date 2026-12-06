# Lecture notebooks

| Notebook | Lecture | Data |
|---|---|---|
| `L1_demo_A_finance.ipynb` | L1 — returns, volatility, drawdown, baselines | AAPL daily, 2015–2024 (Yahoo Finance) |
| `L1_demo_B_vitaldb.ipynb` | L1 — blood pressure, artefacts, hypotension | VitalDB case 66 (+ cases listed in the manifest) |

Each notebook runs unchanged on **Google Colab**, **Kaggle** and **your computer**.
Data come from the first source that works: local cache → this repository (`data/snapshot/`) →
attached Kaggle dataset `ts-course-data` → GitHub snapshot → live download (Yahoo Finance / VitalDB).

* The default (`LIVE = False`) uses the fixed course snapshot, so results match the slides.
* `LIVE = True` downloads fresh data; numbers will differ slightly from the slides.
* On Kaggle without Internet, add the dataset **[ts-course-data](https://www.kaggle.com/datasets/trongnghia7171/ts-course-data)** with *+ Add Input*.

Run locally: `pip install -r requirements.txt`, then `jupyter lab` from the repository root.

Data citation — VitalDB: Lee H.-C. et al., *Scientific Data* 9, 279 (2022); PhysioNet, doi:10.13026/czw8-9p62.
