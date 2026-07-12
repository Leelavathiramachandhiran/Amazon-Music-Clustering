# Amazon-Music-Clustering

An unsupervised machine learning project that automatically categorizes music tracks into meaningful clusters based on their audio characteristics using K-Means and DBSCAN clustering algorithms.

##  Tech Stack

**Languages & Libraries:**
- Python 3.8+
- Pandas, NumPy - Data manipulation
- Scikit-learn - Machine learning algorithms
- Matplotlib - Data visualization
- Joblib - Model serialization
- Streamlit - Web application framework

**Algorithms:**
- K-Means Clustering
- DBSCAN (Density-Based Spatial Clustering)
- Principal Component Analysis (PCA)
- StandardScaler for feature normalization

### 1. Data Exploration & Preprocessing
- Loaded `single_genre_artists.csv` dataset
- Checked for null values, duplicates, and data types
- Dropped non-numeric columns: `id_songs`, `name_song`, `name_artists`
- Selected 10 audio features for clustering

### 2. Feature Selection
**Selected Features:**
- `danceability` - How suitable a track is for dancing
- `energy` - Intensity and activity measure
- `loudness` - Overall loudness in decibels
- `speechiness` - Presence of spoken words
- `acousticness` - Confidence measure of acoustic sound
- `instrumentalness` - Predicts whether a track contains vocals
- `liveness` - Presence of an audience
- `valence` - Musical positiveness
- `tempo` - Beats per minute (BPM)
- `duration_ms` - Track length in milliseconds

### 3. Feature Scaling
Applied **StandardScaler** to normalize all features to the same scale (mean=0, std=1) for distance-based clustering.

### 4. Optimal Cluster Selection
- **Elbow Method**: Plotted WCSS (Within-Cluster Sum of Squares) for k=1 to 10
- **Silhouette Score**: Evaluated cluster quality for k=2 to 8
- **Optimal k=3** clusters selected

### 5. Clustering Algorithms

#### K-Means Clustering
- Applied with `n_clusters=3`
- Assigned cluster labels to all songs
- Computed cluster centroids

#### DBSCAN Clustering
- Used as an alternative approach
- Parameters: `eps=0.5`, `min_samples=5`
- Identified noise/outliers effectively

### 6. Dimensionality Reduction
- Applied **PCA** with 2 components for visualization
- Reduced 10D feature space to 2D while preserving variance

### 7. Model Persistence
- Saved trained K-Means model: `kmeans_model.pkl`
- Saved fitted scaler: `scaler.pkl`
- Exported final dataset: `final_clustered_songs.csv`

---

## Results

### Cluster Distribution (K-Means with k=3)

| Cluster | Description | Key Characteristics |
|---------|-------------|---------------------|
| **Cluster 0** | Chill Acoustic | Low energy, high acousticness, calm vibe |
| **Cluster 1** | Party Tracks | High danceability, high energy, high tempo, high valence |
| **Cluster 2** | Rap/Live Recordings | High danceability, medium energy, high speechiness, high liveness |

### Evaluation Metrics

- **Silhouette Score Analysis**: Performed for k=2 to 8 to determine optimal clustering
- **WCSS (Inertia)**: Decreased with increasing k, elbow observed at k=3
- **Cluster Visualization**: 2D PCA projection showing clear separation

---
