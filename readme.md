# 🎬 Movie Recommender System

A content-based movie recommender system built with **Python** and **Streamlit**.

## 🚀 Features
- Select a movie and get top 5 similar recommendations
- Interactive UI using Streamlit
- Uses cosine similarity on movie metadata

## 📂 Project Structure
- `app.py` → main Streamlit app
- `movies_dict.pkl` → movie dataset
- `similarity2.pkl` → precomputed similarity matrix
- `requirements.txt` → dependencies

## 🛠 Installation
```bash
git clone https://github.com/your-username/movie-recommender-system.git
cd movie-recommender-system
pip install -r requirements.txt
streamlit run app.py
