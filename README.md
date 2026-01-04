# Heart Disease Clustering & Prediction System 🫀 

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikitlearn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Finalizado-success?style=for-the-badge)

## 📋 Descripción General

Este proyecto implementa un **sistema híbrido de Inteligencia Artificial** diseñado para el análisis clínico y triaje automático de pacientes con riesgo cardíaco. A diferencia de los modelos tradicionales, este sistema utiliza un enfoque de dos etapas:

1.  **Descubrimiento de Patrones (No Supervisado):** Uso de **Clustering (K-Means)** para segmentar a los pacientes en grupos de riesgo basados en sus características clínicas, sin etiquetas previas.
2.  **Predicción Clínica (Supervisado):** Entrenamiento de un modelo de **Clasificación (Random Forest / Gradient Boosting)** para asignar nuevos pacientes a estos perfiles de riesgo con alta precisión.

## Características Principales

*   **Análisis Exploratorio (EDA):** Limpieza profunda de datos, imputación estadística (SimpleImputer) y análisis de correlaciones.
*   **Segmentación Inteligente:** Agrupamiento de pacientes en 3 clusters clínicos definidos:
    *   🟢 **Cluster 0:** Riesgo Bajo/Controlado.
    *   🟡 **Cluster 1:** Riesgo Intermedio/Atípico.
    *   🔴 **Cluster 2:** Alto Riesgo (Patologías críticas).
*   **Pipeline de Procesamiento:** Transformación automática de variables numéricas (StandardScaler) y categóricas (OneHotEncoder).
*   **Motor de Predicción:** Modelo capaz de clasificar nuevos ingresos en tiempo real.

## 🛠️ Stack Tecnológico

*   **Lenguaje:** Python 3.10
*   **ML Core:** Scikit-Learn (KMeans, PCA, Pipeline, RandomForestClassifier)
*   **Manipulación de Datos:** Pandas, NumPy
*   **Visualización:** Matplotlib (Seaborn style)
*   **Dataset:** UCI Heart Disease Dataset

## Estructura del Proyecto 📊 

```bash
tp-final-ml/
│
├── TRABAJO_FINAL_MACHINE_LEARNING.ipynb  # Notebook principal con todo el flujo
├── heart_disease_uci.csv                 # Dataset original
├── requirements.txt                      # Dependencias del proyecto
└── README.md                             # Documentación
```

## Instalación y Uso 💻 

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/usuario/tp-final-ml.git
    cd tp-final-ml
    ```

2.  **Instalar dependencias:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Ejecutar:**
    Abrir el archivo `.ipynb` en Jupyter Notebook, Google Colab o VS Code y ejecutar las celdas secuencialmente.

## Resultados 📈 

El modelo demostró ser eficaz en la identificación de patrones latentes no obvios en un análisis superficial, permitiendo una **segmentación proactiva** de los pacientes antes de que ocurran eventos cardíacos graves.

---
**Desarrollado por:**  
👤 **Jony Franco** - *Data Scientist & Developer*  
🌐 [Portafolio Web](https://jony-portfolio.netlify.app/)
