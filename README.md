# Spotify Song Clustering and Similarity-Based Recommendation

## Overview
This project applies unsupervised learning to cluster Spotify tracks based on audio features and uses those clusters for similarity-based song recommendation.

The project goes beyond standard clustering by:
- clustering the full song dataset with K-Means
- assigning every song a cluster label
- splitting the data into train/test sets
- re-fitting the clustering workflow on training data
- predicting cluster membership for unseen test songs
- validating whether test songs are assigned to the expected cluster structure
- generating song recommendations from the predicted cluster

This project demonstrates applied unsupervised learning, feature engineering, cluster validation, and recommendation logic.

---

## Features
- Data cleaning (NaN handling, duplicates, outlier treatment)
- Exploratory Data Analysis (EDA)
- Feature engineering on Spotify audio features
- Feature scaling using StandardScaler
- K-Means clustering
- Elbow method for selecting optimal K
- Train/test cluster assignment validation
- New song cluster prediction
- Similarity-based song recommendation within clusters

---

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- K-Means
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

---

## Dataset
Spotify tracks dataset with features such as:

- Danceability
- Energy
- Valence
- Tempo
- Acousticness
- Instrumentalness
- Loudness
- Speechiness
- Liveness
- Popularity

---

## Methodology

### 1. Data Preparation
- Removed duplicates and missing values
- Treated skewness and outliers
- Engineered additional features
- Standardized numeric features

### 2. Clustering
K-Means clustering applied to all songs.

Optimal cluster count selected using Elbow Method.

```python
KMeans(n_clusters=8)
```

---

### 3. Cluster Validation
Data split into train and test.

- Clusters learned on training data
- Test songs assigned using:

```python
kmeans.predict(X_test_scaled)
```

Used to verify whether unseen songs map consistently into learned cluster structure.

---

### 4. Recommendation Logic
Given a new song:

- predict its cluster
- retrieve songs from same cluster
- recommend nearest songs using similarity distance

---

## Example Use Case

Input Song:
- Song A

Predicted Cluster:
- Cluster 3

Recommended Similar Songs:
- Song B
- Song C
- Song D

---

## Results
- Clustered full Spotify dataset into music segments
- Validated cluster assignment for unseen songs
- Built a similarity-based recommendation workflow using cluster membership

---

## Repository Structure

```bash
spotify-song-clustering/
│
├── spotify_analysis.ipynb
├── data/
├── images/
├── requirements.txt
└── README.md
```

---

## Future Improvements
- Compare K-Means vs DBSCAN vs Gaussian Mixture
- Add silhouette score optimization
- Build hybrid recommendation system
- Deploy as Streamlit music recommender app

---

## Author
Gönül Sabah  
Data Scientist | Machine Learning | Recommendation Systems