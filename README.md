# Movie-Recommendation-System

# KabeMovies 🎬

A content-based movie recommendation system built using TF-IDF and cosine similarity.

The recommender analyzes multiple movie features including genres, keywords, overviews, production metadata, cast, directors, ratings, and popularity to generate personalized recommendations. It combines weighted similarity scores from different feature spaces and applies filtering based on runtime and adult content.

### Features

* Content-based movie recommendations
* Multi-feature TF-IDF similarity engine
* Genre, keyword, overview, cast, and director matching
* Production company metadata integration
* Popularity and rating normalization
* Runtime-aware recommendations
* Adult content filtering
* Benchmark-tested on thousands of movies

### Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* TF-IDF Vectorization
* Cosine Similarity

## Dataset

This project combines two datasets:

### 🎬 TMDB 1M Movies Dataset

Link🔗: https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies

Provides movie metadata such as:


* Genres
* Keywords
* Overviews
* Ratings & vote counts
* Production companies
* Release information

### 👥 Custom Credits Dataset (Top 5K Movies)

A custom-built dataset containing cast and director information for high-quality movies.

**Selection Criteria**

* Vote Average > 6
* Vote Count > 500

The credits data was collected using the TMDB API and merged with the main dataset to improve recommendations through actor and director similarity.


### Future Improvements

* Mood-based recommendations
* User profile generation
* Hybrid recommendation system
* Semantic embeddings (Sentence Transformers)
* Personalized watch-history recommendations
* Web application deployment
