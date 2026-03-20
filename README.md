# Machine Learning Methods — Laboratory Course

A collection of **Jupyter notebooks** covering **tabular analytics**, **time-series forecasting**, **NLP preprocessing**, **classic text representations**, **embedding visualization**, and **neural text classification**. Each lab is self-contained and includes code, methodology notes, and outputs.

---

## Repository structure

```
├── lab1/          # Pandas — baby names (US SSA)
├── lab2/          # Wine reviews — EDA & regression
├── lab3/          # Electricity load forecasting (Germany, OPSD)
├── lab4/          # Russian text — normalization & word clouds
├── lab5/          # Bag-of-words & manual TF–IDF
├── lab6/          # Word2Vec + t-SNE (Kinopoisk sentiment corpora)
├── lab7/          # Fake vs. real news — GloVe + Keras
└── README.md
```

---

## Labs overview

| Lab | Focus | Key libraries |
|-----|--------|----------------|
| **1** | Data wrangling with **Pandas**; naming trends | `pandas`, `numpy` |
| **2** | **EDA** and **regression** on wine ratings | `pandas`, `sklearn`, visualization |
| **3** | **Time series** — German daily consumption / renewables; forecast comparison | `pandas`, `sklearn` |
| **4** | **Russian NLP**: lemmatization, stop words, **WordCloud** (masked shapes) | `pymorphy3`, `wordcloud`, `nltk` |
| **5** | **BoW**, lemma vocabularies, **TF–IDF** computed manually | `pymorphy3`, `nltk` |
| **6** | **Word2Vec** trained per sentiment; **t-SNE** 2D plots; POS labels (`pymorphy3`) | `gensim`, `sklearn`, `pymorphy3` |
| **7** | **Binary text classification**; GloVe-style embeddings + **TensorFlow/Keras** | `tensorflow`, `gensim`, `sklearn` |

---

## Requirements

- **Python** 3.10+ recommended  
- **Jupyter** (Notebook or VS Code / Cursor)  

Install dependencies **per notebook** — most begin with a `%pip install ...` cell listing the packages needed for that assignment. Typical stack across labs:

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `nltk`, `pymorphy3`, `gensim`, `wordcloud`, `tensorflow`, `razdel`, `gdown` (where used for cloud downloads).

---

## Data

Bundled or referenced **inside each notebook**:

| Location | Description |
|----------|-------------|
| `lab1/baby_names.csv` | U.S. baby names (SSA-style extract) |
| `lab2/winemag-data-130k-v2.xls` | Wine reviews dataset |
| `lab3` | OPSD Germany daily CSV (URL in notebook) |
| `lab7/news_lab7_data/` | `fake.csv` / `true.csv` news corpus; small `glove_vectors.txt` sample |
| **Lab 6** | [Kinopoisk reviews (Kaggle)](https://www.kaggle.com/datasets/mikhailklemin/kinopoisks-movies-reviews/data) — download and unzip; folder must contain `neg/`, `neu/`, `pos/` with `.txt` reviews. Set `DATA_ROOT` in `lab6/mmllab6.ipynb`. |

Some files are **large** (>50 MB). Cloning may take time; consider [Git LFS](https://git-lfs.github.com/) or storing heavy assets separately if you need a lighter fork.

---

## How to run

1. Clone the repository and open it in your editor.  
2. Create a **virtual environment** (recommended):  
   `python -m venv .venv` then activate it.  
3. Open a lab notebook and run cells **from top to bottom**, starting with any install cell.  
4. For Lab 6, place the Kaggle dataset on disk and update **`DATA_ROOT`**.

---

## Conventions

- **Random seeds** are set where reproducibility matters (e.g. `numpy`, `tensorflow`, Word2Vec).  
- **Russian text** labs use **pymorphy3** lemmatization and **NLTK** Russian stop words unless noted otherwise.

---

## License & attribution

Course / educational material. Dataset licenses belong to their respective sources (Kaggle, OPSD, etc.). If you reuse this work, please cite the original data providers and keep author attribution where required by those datasets.

---

## Author

Maintained by **carlbredly** — *Machine Learning Methods* lab sequence.
