# Hola, soy Manuel Gortárez 👋

**Científico de Datos** en Hermosillo, México. Construyo modelos de machine learning y pipelines de datos y los llevo a producción en la nube. Licenciado en Ciencias de la Computación y estudiante de la Maestría en Ciencia de Datos (Universidad de Sonora).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-manuel--gortarez-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manuel-gortarez-868b97286/)

## 🛠️ Con lo que trabajo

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

## 🚀 Proyectos destacados

### [Pronóstico de demanda de ECOBICI (CDMX) con MLOps](https://github.com/Mgb64/prediccion-demanda-ecobicis-cdmx)
Pronóstico de retiros por estación y hora para el día siguiente, operado como en producción: un reloj simulado avanza día a día, se mide el drift, se decide si reentrenar y solo se promueve un modelo nuevo si mejora. Usa 70.4 M de viajes, un warehouse en Parquet (raw → silver → gold) consultado con DuckDB y LightGBM, con MLflow, API de inferencia, Docker y CI.
`Python` `LightGBM` `MLflow` `DuckDB` `Docker`

### [Autosupervisión en imágenes médicas — MeDA Challenge (MICAI 2025)](https://github.com/Mgb64/MEDA_Challenge)
Preentrenamiento autosupervisado secuencial para clasificar imágenes médicas con pocas etiquetas, evaluado con linear probing few-shot, entrenado en GPU en un clúster HPC. 🥇 Primer lugar entre 10 equipos internacionales.
`Python` `PyTorch` `Aprendizaje autosupervisado`

### [Detección de velocidad con cámara de celular](https://github.com/Mgb64/SpeedCamaraEnforcement)
Sistema móvil de control de velocidad con YOLO: detecta placas, estima la velocidad en tiempo real, marca las que exceden el límite y registra la infracción (placa, velocidad, hora e imagen opcional) usando solo la cámara de un smartphone.
`Python` `YOLO` `Visión por computadora`

### [Clima Hermosillo](https://github.com/Mgb64/clima-hermosillo)
Pipeline de datos de punta a punta: un colector consulta Open-Meteo cada 10 minutos, guarda observaciones y pronósticos en PostgreSQL y compara lo pronosticado 24 horas antes contra lo observado, con un panel en Streamlit. Todo corre con Docker Compose.
`Python` `PostgreSQL` `Streamlit` `Docker`

### [Generador de recetas con IA](https://github.com/Mgb64/recipe_generator)
App en Streamlit que genera recetas y una lista de compras a partir de PDFs usando un agente con la API de Gemini y OCR.
`Python` `Streamlit` `LLM` `Gemini API`

## 📚 Machine learning y reconocimiento de patrones

| Repositorio | Qué contiene |
|---|---|
| [RedesNeuronales](https://github.com/Mgb64/RedesNeuronales) | Redes neuronales aplicadas: dígitos escritos a mano, granos de café, perros vs. gatos y promoción de empleados |
| [Reconocimiento-de-Patrones](https://github.com/Mgb64/Reconocimiento-de-Patrones) | Clasificación y análisis con el conjunto de datos de pingüinos y trabajos de la materia |
| [ProyectoRecPat](https://github.com/Mgb64/ProyectoRecPat) | Dos competencias de Kaggle: predicción de introvertidos vs. extrovertidos y análisis de biomasa de pastura |

## 🎓 Certificaciones

- AWS Academy: Cloud Foundations, Generative AI Foundations, Machine Learning Foundations y Data Engineering ([Credly](https://www.credly.com/badges/ed0db2bc-8aae-4268-8edb-08bf8e635be8))
- Anthropic Education: [Building with the Claude API](https://verify.skilljar.com/c/tuzuhd87b2mz) y [Claude on Google Cloud](https://verify.skilljar.com/c/rzj3fozjzp6n)
- [Hugging Face Agents Course](https://huggingface.co/datasets/agents-course/final-certificates/resolve/main/certificates/TarGB64/2025-11-03.png)
