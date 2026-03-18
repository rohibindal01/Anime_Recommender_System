## 🎌 Anime Recommender System

## 📌 Project Overview
The **Anime Recommender System** is an AI-powered application that suggests anime based on user preferences expressed in natural language. The system leverages a recommendation pipeline to process user queries and generate personalized anime suggestions.

The frontend is built using **Streamlit**, providing an interactive and user-friendly interface, while the backend pipeline handles recommendation logic.

---

## 🔄 Basic Flow of the Project

1. **User Input**
   - User enters a natural language query  
     *(e.g., "light-hearted anime with school settings")*

2. **Frontend Handling**
   - Streamlit captures the input using a text field

3. **Pipeline Initialization**
   - The `AnimeRecommendationPipeline` is initialized (cached for efficiency)

4. **Processing Query**
   - The query is passed to the pipeline via:
     ```python
     pipeline.recommend(query)
     ```

5. **Recommendation Generation**
   - The pipeline processes the input and generates relevant anime recommendations

6. **Output Display**
   - Results are displayed dynamically on the Streamlit UI

---

## 🛠️ Technologies Used

### 💻 Frontend
- **Streamlit**

### ⚙️ Backend
- **Python**
- Custom Recommendation Pipeline (`AnimeRecommendationPipeline`)

### 📦 Libraries & Tools
- `streamlit`
- `dotenv`

### ☁️ Environment Management
- `.env` file
- `load_dotenv()`

---

## 🏗️ Project Architecture
User Input → Streamlit UI → Recommendation Pipeline → Logic → Output

---

## ℹ️ Project Information

- **Project Type:** AI-based Recommendation System  
- **Domain:** Entertainment / Anime  
- **User Interaction:** Natural Language Input  
- **Output:** Personalized Anime Recommendations  

### ✨ Features
- Natural language-based recommendations  
- Fast response using caching  
- Clean UI  
- Modular pipeline design  

---

## ▶️ How to Run the Project

1. Install dependencies:
   pip install -r requirements.txt
   Run the app:
   streamlit run app.py
   Open:
   http://localhost:8501
   
