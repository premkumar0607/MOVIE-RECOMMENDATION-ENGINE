![Movie Recommendation Engine](screenshots/banner.svg)

A content-based movie recommender with a Streamlit web app. Pick a movie and get 5 similar titles with their posters.

**IEEE Xplore publication:** [ieeexplore.ieee.org/document/11026156](https://ieeexplore.ieee.org/document/11026156)

---

## Contents

- [Demo](#demo)
- [Overview](#overview)
- [Architecture](#architecture)
- [Dataset](#dataset)
- [Notebook Walkthrough](#notebook-walkthrough)
- [How the Model Works](#how-the-model-works)
- [App Walkthrough](#app-walkthrough)
- [Sample Results](#sample-results)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Troubleshooting](#troubleshooting)
- [Limitations and Future Work](#limitations-and-future-work)
- [License and Copyright](#license-and-copyright)

---

## Demo

![Animated demo of the app](screenshots/demo.gif)

### Screenshot 1: Search for a movie

![Movie search dropdown](screenshots/search.png)

### Screenshot 2: Get recommendations

![Top 5 recommendations with posters](screenshots/recommendations.png)

---

## Overview

After watching a good movie, the next question is what to watch. This project answers it by comparing what movies are about: their story, genres, cast and director.

| Item | Detail |
|---|---|
| Recommendation type | Content-based filtering |
| Movies in the model | 4,806 |
| Vocabulary size | 5,000 words |
| Similarity measure | Cosine similarity |
| Recommendations shown | 5 |
| Interface | Streamlit web app |

### Why content-based filtering?

| Point | Content-based (this project) | Collaborative |
|---|---|---|
| Needs user ratings | No | Yes |
| Based on | Movie attributes | Behaviour of many users |
| Can recommend a new movie | Yes, if it has metadata | Not until users interact with it |
| Main weakness | Suggestions can be too similar | Cold start problem |

---

## Architecture

```mermaid
flowchart TD
    A[tmdb_5000_movies.csv] --> C[Merge on title]
    B[tmdb_5000_credits.csv] --> C
    C --> D[Select columns and clean]
    D --> E[Build tags]
    E --> F[CountVectorizer]
    F --> G[Cosine similarity]
    E --> H[(movies.pkl)]
    G --> I[(similarity.pkl)]
    H --> J[Streamlit app]
    I --> J
    K[TMDb API] --> J
    J --> L[5 movies with posters]
```

---

## Dataset

Source: [TMDb 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

| File | Rows | Columns | Contains |
|---|---|---|---|
| `tmdb_5000_movies.csv` | 4,803 | 20 | Budget, genres, keywords, overview and more |
| `tmdb_5000_credits.csv` | 4,803 | 4 | Movie ID, title, cast and crew |

### Data at each stage

| Stage | Rows | Columns |
|---|---|---|
| After merging on title | 4,809 | 23 |
| After selecting columns | 4,809 | 7 |
| After dropping missing values | 4,806 | 7 |
| Final model table | 4,806 | 3 (`id`, `title`, `tags`) |

The merge gives 6 more rows than the source files because some movies share a title.

### Columns used

| Column | Raw format | After processing | In tags |
|---|---|---|---|
| `id` | Number | Unchanged, used to fetch posters | No |
| `title` | Text | Unchanged | No |
| `overview` | Sentence | List of words | Yes |
| `genres` | JSON-style string | List of genre names | Yes |
| `keywords` | JSON-style string | List of keywords | No |
| `cast` | JSON-style string | Top 3 actor names | Yes |
| `crew` | JSON-style string | Director name | Yes |

---

## Notebook Walkthrough

All data processing is in `Untitled.ipynb`.

### Step 1: Load and merge

```python
movies = pd.read_csv('tmdb_5000_movies.csv')
credits = pd.read_csv('tmdb_5000_credits.csv')
movies = movies.merge(credits, on='title')
```

### Step 2: Select columns and clean

```python
movies = movies[['id','title','overview','genres','keywords','cast','crew']]
movies.dropna(inplace=True)
```

Three movies have no overview, so they are removed.

### Step 3: Convert strings to lists

Genres arrive as text that looks like a list of dictionaries. `ast.literal_eval` turns it into real Python objects.

```python
def convert(obj):
    L = []
    for i in ast.literal_eval(obj):
        L.append(i['name'])
    return L
```

| Function | Applied to | Result |
|---|---|---|
| `convert` | `genres`, `keywords` | All names |
| `convert3` | `cast` | First 3 actors |
| `fetchDirector` | `crew` | The director only |

### Step 4: Remove spaces inside names

```python
movies['cast'] = movies['cast'].apply(lambda x: [i.replace(" ", "") for i in x])
```

| Before | After | Reason |
|---|---|---|
| `Sam Worthington` | `SamWorthington` | Stops it matching other people called Sam |
| `Science Fiction` | `ScienceFiction` | Keeps the genre as one word |

### Step 5: Build the tags

```python
movies['tags'] = movies['overview'] + movies['genres'] + movies['cast'] + movies['crew']
```

The list is then joined into one sentence and converted to lowercase. For Avatar it begins with the overview and ends like this:

```
... action adventure fantasy sciencefiction samworthington zoesaldana sigourneyweaver jamescameron
```

### Step 6: Vectorize

```python
cv = CountVectorizer(max_features=5000, stop_words='english')
vectors = cv.fit_transform(new_df['tags']).toarray()
```

### Step 7: Stemming

```python
ps = PorterStemmer()
ps.stem('playing')   # 'play'
ps.stem('called')    # 'call'
```

The notebook stems the tags after the vectors are already built, so the current recommendations do not use the stemmed text.

### Step 8: Similarity and export

```python
similarity = cosine_similarity(vectors)
pickle.dump(new_df.to_dict(), open('movies.pkl', 'wb'))
pickle.dump(similarity, open('similarity.pkl', 'wb'))
```

| Output file | Contents | Used for |
|---|---|---|
| `movies.pkl` | IDs, titles and tags | Dropdown and poster lookup |
| `similarity.pkl` | 4,806 × 4,806 score matrix (about 185 MB) | Ranking movies |

---

## How the Model Works

### Bag of Words

Each movie becomes a row of word counts. A simplified example:

| Movie | action | space | romance | batman |
|---|---|---|---|---|
| Movie A | 1 | 2 | 0 | 0 |
| Movie B | 1 | 1 | 0 | 0 |
| Movie C | 0 | 0 | 2 | 0 |

The real model has 5,000 word columns.

### Cosine similarity

It measures the angle between two movie vectors:

$$
\text{similarity}(A, B) = \frac{A \cdot B}{\lVert A \rVert \, \lVert B \rVert}
$$

| Score | Meaning |
|---|---|
| 1 | Same word proportions |
| Between 0 and 1 | Some words in common |
| 0 | No words in common |

In the table above, A and B score about 0.95, while A and C score 0.

---

## App Walkthrough

The web app is in `app.py`.

### Functions

| Function | Input | Output | What it does |
|---|---|---|---|
| `fetch_poster(movie_id)` | TMDb movie ID | Image URL | Calls the TMDb API and builds the poster link |
| `recommend(movie)` | Movie title | Names and posters | Finds the 5 most similar movies |

### The recommendation logic

```python
movie_index = movies[movies['title'] == movie].index[0]
distances = similarity[movie_index]
movies_list = sorted(list(enumerate(distances)), reverse=True, key=lambda x: x[1])[1:6]
```

| Line | Purpose |
|---|---|
| 1 | Find the row number of the selected movie |
| 2 | Get its similarity scores against every movie |
| 3 | Sort from highest to lowest and take positions 1 to 5, skipping the first (normally the movie itself) |

### User flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Streamlit app
    participant T as TMDb API
    U->>A: Select a movie
    U->>A: Click Show Recommendation
    A->>A: Rank by similarity
    loop 5 movies
        A->>T: Request movie details
        T-->>A: Poster path
    end
    A-->>U: Show titles and posters
```

---

## Sample Results

Scores come from running the notebook pipeline on the included data.

### The Dark Knight Rises

| Rank | Movie | Score |
|---|---|---|
| 1 | The Dark Knight | 0.378 |
| 2 | Batman Forever | 0.370 |
| 3 | Batman | 0.360 |
| 4 | Batman Begins | 0.331 |
| 5 | Batman | 0.324 |

The two entries called Batman are separate movies with the same title.

### Spectre

| Rank | Movie | Score |
|---|---|---|
| 1 | Quantum of Solace | 0.353 |
| 2 | Never Say Never Again | 0.347 |
| 3 | Thunderball | 0.321 |
| 4 | From Russia with Love | 0.316 |
| 5 | Skyfall | 0.284 |

### More examples

| Selected movie | Top 3 recommendations |
|---|---|
| Avatar | Beowulf, Krull, The Helix... Loaded |
| Titanic | Captain Phillips, The Switch, Romance & Cigarettes |
| The Avengers | Avengers: Age of Ultron, Allegiant, Captain America: Civil War |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Programming language |
| Pandas, NumPy | Data processing |
| ast | Parsing the JSON-style columns |
| scikit-learn | `CountVectorizer` and cosine similarity |
| NLTK | Porter stemming |
| Pickle | Saving the model files |
| Streamlit | Web interface |
| Requests, TMDb API | Movie posters |

---

## Getting Started

### 1. Clone and install

```bash
git clone https://github.com/premkumar0607/MOVIE-RECOMMENDATION-ENGINE.git
cd MOVIE-RECOMMENDATION-ENGINE
pip install streamlit pandas numpy requests scikit-learn nltk notebook
```

### 2. Extract the data

Extract `datasets.zip` into the project folder, next to the notebook.

### 3. Build the model files

```bash
jupyter notebook Untitled.ipynb
```

Run all cells to create `movies.pkl` and `similarity.pkl`.

### 4. Add your TMDb API key

Get a key from [TMDb](https://developer.themoviedb.org/) and set it in `fetch_poster` in `app.py`.

### 5. Run the app

```bash
streamlit run app.py
```

### Project structure

```
MOVIE-RECOMMENDATION-ENGINE/
├── app.py            # Streamlit application
├── Untitled.ipynb    # Data processing and model building
├── datasets.zip      # Movies and credits CSVs
├── screenshots/      # Banner, demo and screenshots
├── LICENSE           # MIT License
└── README.md
```

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError: movies.pkl` | Notebook not run | Run all notebook cells first |
| `FileNotFoundError` for a CSV | Data not extracted | Extract `datasets.zip` |
| `ModuleNotFoundError` | Missing library | Run the `pip install` command |
| `KeyError: 'poster_path'` | Invalid API key or failed request | Check your TMDb key |

---

## Limitations and Future Work

| Current limitation | Planned improvement |
|---|---|
| Stemming runs after vectorization | Stem before vectorizing |
| Keywords are not in the tags | Add them to the tags |
| Word counts ignore meaning | Compare TF-IDF and sentence embeddings |
| A missing poster can cause an error | Show a placeholder image |
| Movies with the same title are not told apart | Select by movie ID |
| No personal preferences | Combine with collaborative filtering |
| Runs locally | Deploy online |

---

## License and Copyright

Copyright © 2025 Prem Kumar R.

The source code is released under the [MIT License](LICENSE). The license does not cover the published paper, the TMDb dataset, or the movie posters, which remain the property of their respective owners.

This product uses the TMDb API but is not endorsed or certified by TMDb.

## Author

**Prem Kumar R**
[GitHub](https://github.com/premkumar0607) · [LinkedIn](https://linkedin.com/in/prem-kumar-2003in) · [Portfolio](https://premkumar0607.github.io/prem-portfolio/)