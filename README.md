# 🎬 Movie Recommendation Engine 🍿

![Movie Recommendation Engine](screenshots/banner.svg)

🎯 A content-based movie recommender with a Streamlit web app. Pick a movie and get 5 similar titles with their posters.

📄 **IEEE Xplore publication:** [ieeexplore.ieee.org/document/11026156](https://ieeexplore.ieee.org/document/11026156)

---

## 📌 Contents

| # | Section | What you will learn |
|---|---|---|
| 1 | 🎥 [Demo](#-demo) | See the app in action |
| 2 | 🐣 [Explain Like I am New](#-explain-like-i-am-new) | The idea in plain English |
| 3 | 📚 [Words You Should Know](#-words-you-should-know) | Simple meanings of technical terms |
| 4 | 📖 [Overview](#-overview) | What the project does |
| 5 | 🧭 [Architecture](#-architecture) | How the parts connect |
| 6 | 📊 [Dataset](#-dataset) | What data is used |
| 7 | 📓 [Notebook Walkthrough](#-notebook-walkthrough) | How the data is prepared |
| 8 | 🧮 [How the Model Works](#-how-the-model-works) | The math, made simple |
| 9 | 💻 [App Walkthrough](#-app-walkthrough) | What happens in app.py |
| 10 | 🏆 [Sample Results](#-sample-results) | Real recommendations |
| 11 | 🧰 [Tech Stack](#-tech-stack) | Tools used |
| 12 | 🚀 [Getting Started](#-getting-started) | Run it on your computer |
| 13 | 🔧 [Troubleshooting](#-troubleshooting) | Fix common errors |
| 14 | ❓ [Frequently Asked Questions](#-frequently-asked-questions) | Quick answers |
| 15 | 🚧 [Limitations and Future Work](#-limitations-and-future-work) | What can be better |
| 16 | 📜 [License and Copyright](#-license-and-copyright) | Usage rights |
| 17 | 👤 [Author](#-author) | Who built it |

---

## 🎥 Demo

![Animated demo of the app](screenshots/demo.gif)

### 🔍 Screenshot 1: Search for a movie

![Movie search dropdown](screenshots/search.png)

### 🍿 Screenshot 2: Get recommendations

![Top 5 recommendations with posters](screenshots/recommendations.png)

---

## 🐣 Explain Like I am New

Imagine you tell a friend: *"I loved The Dark Knight Rises. What should I watch next?"* 🤔

A good friend thinks about:

- 📝 What the story is about
- 🎭 What type of movie it is
- 🌟 Who acted in it
- 🎬 Who directed it

Then your friend suggests movies that share those things. This project does the same with a computer. 💡

### 🪜 The idea in 4 steps

| Step | Emoji | What happens | Real-life comparison |
|---|---|---|---|
| 1 | 📥 | Collect movie information | Gathering DVD covers |
| 2 | 🏷️ | Write keywords for each movie | Sticking a label on each cover |
| 3 | 🔢 | Turn words into numbers | Counting words on each label |
| 4 | 🤝 | Find the closest numbers | Putting similar labels side by side |

### 🙋 One small example

| Movie | Its label (tags) |
|---|---|
| 🦇 Movie A | hero city crime night |
| 🦸 Movie B | hero city crime team |
| 💕 Movie C | love wedding family |

Movie A and Movie B share three words: `hero`, `city` and `crime`. Movie C shares none. So if you like A, the system suggests B. ✅

---

## 📚 Words You Should Know

| Word | Simple meaning |
|---|---|
| 🐍 Python | The programming language used here |
| 📓 Notebook (`.ipynb`) | A file where code runs one block at a time |
| 📄 CSV | A table saved as a text file |
| 🐼 DataFrame | A table inside Python |
| 🧹 Preprocessing | Cleaning data before using it |
| 🏷️ Tags | All the important words about one movie |
| 🔢 Vector | A list of numbers |
| 👜 Bag of Words | Counting how often each word appears |
| 📐 Cosine similarity | A score for how alike two lists of numbers are |
| 🌱 Stemming | Cutting a word to its root, such as `playing` to `play` |
| 🛑 Stop words | Very common words such as `the` and `is` |
| 🥒 Pickle | A way to save Python objects to a file |
| 🔑 API key | A private password for using an online service |
| 🌐 Streamlit | A tool that turns Python code into a web page |

---

## 📖 Overview

After watching a good movie, the next question is what to watch. This project answers it by comparing what movies are about: their story, genres, cast and director.

| Item | Detail |
|---|---|
| Recommendation type | Content-based filtering |
| Movies in the model | 4,806 |
| Vocabulary size | 5,000 words |
| Similarity measure | Cosine similarity |
| Recommendations shown | 5 |
| Interface | Streamlit web app |

### 🤷 Why content-based filtering?

| Point | Content-based (this project) | Collaborative |
|---|---|---|
| Needs user ratings | No | Yes |
| Based on | Movie attributes | Behaviour of many users |
| Can recommend a new movie | Yes, if it has metadata | Not until users interact with it |
| Main weakness | Suggestions can be too similar | Cold start problem |

---

## 🧭 Architecture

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

## 📊 Dataset

Source: [TMDb 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

| File | Rows | Columns | Contains |
|---|---|---|---|
| `tmdb_5000_movies.csv` | 4,803 | 20 | Budget, genres, keywords, overview and more |
| `tmdb_5000_credits.csv` | 4,803 | 4 | Movie ID, title, cast and crew |

### 📉 Data at each stage

| Stage | Rows | Columns |
|---|---|---|
| After merging on title | 4,809 | 23 |
| After selecting columns | 4,809 | 7 |
| After dropping missing values | 4,806 | 7 |
| Final model table | 4,806 | 3 (`id`, `title`, `tags`) |

The merge gives 6 more rows than the source files because some movies share a title.

### 🧱 Columns used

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

## 📓 Notebook Walkthrough

All data processing is in `Untitled.ipynb`.

### 📥 Step 1: Load and merge

> 🐣 **In simple words:** Read the two tables and join them into one, like matching two lists by movie name.

```python
movies = pd.read_csv('tmdb_5000_movies.csv')
credits = pd.read_csv('tmdb_5000_credits.csv')
movies = movies.merge(credits, on='title')
```

### 🧹 Step 2: Select columns and clean

> 🐣 **In simple words:** Keep only what is useful and throw away incomplete rows.

```python
movies = movies[['id','title','overview','genres','keywords','cast','crew']]
movies.dropna(inplace=True)
```

Three movies have no overview, so they are removed.

### 🔄 Step 3: Convert strings to lists

> 🐣 **In simple words:** The computer first sees plain text. We turn it into a list it can read.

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

### ✂ Step 4: Remove spaces inside names

> 🐣 **In simple words:** Glue first and last names together so each person counts as one word.

```python
movies['cast'] = movies['cast'].apply(lambda x: [i.replace(" ", "") for i in x])
```

| Before | After | Reason |
|---|---|---|
| `Sam Worthington` | `SamWorthington` | Stops it matching other people called Sam |
| `Science Fiction` | `ScienceFiction` | Keeps the genre as one word |

### 🏷️ Step 5: Build the tags

> 🐣 **In simple words:** Put all the useful words about a movie in one place.

```python
movies['tags'] = movies['overview'] + movies['genres'] + movies['cast'] + movies['crew']
```

The list is then joined into one sentence and converted to lowercase. For Avatar it begins with the overview and ends like this:

```
... action adventure fantasy sciencefiction samworthington zoesaldana sigourneyweaver jamescameron
```

### 🔢 Step 6: Vectorize

> 🐣 **In simple words:** Computers compare numbers, not sentences, so we count words.

```python
cv = CountVectorizer(max_features=5000, stop_words='english')
vectors = cv.fit_transform(new_df['tags']).toarray()
```

### 🌱 Step 7: Stemming

> 🐣 **In simple words:** Treat words like `play`, `played` and `playing` as the same word.

```python
ps = PorterStemmer()
ps.stem('playing')   # 'play'
ps.stem('called')    # 'call'
```

The notebook stems the tags after the vectors are already built, so the current recommendations do not use the stemmed text.

### 💾 Step 8: Similarity and export

> 🐣 **In simple words:** Score every pair of movies and save the answers, so the app does not recalculate them.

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

## 🧮 How the Model Works

### 👜 Bag of Words

Each movie becomes a row of word counts. A simplified example:

| Movie | action | space | romance | batman |
|---|---|---|---|---|
| Movie A | 1 | 2 | 0 | 0 |
| Movie B | 1 | 1 | 0 | 0 |
| Movie C | 0 | 0 | 2 | 0 |

The real model has 5,000 word columns.

### 📐 Cosine similarity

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

### ✏️ Worked example, step by step

Compare Movie A and Movie B from the table above.

| Step | Calculation | Result |
|---|---|---|
| 1️⃣ Multiply matching counts and add | (1×1) + (2×1) | 3 |
| 2️⃣ Length of A | √(1² + 2²) | √5 ≈ 2.236 |
| 3️⃣ Length of B | √(1² + 1²) | √2 ≈ 1.414 |
| 4️⃣ Divide | 3 ÷ (2.236 × 1.414) | ≈ 0.95 ✅ |

For A and C, no words are shared, so step 1 gives 0 and the score is 0. ❌

---

## 💻 App Walkthrough

The web app is in `app.py`.

### 🧩 Functions

| Function | Input | Output | What it does |
|---|---|---|---|
| `fetch_poster(movie_id)` | TMDb movie ID | Image URL | Calls the TMDb API and builds the poster link |
| `recommend(movie)` | Movie title | Names and posters | Finds the 5 most similar movies |

### 🧠 The recommendation logic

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

### 🧾 The full `app.py`, explained with comments

```python
# 📦 Import the tools
import streamlit as st      # builds the web page
import pickle               # loads the saved files
import pandas as pd         # works with tables
import requests             # talks to the internet

# 🎬 Page heading
st.title('Movie Recommender System')


# 🖼️ Get the poster of one movie
def fetch_poster(movie_id):
    # Build the web address for this movie
    url = "https://api.themoviedb.org/3/movie/{}?api_key=YOUR_API_KEY&language=en-US".format(movie_id)
    data = requests.get(url)        # ask TMDb
    data = data.json()              # read the reply
    poster_path = data['poster_path']
    full_path = "https://image.tmdb.org/t/p/w500/" + poster_path
    return full_path


# 🤝 Find 5 similar movies
def recommend(movie):
    # Where is the selected movie in the table?
    movie_index = movies[movies['title'] == movie].index[0]
    # Its scores against all movies
    distances = similarity[movie_index]
    # Highest scores first, skip the first one, keep the next 5
    movies_list = sorted(list(enumerate(distances)), reverse=True, key=lambda x: x[1])[1:6]

    recommended_movies = []
    recommended_movie_posters = []

    for i in movies_list:
        movie_id = movies.iloc[i[0]].id
        recommended_movies.append(movies.iloc[i[0]].title)
        recommended_movie_posters.append(fetch_poster(movie_id))

    return recommended_movies, recommended_movie_posters


# 📂 Load the files made by the notebook
movies_dict = pickle.load(open('movies.pkl', 'rb'))
movies = pd.DataFrame(movies_dict)
similarity = pickle.load(open('similarity.pkl', 'rb'))

# 🔽 Dropdown list
selected_movie_name = st.selectbox(
    "Type or select a movie from the dropdown",
    movies['title'].values
)

# 🔘 What happens when the button is clicked
if st.button('Show Recommendation'):
    names, posters = recommend(selected_movie_name)

    # 🧱 Show results in 5 columns
    col1, col2, col3, col4, col5 = st.columns(5)
    with col1:
        st.text(names[0])
        st.image(posters[0])
    with col2:
        st.text(names[1])
        st.image(posters[1])
    with col3:
        st.text(names[2])
        st.image(posters[2])
    with col4:
        st.text(names[3])
        st.image(posters[3])
    with col5:
        st.text(names[4])
        st.image(posters[4])
```

> 🥒 Only open `.pkl` files that you created or trust, because loading a pickle file can run code.

### 👆 What you do and what the app does

| You 👤 | The app 🤖 |
|---|---|
| Open the page | Loads the movie list and scores |
| Type a movie name | Filters the dropdown |
| Click **Show Recommendation** | Ranks all movies by score |
| Wait a moment | Downloads 5 poster links |
| Look at the results | Shows names and posters side by side |

### 🔁 User flow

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

## 🏆 Sample Results

Scores come from running the notebook pipeline on the included data.

### 🦇 The Dark Knight Rises

| Rank | Movie | Score |
|---|---|---|
| 1 | The Dark Knight | 0.378 |
| 2 | Batman Forever | 0.370 |
| 3 | Batman | 0.360 |
| 4 | Batman Begins | 0.331 |
| 5 | Batman | 0.324 |

The two entries called Batman are separate movies with the same title.

### 🕵 Spectre

| Rank | Movie | Score |
|---|---|---|
| 1 | Quantum of Solace | 0.353 |
| 2 | Never Say Never Again | 0.347 |
| 3 | Thunderball | 0.321 |
| 4 | From Russia with Love | 0.316 |
| 5 | Skyfall | 0.284 |

### 🎞️ More examples

| Selected movie | Top 3 recommendations |
|---|---|
| Avatar | Beowulf, Krull, The Helix... Loaded |
| Titanic | Captain Phillips, The Switch, Romance & Cigarettes |
| The Avengers | Avengers: Age of Ultron, Allegiant, Captain America: Civil War |

---

## 🧰 Tech Stack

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

## 🚀 Getting Started

### 📦 1. Clone and install

```bash
git clone https://github.com/premkumar0607/MOVIE-RECOMMENDATION-ENGINE.git
cd MOVIE-RECOMMENDATION-ENGINE
pip install streamlit pandas numpy requests scikit-learn nltk notebook
```

### 📂 2. Extract the data

Extract `datasets.zip` into the project folder, next to the notebook.

### 🔨 3. Build the model files

```bash
jupyter notebook Untitled.ipynb
```

Run all cells to create `movies.pkl` and `similarity.pkl`.

### 🔑 4. Add your TMDb API key

Get a key from [TMDb](https://developer.themoviedb.org/) and set it in `fetch_poster` in `app.py`.

### ▶ 5. Run the app

```bash
streamlit run app.py
```

### 🗂️ Project structure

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

## 🔧 Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError: movies.pkl` | Notebook not run | Run all notebook cells first |
| `FileNotFoundError` for a CSV | Data not extracted | Extract `datasets.zip` |
| `ModuleNotFoundError` | Missing library | Run the `pip install` command |
| `KeyError: 'poster_path'` | Invalid API key or failed request | Check your TMDb key |

---

## ❓ Frequently Asked Questions

| Question | Answer |
|---|---|
| 🤔 Does it learn from what I watch? | No. It only compares movie information. |
| ⭐ Does it use ratings? | No. Ratings are not part of the tags. |
| 🆕 Why is a new movie missing? | The model only knows the movies in the dataset. |
| 🌐 Do I need internet? | Yes, for the posters. |
| 🐘 Why is `similarity.pkl` not on GitHub? | It is about 185 MB, above GitHub's 100 MB file limit. |
| 🎯 How accurate is it? | No accuracy score has been measured. There are no user ratings to test against. |
| 🔁 Why do two results have the same name? | They are different movies that share a title. |

### 🎤 Explain this project in 30 seconds

> I built a content-based movie recommender. I combined each movie's overview, genres, top cast and director into tags, converted them into word-count vectors, and used cosine similarity to find the 5 closest movies. I then built a Streamlit app that shows the results with posters from TMDb.

### 🧑‍💼 Common interview questions

| Question | Short answer |
|---|---|
| Why cosine similarity? | It compares word proportions, so a long description and a short one can still match. |
| Why remove stop words? | Words like `the` appear everywhere and say little about a movie. |
| Why only 5,000 features? | It keeps the most frequent words and limits memory use. |
| Why remove spaces in names? | So `SamWorthington` and `SamMendes` stay different words. |
| Why save pickle files? | The app loads ready results instead of rebuilding them. |
| What is the main weakness? | Word counts do not understand meaning. |
| How would you improve it? | Fix the stemming order, add keywords, then try TF-IDF or embeddings. |

### 🧪 Try it yourself

| Experiment | What to change | What to watch |
|---|---|---|
| 🌱 Use stemming | Run the stemming cells before vectorizing | How the top 5 changes |
| 🏷️ Add keywords | Add `movies['keywords']` to the tags line | Whether themes match better |
| ⚖️ Try TF-IDF | Replace `CountVectorizer` with `TfidfVectorizer` | Effect of rare words |
| 🔟 Show 10 movies | Change `[1:6]` to `[1:11]` and add more columns | Quality of lower ranks |

---

## 🚧 Limitations and Future Work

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

## 📜 License and Copyright

Copyright © 2025 Prem Kumar R.

The source code is released under the [MIT License](LICENSE). The license does not cover the published paper, the TMDb dataset, or the movie posters, which remain the property of their respective owners.

This product uses the TMDb API but is not endorsed or certified by TMDb.

## 👤 Author

**Prem Kumar R**
[GitHub](https://github.com/premkumar0607) · [LinkedIn](https://linkedin.com/in/prem-kumar-2003in) · [Portfolio](https://premkumar0607.github.io/prem-portfolio/)

---

⭐ **If this project helped you, give the repository a star!** ⭐
