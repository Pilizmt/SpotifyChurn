# 🎧📉 Predicción de Abandono de Usuarios (Churn) en Spotify

---

## Descripción del Proyecto 🚀

Este proyecto busca **predecir la probabilidad de abandono (churn)** de los usuarios de Spotify mediante modelos de aprendizaje automático.  
Con un buen modelo de churn puedes:
- Anticipar bajas y activar campañas de retención.
- Priorizar usuarios en riesgo con ofertas personalizadas.
- Entender qué comportamientos se asocian al abandono.

---

## Objetivo Principal 🎯

- Clasificar a cada usuario como **churn** (1) o **no churn** (0).
- Comparar modelos como `RandomForestClassifier` y `XGBoostClassifier`.
- Mantener un flujo reproducible y bien documentado.

---

## Descripción de los Datos 📈

Dataset con eventos/uso de la plataforma por usuario.

Columnas principales:
- `user_id`: identificador único (se elimina para modelado).
- `gender`, `country`, `subscription_type`, `device_type`.
- `age`, `listening_time`, `songs_played_per_day`, `skip_rate`, `ads_listened_per_week`, `offline_listening`.
- `is_churned`: objetivo binario (0/1).

Tamaño de referencia:
- Filas: 8000
- Columnas: 12
- Nulos: no
- Duplicados: no

---

## Características del Proyecto ⚡

- EDA: exploración de distribuciones y outliers (boxplots).
- Limpieza: normalización de tipos, eliminación de `user_id`.
- Ingeniería de características:
  - Codificación de categóricas (LabelEncoder/One-Hot).
  - Escalado de numéricas cuando aplica.
- Modelado:
  - `RandomForestClassifier`
  - `XGBoostClassifier`
- Evaluación: Accuracy, F1 (macro/weighted), ROC-AUC, matriz de confusión.

---

## Tecnologías Utilizadas 💻

- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Joblib / Pickle
- Jupyter Notebook / VS Code

---

## Descripción de carpetas y archivos: 🗂️

- **`data/`** → Archivos de datos crudos y preprocesados.
- **`notebooks/`** → Jupyter Notebooks para análisis, visualización y entrenamiento de modelos.
- **`models/`** → Modelos de Machine Learning guardados en formato `.pkl`.
- **`docs/`** → Documentación completa del proyecto.
- **`requirements.txt`** → Lista de librerías necesarias para ejecutar el proyecto.
- **`README.es.md`** → Descripción general y guía rápida del proyecto.


## 💾 *Instalación de Dependencias*

**Instala las dependencias necesarias ejecutando el siguiente comando:**

    ```bash
    pip install -r requirements.txt
    ```