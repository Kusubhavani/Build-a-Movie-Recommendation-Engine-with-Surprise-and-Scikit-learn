# 🎬 Movie Recommendation Engine
---

# 📌 Project Overview

This project implements a **production-style Movie Recommendation Engine** using the **MovieLens 100k dataset**.

It demonstrates how modern platforms like **Netflix**, **Amazon Prime**, and **YouTube** deliver personalized recommendations using advanced recommendation system techniques.

The system includes:

- User-Based Collaborative Filtering
- Matrix Factorization using SVD
- Content-Based Filtering
- Cold-Start Recommendation Handling
- Model Evaluation Metrics
- REST API using FastAPI
- Dockerized End-to-End Pipeline

All preprocessing, training, evaluation, and API startup processes are fully automated using Docker.

---

# 🏗️ Project Architecture

```text
Raw Data (MovieLens)
        │
        ▼
Data Preprocessing
        │
        ▼
Recommendation Models
(User-CF | SVD | Content-Based)
        │
        ▼
Evaluation Metrics
        │
        ▼
Saved Outputs + Trained Models
        │
        ▼
FastAPI Recommendation Service
````

---

# 📁 Repository Structure

```text
movie-recommendation-engine/
├── data/
│   ├── raw/
│   │   ├── u.data
│   │   ├── u.item
│   │   └── u.user
│   └── processed_movies.csv
│
├── output/
│   ├── user_based_recommendations.csv
│   ├── svd_recommendations.csv
│   ├── content_based_recommendations.csv
│   ├── cold_start_recommendations.csv
│   ├── evaluation_metrics.json
│   └── models/
│       ├── svd.pkl
│       └── movie_info.pkl
│
├── src/
│   ├── api/
│   ├── core/
│   ├── data/
│   ├── models/
│   ├── evaluation/
│   └── config.py
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

---

# 🚀 Tech Stack

| Technology     | Purpose                       |
| -------------- | ----------------------------- |
| Python 3.10    | Core Programming Language     |
| Pandas & NumPy | Data Processing               |
| Scikit-learn   | Machine Learning Utilities    |
| Surprise       | Collaborative Filtering & SVD |
| FastAPI        | REST API Framework            |
| Uvicorn        | ASGI Server                   |
| Docker         | Containerization              |
| Docker Compose | Service Orchestration         |

---

# 📊 Recommendation Techniques

## 1️⃣ User-Based Collaborative Filtering

Recommends movies based on similarities between users.

### Algorithm Used

* K-Nearest Neighbors (KNN)

---

## 2️⃣ Matrix Factorization (SVD)

Uses latent feature decomposition to learn hidden relationships between users and movies.

### Benefits

* High recommendation accuracy
* Handles sparse matrices efficiently
* Production-grade recommendation approach

---

## 3️⃣ Content-Based Filtering

Recommends movies similar to previously liked movies using movie genres.

### Features Used

* Genres
* TF-IDF Vectorization
* Cosine Similarity

---

# 🧠 Cold Start Strategy

For users with no prior interaction history, the system recommends:

* Movies with the highest average ratings
* Most popular and highly-rated content

This ensures meaningful recommendations for new users.

---

# 📈 Evaluation Metrics

Each recommendation model is evaluated using:

| Metric       | Description                        |
| ------------ | ---------------------------------- |
| RMSE         | Rating prediction accuracy         |
| Precision@10 | Relevance of top recommendations   |
| NDCG@10      | Ranking quality of recommendations |

Evaluation results are automatically saved in:

```text
output/evaluation_metrics.json
```

---

# ⚙️ How to Run the Project

## ✅ Prerequisites

Make sure the following are installed:

* Docker Desktop
* Docker Compose

---

# ▶️ Run Complete Pipeline

```bash
docker-compose up --build
```

This command automatically:

* Processes data
* Trains models
* Evaluates models
* Saves outputs
* Starts FastAPI server

---

# 🌐 API Endpoints

## ✅ Health Check

### Endpoint

```http
GET /health

http://localhost:8000/health
```

### Response

```json
{
  "status": "ok"
}
```

---

# 🎯 Get Recommendations

## Endpoint

```http
GET /recommendations/{user_id}
```

### Example

```bash
http://localhost:8000/recommendations/1
```

### Sample Response

```json
{
  "user_id": 1,
  "recommendations": [
    {
      "movie_id": 513,
      "title": "Third Man, The (1949)",
      "estimated_rating": 4.89
    }
  ]
}
```

---

# 🔄 API Behavior

| Scenario      | Behavior                           |
| ------------- | ---------------------------------- |
| Existing User | Returns SVD recommendations        |
| New User      | Returns cold-start recommendations |
| Response Size | Always 10 recommendations          |
| Status Code   | Always HTTP 200                    |

---

# 📂 Generated Output Files

All files below are generated automatically during execution.

## Processed Data

```text
data/processed_movies.csv
```

---

## Recommendation Outputs

```text
output/user_based_recommendations.csv
output/svd_recommendations.csv
output/content_based_recommendations.csv
output/cold_start_recommendations.csv
```

---

## Evaluation Results

```text
output/evaluation_metrics.json
```

---

## Saved Models

```text
output/models/svd.pkl
output/models/movie_info.pkl
```

---

# ✨ Key Highlights

✅ End-to-End Automated ML Pipeline
✅ Multiple Recommendation Strategies
✅ Production-Style API Design
✅ Dockerized & Reproducible Setup
✅ Cold-Start Handling
✅ Modular Project Structure
✅ Industry-Standard Evaluation Metrics

---

# 📚 Dataset

This project uses the **MovieLens 100k Dataset**.

Dataset Source:

[https://grouplens.org/datasets/movielens/100k/](https://grouplens.org/datasets/movielens/100k/)

---

# 👩‍💻 Author

## Kusu Bhavani

### B.Tech – AI & ML

Movie Recommendation Engine Project

---

# 📄 License

This project is developed for educational and learning purposes.
