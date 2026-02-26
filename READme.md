# 🛰️ Predicción de Churn (Cancelación) - Telecom X

Este proyecto tiene como objetivo identificar proactivamente a los clientes con alta probabilidad de cancelar sus servicios de telecomunicaciones (*Churn*), permitiendo a la empresa **Telecom X** implementar estrategias de retención efectivas.

## 🧠 Objetivos del Proyecto
* Desarrollar un pipeline de Ciencia de Datos para predecir la fuga de clientes.
* Identificar los factores críticos que influyen en la decisión de abandono.
* Evaluar y comparar modelos de clasificación como Regresión Logística y Random Forest.

## 📊 Principales Hallazgos
Tras el análisis exploratorio y el modelado, se identificaron los siguientes patrones clave:
* **Contrato Mensual:** Es el factor de riesgo más crítico para la cancelación.
* **Antigüedad:** Los primeros 12 meses de vida del cliente son vitales para asegurar su permanencia.
* **Servicios Especiales:** Los clientes con `OnlineSecurity` y `TechSupport` muestran una lealtad significativamente mayor.
* **Tecnología:** Existe una correlación positiva entre el uso de fibra óptica y la tasa de cancelación, lo que sugiere áreas de mejora en este servicio.

## 🛠️ Tecnologías Utilizadas
* **Lenguaje:** Python
* **Entorno:** VS Code / Jupyter Notebooks
* **Librerías principales:** Pandas, Scikit-Learn, Matplotlib, Seaborn, XGBoost, Imbalanced-learn (SMOTE).

## 📈 Resultados del Modelo
El modelo seleccionado fue **Random Forest** debido a su confiabilidad y equilibrio en las métricas:
* **Exactitud (Accuracy):** ~79%
* **F1-Score:** 60%
* **Precisión:** 59% (reducción efectiva de falsos positivos)

## 🚀 Cómo utilizar este repositorio
1.  Clona el repositorio.
2.  Instala las dependencias necesarias.
3.  Los datos procesados se encuentran en `data/datos_tratados.csv`.
4.  Puedes cargar el modelo entrenado desde `models/modelo_churn_telecom.pkl` usando la librería `pickle`.

## 💡 Estrategias de Retención Propuestas
1.  **Migración Contractual:** Incentivos para mover clientes de contratos mensuales a anuales.
2.  **Protocolo de Bienvenida:** Seguimiento intensivo durante los primeros 6 meses de contrato.
3.  **Digitalización de Pagos:** Fomentar métodos de pago automáticos para reducir la fricción.

---
*Este proyecto fue desarrollado como parte del desafío de Alura Latam.*