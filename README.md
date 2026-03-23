# 🎬 Netflix AI Recommendation Engine (v2.0)

## 🚀 Project Overview
A semantic-based recommendation system that uses **Natural Language Processing (NLP)** to suggest content. This project evolved from a simple title-matching script into a robust engine that understands the "thematic essence" of a movie.

## 🧠 The Evolution of the Logic
I implemented two distinct tasks to compare accuracy:

### Task 1: Title-Based Search (Initial Phase)
* **Method:** Compared movie titles directly using vector embeddings.
* **Observation:** Limited results, as titles often don't contain enough context for the AI to find deep similarities.

### Task 2: Description-Based Search (Optimized Phase)
* **Method:** Used the **Plot Description** as the primary source for embeddings.
* **The Result:** Accuracy increased to **80%**. 
* **Proof of Concept:** When given **'Kota Factory'**, the model successfully recommended **'Alma Matters'** and **'Kai Po Che!'**—titles that share the same "vibe" of Indian student life and ambition, even though the words in the titles are completely different.

## 🛠️ Tech Stack
* **Language:** Python
* **Core Library:** `sentence-transformers` (Model: `all-MiniLM-L6-v2`)
* **Mathematics:** Cosine Similarity
* **Environment:** Jupyter Notebook / Anaconda
* **Data Visualization:** Matplotlib (Horizontal Bar Charts)

## 🔧 Features
* **Interactive Search:** Users can input any title to get 5 tailored recommendations instantly.
* **Error Handling:** Implemented "Try-Except" blocks to handle titles not found in the dataset, ensuring a smooth user experience.
* **Scalable Data:** Built to process the 8,800+ row Kaggle Netflix dataset.

## 📊 Sample Visualization
The engine generates similarity scores (0.0 to 1.0) to quantify how closely related the plots are:
