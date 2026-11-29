# 🎵 Spotify Top 200 Charts (2020-2021) – Exploratory Data Analysis

An exploratory data analysis (EDA) project in Python that explores Spotify's global weekly Top 200 charts for 2020-2021. The notebook looks at artists, genres, audio features, and how song popularity changes over time.

---

## 📌 Overview

This project answers questions such as:

- Which artists appear most often in the Top 200?
- Which genres dominate the charts?
- How are song popularity scores distributed?
- How do audio features (danceability, energy, valence, tempo, loudness) relate to each other?
- How does average song popularity change over time?

---

## 📂 Dataset

- **Name:** Spotify Top 200 Charts (2020-2021)
- **Source:** [Kaggle](https://www.kaggle.com/datasets/sashankpillai/spotify-top-200-charts-20202021) (by Sashank Pillai)
- **File:** `spotify_dataset.csv`
- **Size:** 1,556 rows × 23 columns
- **Unique artists:** 716
- **Missing values:** none in the loaded data

### Columns

| Category | Columns |
|---|---|
| Chart info | Index, Highest Charting Position, Number of Times Charted, Week of Highest Charting, Weeks Charted |
| Song info | Song Name, Song ID, Genre, Release Date, Streams |
| Artist info | Artist, Artist Followers |
| Audio features | Popularity, Danceability, Energy, Loudness, Speechiness, Acousticness, Liveness, Tempo, Duration (ms), Valence, Chord |

---

## 🛠️ Tech Stack

- **Python 3**
- **pandas**: data loading and cleaning
- **NumPy**: numerical operations
- **Matplotlib** and **Seaborn**: visualizations
- **collections.Counter** and **ast**: parsing and counting genres
- **Google Colab / Jupyter Notebook**

---

## 🔍 Analysis Steps

1. **Data loading:** read the CSV with `latin-1` encoding.
2. **Data inspection:** `head()`, `info()`, `columns`, and a missing-values check with `isnull().sum()`.
3. **Artist analysis:** count unique artists and find the top 10 most frequent artists (bar chart).
4. **Popularity distribution:** histogram with KDE of popularity scores.
5. **Genre analysis:** the `Genre` column stores lists as strings, so they are parsed with `ast.literal_eval`, flattened, and counted to find the top 10 genres.
6. **Audio feature correlation:** heatmap for Danceability, Energy, Valence, Tempo, and Loudness.
7. **Trend over time:** line plot of average popularity by week of highest charting.
8. **Energy vs Loudness:** scatter plot colored by the top 5 genres.

---

## 📊 Key Findings

**Top 10 artists by number of chart appearances:**

| Rank | Artist | Appearances |
|---|---|---|
| 1 | Taylor Swift | 52 |
| 2 | Justin Bieber | 32 |
| 3 | Lil Uzi Vert | 32 |
| 4 | Juice WRLD | 30 |
| 5 | Pop Smoke | 29 |
| 6 | BTS | 29 |
| 7 | Bad Bunny | 28 |
| 8 | Eminem | 22 |
| 9 | The Weeknd | 21 |
| 10 | Ariana Grande | 20 |

**Other notes:**

- The dataset has no country information, so country-level analysis is not possible.
- Popularity scores are not evenly spread. They cluster in the higher ranges.
- Average popularity changes from week to week, as the trend line shows.

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/aryanhussain25/<repo-name>.git
   cd <repo-name>
   ```

2. **Install the requirements**
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. **Add the dataset**

   Download `spotify_dataset.csv` from the Kaggle link above and place it in the project folder.

4. **Open the notebook**
   ```bash
   jupyter notebook Spotify.ipynb
   ```
   You can also upload `Spotify.ipynb` to [Google Colab](https://colab.research.google.com/) and run all cells.

> **Note:** If special characters in artist names look broken (for example `MÃ¥neskin` instead of `Måneskin`), change the encoding in `pd.read_csv()` from `latin-1` to `utf-8` or `cp1252`.

---

## 📁 Project Structure

```
├── Spotify.ipynb          # Main analysis notebook
├── spotify_dataset.csv    # Dataset (download from Kaggle)
└── README.md              # Project documentation
```

---

## 🔮 Future Improvements

- Add statistical tests and deeper correlation analysis across all audio features
- Build a model to predict song popularity or chart success
- Compare genres by average streams and popularity
- Make interactive charts with Plotly

---

## 👤 Author

**Aryan Hussain**
GitHub: [@aryanhussain25](https://github.com/aryanhussain25)

---

## 📜 License

This project is for educational purposes. The dataset belongs to its original author on Kaggle.
