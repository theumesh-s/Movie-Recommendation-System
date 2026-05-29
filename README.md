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

### Dataset

This project uses two datasets:

TMDB 1M Movies Dataset – 
Provides movie metadata including titles, genres, keywords, overviews, ratings, vote counts, production companies, release information, and other movie attributes.

Custom Credits Dataset (Top 5K Movies) – 
A manually curated dataset containing cast and director information for approximately 5,000 high-quality movies. Movies were selected using:
   vote_average > 6
   vote_count > 500

The credits dataset was created by fetching cast and director information from the TMDB API and merging it with the primary movie dataset to improve recommendation quality through actor and director similarity.

### Future Improvements

* Mood-based recommendations
* User profile generation
* Hybrid recommendation system
* Semantic embeddings (Sentence Transformers)
* Personalized watch-history recommendations
* Web application deployment
