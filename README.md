# 🎬 Movie Recommender System

A simple and intelligent **Movie Recommendation Web App** built using Machine Learning and Streamlit.  
This project suggests similar movies based on user input using content-based filtering.

---

## 🚀 Live Demo
Deployed (Hugging Face):
👉 https://huggingface.co/spaces/Sonu457/movie-recommender-system

---

## 📊 Project Overview

This project recommends movies based on similarity of content such as:
- Movie genres
- Cast
- Crew
- Overview / description

It uses a **content-based filtering approach** where similarity between movies is calculated and top recommendations are shown.

---

## 🧠 How It Works

1. Movie dataset is processed and cleaned
2. Features are combined into a single “tags” column
3. Text vectorization is applied using **CountVectorizer**
4. Cosine similarity is computed between movies
5. Based on user input, similar movies are recommended

---

## 🛠️ Tech Stack

- Python 🐍
- Pandas
- Scikit-learn
- Streamlit
- Pickle (for model storage)
- Numpy

---

## 📁 Project Structure
movie-recommender/
│
├── app.py # Main Streamlit app
├── movie_dict.pkl # Processed movie dataset
├── similarity.pkl # Similarity matrix
├── requirements.txt # Dependencies
├── README.md # Project documentation

---
🎯 Features
🔍 Search any movie
🎬 Get top 5 similar movie recommendations
⚡ Fast response
📊 Lightweight ML model
💻 Simple UI using Streamlit
---

🧪 Example

If you select:

"Avatar"

You will get recommendations like:

Avatar: The Way of Water
Guardians of the Galaxy
John Carter
Star Trek
Battleship

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/Sonu-Yadav457/Movie-Recommender-System


2. Install dependencies
pip install -r requirements.txt

3. Run the app
streamlit run app.py



