# CECS 429/529 Project 1 — Exploring and Evaluating AI-Powered Recommendation Systems  

This project investigates how **Large Language Models (LLMs)** like ChatGPT and DeepSeek perform in ranking and recommending items compared to a **classical content-based recommender system**.  
The goal is to understand how well LLMs infer user preferences, explain their reasoning, adapt to feedback, and remain consistent across languages and models.

---

## 🧠 Project Overview
**Course:** CECS 429/529 — Search Engine Technology  
**Instructor:** Dr. Xin Qin  


The assignment explores AI-powered recommendation behavior through twelve structured steps:  

| Step | Description |
|------|--------------|
| 1 | Identify a domain (TV series) and rate 20 favorites (1–10). |
| 2 | Ask an LLM (ChatGPT) to summarize preferences. |
| 3 | Introduce 5 new series and request predicted ratings. |
| 4 – 5 | Evaluate prediction accuracy and analyze mis-ranked items. |
| 6 – 7 | Ask for new recommendations and assess reasoning quality. |
| 8 | Provide feedback and observe how the LLM re-ranks. |
| 9 | Test consistency across rephrased and multilingual prompts. |
| 10 | Build a **classical content-based recommender** using Python (pandas + NumPy). |
| 11 | Compare LLM vs. classical models in accuracy, adaptability, and transparency. |
| 12 | Validate results with a different LLM (DeepSeek) to test cross-model stability. |
| **Bonus** | Summarize a research paper on LLM-based or hybrid recommender systems. |

---

## ⚙️ Implementation
- **Environment:** Google Colab (Python 3.10)  
- **Libraries:** `pandas`, `numpy`, `matplotlib`  
- **Model Type:** Content-based filtering using cosine similarity over manually defined tag vectors (comedy, feel-good, romance, thriller, etc.).  
- **LLMs Used:** ChatGPT (GPT-4) and DeepSeek for prediction and reasoning evaluation.  

---

## 📊 Files
| File | Description |
|------|--------------|
| `cecs429_project1.ipynb` | Complete workflow for LLM and classical experiments. |
| `classical_recs_chart.png` | Visualization of top 10 recommendations (Step 10 output). |
| `classical_recs_top10.csv` | Ranked similarity scores from the classical recommender. |
| `README.md` | Documentation and project summary. |

---

## 🧩 Key Findings
- **LLMs** demonstrate strong adaptability and contextual understanding, updating recommendations based on user feedback.  
- **Classical model** offers transparent logic and consistent numeric similarity scoring.  
- Both systems converge on similar top recommendations (e.g., *Schitt’s Creek*, *Ted Lasso*, *Never Have I Ever*).  
- Cross-model testing with **DeepSeek** showed high stability across architectures.  

---

## 📚 Bonus Research Reference
Li, Lei et al. (2024). *Large Language Models for Generative Recommendation: A Survey and Visionary Discussions.* LREC-COLING 2024.  
[Read Paper](https://aclanthology.org/2024.lrec-main.886/)  

---

## 🧑‍💻 Author
Krupa Mistry
Graduate Student — California State University, Long Beach  


---

### 🪴 Keywords
`LLM` · `Recommender System` · `Content-Based Filtering` · `ChatGPT` · `DeepSeek` · `CECS 429` · `AI Evaluation`
