# Hi, I'm Manuel Gortárez 👋

**Data Scientist** based in Hermosillo, Mexico. I build machine learning models and data pipelines and take them to production in the cloud. BSc in Computer Science and MSc in Data Science student (Universidad de Sonora).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-manuel--gortarez-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manuel-gortarez-868b97286/)

## 🛠️ What I work with

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

## 🚀 Featured projects

### [ECOBICI (CDMX) demand forecasting with MLOps](https://github.com/Mgb64/prediccion-demanda-ecobicis-cdmx)
Next-day forecasts of withdrawals per station and hour, run as if in production: a simulated clock advances day by day, drift is measured, the system decides whether to retrain, and a new model is promoted only if it improves. Built on 70.4M trips, a Parquet warehouse (raw → silver → gold) queried with DuckDB, and LightGBM, with MLflow, an inference API, Docker and CI.
`Python` `LightGBM` `MLflow` `DuckDB` `Docker`

### [Self-supervision on medical images — MeDA Challenge (MICAI 2025)](https://github.com/Mgb64/MEDA_Challenge)
Sequential self-supervised pretraining to classify medical images with few labels, evaluated with few-shot linear probing and trained on GPUs in an HPC cluster. 🥇 First place among 10 international teams.
`Python` `PyTorch` `Self-supervised learning`

### [Speed enforcement with a phone camera](https://github.com/Mgb64/SpeedCamaraEnforcement)
Mobile speed enforcement system using YOLO: detects license plates, estimates speed in real time, flags vehicles over the limit and logs each violation (plate, speed, timestamp, optional image) using only a smartphone camera.
`Python` `YOLO` `Computer vision`

### [Hermosillo Weather](https://github.com/Mgb64/clima-hermosillo)
End-to-end data pipeline: a collector queries Open-Meteo every 10 minutes, stores observations and forecasts in PostgreSQL, and compares the forecast made 24 hours earlier against what was observed, with a Streamlit dashboard. Everything runs with Docker Compose.
`Python` `PostgreSQL` `Streamlit` `Docker`

### [AI recipe generator](https://github.com/Mgb64/recipe_generator)
Streamlit app that generates recipes and a shopping list from PDFs using an agent built on the Gemini API and OCR.
`Python` `Streamlit` `LLM` `Gemini API`

## 📚 Machine learning and pattern recognition

| Repository | What it contains |
|---|---|
| [RedesNeuronales](https://github.com/Mgb64/RedesNeuronales) | Applied neural networks: handwritten digits, coffee beans, dogs vs. cats and employee promotion |
| [Reconocimiento-de-Patrones](https://github.com/Mgb64/Reconocimiento-de-Patrones) | Classification and analysis with the penguins dataset and coursework |
| [ProyectoRecPat](https://github.com/Mgb64/ProyectoRecPat) | Two Kaggle competitions: predicting introverts vs. extroverts and pasture biomass analysis |

## 🎓 Certifications

- AWS Academy: Cloud Foundations, Generative AI Foundations, Machine Learning Foundations and Data Engineering ([Credly](https://www.credly.com/badges/ed0db2bc-8aae-4268-8edb-08bf8e635be8))
- Anthropic Education: [Building with the Claude API](https://verify.skilljar.com/c/tuzuhd87b2mz) and [Claude on Google Cloud](https://verify.skilljar.com/c/rzj3fozjzp6n)
- [Hugging Face Agents Course](https://huggingface.co/datasets/agents-course/final-certificates/resolve/main/certificates/TarGB64/2025-11-03.png)
