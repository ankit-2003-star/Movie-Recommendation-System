# 🎬 Hybrid Movie Recommendation System

A movie recommendation system that suggests movies based on user ratings and genres, combining **collaborative filtering** and **content-based filtering** into a single hybrid model.

## Overview

- **Content-based filtering** — TF-IDF over movie genres + cosine similarity, to find movies similar in content to what a user already likes.
- **Collaborative filtering** — matrix factorization (SVD) over the user–item rating matrix, to find rating patterns shared across users.
- **Hybrid scoring** — a tunable weighted blend (`alpha`) of both signals, so the system can lean more on collaborative signal for active users and more on content similarity for new/sparse users (cold start).

## Project Structure

```
movie_recommender_project/
├── data/
│   ├── movies.csv          # movieId, title, genres, year
│   ├── ratings.csv         # userId, movieId, rating
│   └── eda_summary.png     # saved EDA chart
├── models/
│   └── movie_recommender.pkl   # saved TF-IDF vectorizer, similarity matrix, SVD model, predicted ratings
├── Movie_Recommendation_System.ipynb   # main notebook (data → EDA → models → hybrid → save → evaluate → demo)
├── requirements.txt
├── .gitignore
└── README.md
```

## Setup

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Movie_Recommendation_System.ipynb
```

## How it works

1. **Data** — `data/movies.csv` and `data/ratings.csv` are generated automatically on first run (synthetic dataset) if not already present, then reused on subsequent runs. Drop in your own dataset (e.g. MovieLens) with matching column names to use real data instead.
2. **Content-based model** — genres are vectorized with TF-IDF; cosine similarity between movies drives recommendations similar to a user's rated catalog.
3. **Collaborative model** — the user–item rating matrix is factorized with truncated SVD to predict ratings for unseen movies.
4. **Hybrid** — `hybrid_score = alpha * collaborative_score + (1 - alpha) * content_score`.
5. **Model persistence** — the fitted vectorizer, similarity matrix, SVD model, and predicted rating matrix are pickled to `models/movie_recommender.pkl` so recommendations can be served without retraining.
6. **Evaluation** — RMSE (vs. a global-mean baseline) for the collaborative component, and Precision@5 for the hybrid recommendation ranking.

## Usage

Open the notebook and run all cells top to bottom. In the last section, set `USER_ID` and `ALPHA` to get personalized top-N recommendations for any user.

## Next Steps

- Swap in a real ratings dataset (e.g. MovieLens).
- Add richer content features (director, cast, plot keywords).
- Try alternative CF backends (`surprise` SVD/SVD++, neural matrix factorization).
- Wrap `models/movie_recommender.pkl` in a small API/app for live serving.
