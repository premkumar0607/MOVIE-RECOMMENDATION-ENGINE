# Movie Recommendation Engine

A content-based movie recommender with a Streamlit web app. Pick a movie and get 5 similar titles with their posters.

## Features

- Searchable dropdown of about 4,800 movies
- Top 5 recommendations for the selected movie
- Posters fetched live from the TMDb API

## How It Works

```
TMDb 5000 CSVs → merge → extract features → build tags → vectorize → cosine similarity → Streamlit app
```

1. **Merge** the movies and credits datasets on title.
2. **Clean** by dropping rows with missing values.
3. **Extract** genres, the top 3 cast members and the director.
4. **Build tags** from the overview, genres, cast and director. Spaces inside names are removed, so `Sam Worthington` becomes `SamWorthington`.
5. **Vectorize** the tags with Bag of Words (`CountVectorizer`, 5,000 features, English stop words removed).
6. **Compare** every pair of movies with cosine similarity.
7. **Recommend** the 5 closest matches.

This is content-based filtering, so it needs no user ratings or watch history.

## Example

| Selected movie | Top recommendations |
|---|---|
| The Dark Knight Rises | The Dark Knight, Batman Forever, Batman, Batman Begins |
| The Avengers | Avengers: Age of Ultron, Allegiant, Captain America: Civil War, Iron Man 3 |

## Tech Stack

| Purpose | Tools |
|---|---|
| Data processing | Pandas, NumPy |
| Machine learning | scikit-learn |
| Text processing | NLTK (PorterStemmer) |
| Web app | Streamlit |
| Posters | TMDb API, Requests |

## Project Structure

```
├── app.py            # Streamlit application
├── Untitled.ipynb    # Data processing and model building
├── datasets.zip      # TMDb 5000 movies and credits CSVs
└── README.md
```

## Getting Started

### 1. Clone and install

```bash
git clone https://github.com/premkumar0607/MOVIE-RECOMMENDATION-ENGINE.git
cd MOVIE-RECOMMENDATION-ENGINE
pip install streamlit pandas numpy requests scikit-learn nltk notebook
```

### 2. Extract the data

Extract `datasets.zip` into the project folder, so that both CSV files sit next to the notebook.

### 3. Build the model files

```bash
jupyter notebook Untitled.ipynb
```

Run all cells. This creates `movies.pkl` and `similarity.pkl`. The similarity file is about 185 MB, which is why it is not stored in the repository.

### 4. Add your TMDb API key

Get a key from [TMDb](https://developer.themoviedb.org/) and set it in the `fetch_poster` function in `app.py`.

### 5. Run the app

```bash
streamlit run app.py
```

## Limitations

- The stemming step runs after vectorization, so it does not affect the current recommendations.
- Keywords are processed but not included in the tags.
- A movie without a poster can cause the app to raise an error.
- Movies that share a title are not told apart.

## Future Improvements

- Apply stemming before vectorization and add keywords to the tags
- Compare TF-IDF and sentence embeddings with Bag of Words
- Move the API key to Streamlit secrets
- Deploy the app online

## Acknowledgements

Data: [TMDb 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata). This product uses the TMDb API but is not endorsed or certified by TMDb.

## Author

**Prem Kumar R**
[GitHub](https://github.com/premkumar0607) · [LinkedIn](https://linkedin.com/in/prem-kumar-2003in) · [Portfolio](https://premkumar0607.github.io/prem-portfolio/)
