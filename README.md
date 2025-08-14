# Challenge-Telecom-X-Parte-2
# 📡 Telecom X - Parte 2

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-En%20Desarrollo-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📑 Índice
1. [Descripción](#-descripción)
2. [Tecnologías utilizadas](#-tecnologías-utilizadas)
3. [Flujo de trabajo](#️-flujo-de-trabajo)
4. [Visualizaciones e insights](#-ejemplos-de-visualizaciones-e-insights)
5. [Instrucciones de ejecución](#-instrucciones-de-ejecución)
6. [Requisitos previos](#-requisitos-previos)

---

## 📊 Descripción
En esta segunda etapa del proyecto **Telecom X**, se trabaja sobre el mismo *DataFrame* tratado en la parte 1 para diseñar modelos de **clasificación** que permitan predecir si un cliente cancelará o no el servicio (*churn*).  

**Objetivos principales:**
- Identificar los factores más influyentes en la cancelación.
- Aportar valor mediante modelos que ayuden a mejorar la retención de clientes.

Se aplicaron técnicas de:
- **Preprocesamiento de datos**
- **Balanceo de clases**
- **Codificación de variables**
- Creación y evaluación de modelos supervisados
- Comparación de algoritmos para determinar el de mejor rendimiento

---

## 🧰 Tecnologías utilizadas
- **Python** como lenguaje principal.
- **Google Colab** como entorno de desarrollo colaborativo.
- **Pandas** y **NumPy** para manipulación y tratamiento de datos.
- **Matplotlib**, **Seaborn** y **Plotly** para visualización.
- **Scikit-learn** para:
  - Separación de datos (*train/test*)
  - Codificación (*OneHotEncoder*)
  - Estandarización (*StandardScaler*)
  - Balanceo con **RandomOverSampler**
  - Creación de modelos de clasificación
  - Evaluación de métricas (*accuracy, precision, recall, f1-score*, etc.)

---

## 🗂️ Flujo de trabajo
1. **Extracción** del archivo tratado  
2. **Eliminación** de columnas irrelevantes  
3. **Verificación** de la proporción de cancelación (*churn*)  
4. **Análisis de correlación** entre variables  
5. **Análisis dirigido** para explorar variables clave  
6. **Separación** de datos en entrenamiento y prueba  
7. **Codificación** (*encoding*) de variables categóricas  
8. **Balanceo** de clases  
9. **Normalización o estandarización**  
10. **Creación y evaluación** de modelos  
11. **Análisis de importancia** de variables según modelos  
12. **Conclusión final**  

---

## 📊 Ejemplos de visualizaciones e insights
- 📌 **Matriz de confusión** para analizar errores de clasificación  
- 📉 **Comparación de métricas** entre modelos  
- 📊 **Histogramas** y **gráficas de violín** para distribución de variables  
- 🌐 **Gráficos interactivos** para explorar relación entre variables y *churn*  

---

## 🚀 Instrucciones de ejecución
1. Descarga el archivo `.ipynb` desde este repositorio  
2. Sube el archivo a tu **Google Drive**  
3. Ábrelo con **Google Colab**  
4. Ejecuta las celdas en orden, comenzando por **importación de datos**  
5. Verifica que:
   - Los archivos de datos o enlaces a la API estén configurados
   - Las bibliotecas de Python se importen correctamente
   - El entorno de Colab esté conectado a **Google Compute Engine**

---

## ⚠️ Requisitos previos
- Tener cuenta en **Google** y **GitHub**  
- Contar con acceso a los datos o API correspondiente  

---
