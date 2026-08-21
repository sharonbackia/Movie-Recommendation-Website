# 🎬 Movie Recommendation Website

A machine learning-based web application that recommends movies based on user-selected titles using **content-based filtering** and **Streamlit**.

## ✨ Features

* 🎞️ Movie recommendations based on selected titles
* 🔍 Content-based filtering using **TF-IDF** and **Cosine Similarity**
* 🖼️ Movie posters and details
* ⭐ TMDB and IMDb ratings
* 🎥 Movie trailers
* 💻 Interactive Streamlit interface

## 🖼️ Application Preview

### 🏠 Home Page

<p align="center">
  <img src="images/Image_1.jpeg" alt="Movie Recommendation Website - Home Page" width="800">
</p>

### 🎬 Recommended Movies

<p align="center">
  <img src="images/image_2.jpeg" alt="Movie Recommendation Results" width="800">
</p>


## 🛠️ Technologies Used

* **Python**
* **Streamlit**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **TMDB API**
* **OMDb API**

## 🧠 Machine Learning

The recommendation system uses **TF-IDF Vectorization** to process movie metadata and **Cosine Similarity** to identify movies with similar content.

The system uses information such as:

* Movie title
* Genres
* Cast
* Crew
* Keywords

Based on the selected movie, the system returns the **top 10 similar movies**.

## 📊 Dataset

The project uses the **TMDB 5000 Movie Dataset**, which contains movie information such as:

* Movie titles
* Genres
* Cast
* Crew
* Keywords
* Movie metadata

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/sharonbackia/movie-recommendation-system.git
cd movie-recommendation-system
```

### 2. Create a Virtual Environment

```bash
python -m venv env
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
env\Scripts\activate
```

**Linux/macOS:**

```bash
source env/bin/activate
```

### 4. Install Required Packages

```bash
pip install -r requirements.txt
```

## 🔑 API Configuration

Add your **TMDB** and **OMDb** API keys to `app.py` before running the application.

> ⚠️ For production projects, avoid exposing API keys directly in your source code. Use environment variables or Streamlit secrets instead.

## ▶️ Run the Application

Start the Streamlit application using:

```bash
streamlit run app.py
```

Open the displayed local URL in your browser.

## 🎯 Example

Select a movie such as:

```text
Inception
```

The application provides similar movie recommendations along with:

* 🎬 Movie posters
* ⭐ Ratings
* 📝 Movie descriptions
* 🎥 Trailer links

## 📁 Project Structure

```text
movie-recommendation-system/
│
├── app.py
├── requirements.txt
├── README.md
├── images/
│   ├── movie-recommendation-home.png
│   └── movie-recommendation-results.png
└── dataset/
```

## 📦 Requirements

```text
streamlit==1.35.0
pandas==2.2.2
numpy==1.24.4
scikit-learn==1.4.1
requests==2.31.0
```

## 🔮 Future Improvements

* 🤖 Personalized recommendations based on user preferences
* 👤 User login and recommendation history
* ❤️ Favorite movie functionality
* 🎭 Genre-based recommendations
* 📱 Improved mobile responsiveness
* ☁️ Deployment using Streamlit Cloud

## 📬 Contact

**Sharon Backiarani.I**

📧 Email: [sharonbackia@gmail.com](mailto:sharonbackia@gmail.com)

🔗 GitHub: https://github.com/sharonbackia/

🔗 LinkedIn: https://www.linkedin.com/in/sharon15/

---

⭐ **If you like this project, consider giving the repository a star!**
