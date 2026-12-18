<div align="center">

# 👋 Hi, I'm Azam Mustufa Didagur

### AI Engineer | Python, Generative AI, Machine Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/azam20/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:azammustufa02@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/azammustafa66)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/azammustafa/)

</div>

---

## 🚀 About Me

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Azam:
    name: str = "Azam Mustufa Didagur"
    role: str = "AI Engineer"
    location: str = "Bangalore, India 🇮🇳"
    education: str = "B.E. in Computer Science & Engineering, VTU (2025)"

    def tech_stack(self) -> dict[str, list[str]]:
        return {
            "languages": ["Python", "Java", "JavaScript", "C++", "SQL"],
            "backend": ["FastAPI", "Streamlit", "gRPC", "Celery"],
            "ai_and_ml": ["RAG", "Embeddings", "BM25", "PyTorch", "scikit-learn"],
            "databases": ["PostgreSQL", "PGVector", "SQLite"],
            "infrastructure": ["Docker", "AWS", "Linux", "Git"],
        }

    def current_focus(self) -> str:
        return (
            "Building retrieval, search and recommendation systems, "
            "and measuring them against honest baselines."
        )
```

---

## 🛠️ Tech Stack

<div align="center">

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

### Backend & Frontend
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=grpc&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

### AI, ML & Data
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-FF9900?style=for-the-badge)
![PGVector](https://img.shields.io/badge/PGVector-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Databases, DevOps & Testing
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)

</div>

---

## 📂 Featured Projects

- **Indian Filings RAG: Company Research Assistant** &nbsp;`Python · FastAPI · Streamlit · Gemini API · BM25`
  Downloads NSE annual filings, extracts text and tables from the PDFs, and answers company and year questions with page-level source citations. Retrieval combines BM25 with dense embeddings through reciprocal rank fusion. I benchmarked BM25, dense and hybrid retrieval against each other and cached embeddings so processed reports are reused. A FastAPI backend and a Streamlit dashboard handle report preparation, cited answers and follow-up questions.
- **Fashion Image Search: CNN Similarity Search** &nbsp;`Python · PyTorch · Streamlit`
  A CNN trained on Fashion-MNIST reaches 90.06% test accuracy on 10,000 held-out images. Its 128-dimensional embeddings feed a cosine-similarity search that hits 88.76% category Precision@5, against 77.00% for raw pixels. The Streamlit app takes image uploads and sample queries and runs inference locally from saved weights.
- **Watch Together: Group Movie Recommender** &nbsp;`Python · PyTorch · Streamlit`
  Matrix factorization and a small neural recommender trained on 100,836 MovieLens ratings, compared on chronological holdouts for rating error and top-ten ranking. Groups of 2 to 3 viewers get recommendations from temporary viewer embeddings that balance average enjoyment against the lowest individual prediction. The app adds genre and year filters and discovery controls, and a popularity baseline is scored with RMSE, MAE, Recall@10 and NDCG@10.

---

## 📈 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=azammustafa66&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)

</div>

---

## 💡 What I'm Up To

- 🔭 **Currently building:** retrieval and recommendation systems, with benchmarks against simple baselines.
- 🏆 **Achievements:** 3x hackathon finalist.
- 🎓 **Education:** B.E. in Computer Science and Engineering, VTU Belagavi (2021 to 2025).
- 💬 **Ask me about:** RAG pipelines, hybrid retrieval, embedding-based search and recommender systems.

---

## 📫 Let's Connect!

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's_Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/azam20/)
[![Email](https://img.shields.io/badge/Email-azammustufa02@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:azammustufa02@gmail.com)

### 💼 Open to AI Engineer and Software Engineer opportunities

</div>
