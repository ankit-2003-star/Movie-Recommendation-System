# 🎬 Hybrid Movie Recommendation System

A movie recommendation system built using a hybrid approach that combines collaborative filtering and content-based filtering to generate personalized movie recommendations.

---

## Features

- Hybrid recommendation model
- Content-based filtering using TF-IDF and cosine similarity
- Collaborative filtering using SVD
- Personalized movie recommendations
- Model saving for reuse

---

## Project Structure

```text
movie_recommender_project/
├── data/
├── models/
├── Movie_Recommendation_System.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Installation

```bash
git clone <repository-url>
cd <repository-folder>

python -m venv venv
```

Activate the virtual environment.

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Run

```bash
jupyter notebook Movie_Recommendation_System.ipynb
```

Run all cells from top to bottom.

---

## Workflow

1. Load movie and ratings data.
2. Build the content-based model.
3. Train the collaborative filtering model.
4. Combine both models using hybrid scoring.
5. Save the trained model.
6. Generate personalized recommendations.

---

## Future Improvements

- Use a larger dataset such as MovieLens.
- Include additional movie features.
- Experiment with different recommendation algorithms.
- Deploy the model as a web application.

---

## License

This project is intended for educational purposes.
