# Predicción de la Nota de Examen con Machine Learning

## Descripción del Proyecto

Este proyecto tiene como objetivo construir un modelo predictivo capaz de estimar la nota final de estudiantes (escala 0–100) a partir de variables académicas y socioeducativas.

Se sigue un pipeline completo de Ciencia de Datos, incluyendo:

- Análisis exploratorio

- Preprocesamiento de datos

- Selección de variables

- Entrenamiento y comparación de modelos

- Validación cruzada

- Optimización de hiperparámetros

- Evaluación final y análisis del trade-off precisión vs eficiencia

## Objetivo

Predecir la variable Exam_Score (escala 0-100) utilizando técnicas de aprendizaje supervisado y evaluar el rendimiento mediante métricas robustas y validación cruzada.


## Metodología

### 1 Preprocesamiento de Datos

- Análisis de dimensiones (6607 filas × 20 columnas)

- Tratamiento de valores faltantes

- Codificación de variables categóricas:

- Frequency Encoding

- Label Encoding

- Análisis de correlación con la variable objetivo

- Inspección de outliers

- Separación Train/Test (80/20)

### 2 Selección de Variables

- Se utilizó Random Forest Regressor para calcular la importancia de variables.

- La selección de las 5 variables más relevantes se realizó exclusivamente sobre el conjunto de entrenamiento para evitar data leakage.

- Se comparó el rendimiento utilizando:

- Todas las variables

- Solo las 5 más importantes

### 3 Modelos Evaluados

- Random Forest Regressor

- XGBoost Regressor

- Ambos modelos fueron evaluados mediante:

- Validación cruzada con KFold = 5

- Evaluación en conjunto de test independiente

### 4 Optimización de Hiperparámetros

- RandomizedSearchCV

- Validación cruzada 5-fold

- Métrica de optimización: R²

## Resultados

Mejor modelo: XGBoost optimizado

Con todas las variables:

- R² promedio: ≈ 0.7116

- MAE promedio: ≈ 0.674

- RMSE promedio: ≈ 2.0759

El modelo explica aproximadamente el 71% de la variabilidad de la nota del examen, con un error medio inferior a 1 punto sobre 100.

## Análisis del Trade-off: Todas las Variables vs Top 5

Se realizó una comparación entre:

- Modelo con las 20 variables

- Modelo con las 5 variables más importantes

Observaciones:

- Se pierde capacidad predictiva al reducir variables.

- La mejora en tiempo de entrenamiento es moderada en este dataset.

- En datasets de gran escala, la reducción de dimensionalidad puede ser clave para optimizar recursos computacionales.

Este análisis permite entender el equilibrio entre precisión del modelo vs eficiencia computacional.

## Principales Aprendizajes

- Importancia de evitar data leakage

- Validación cruzada como método robusto de evaluación

- Impacto real de la selección de variables

- Diferencia entre importancia de variables y varianza explicada

- Optimización de hiperparámetros para mejorar estabilidad

- Evaluación del coste computacional en modelos de ML
---

## Tecnologías Utilizadas

- Python

- Pandas

- NumPy

- Scikit-learn

- XGBoost

- Matplotlib

- Seaborn
---

## Posibles Mejoras Futuras

- Interpretabilidad con SHAP values
- Curvas de aprendizaje
- Optimización bayesiana de hiperparámetros
- Validación nested cross-validation
- Pipeline automatizado con sklearn.pipeline
- Despliegue del modelo mediante API (FastAPI / Flask)

---

## Autor

Daniel Armenteros García
