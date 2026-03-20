# Proyecto Módulo 7 - Segmentación de Clientes

## Descripción del proyecto

Este proyecto tiene como objetivo aplicar técnicas de aprendizaje no supervisado para segmentar clientes en función de variables relevantes como edad, ingreso anual y comportamiento de gasto.

El análisis permite identificar patrones de consumo y generar perfiles de clientes que apoyen la toma de decisiones estratégicas en contextos de negocio, especialmente en marketing y gestión comercial.

---

## Objetivos

* Aplicar técnicas de clustering para segmentación de clientes.
* Reducir la dimensionalidad de los datos para facilitar su análisis.
* Evaluar distintos modelos de agrupamiento.
* Interpretar los resultados desde una perspectiva de negocio.

---

## Dataset

Se utilizó un dataset de clientes con las siguientes variables:

* Edad
* Ingreso anual (k$)
* Puntaje de gasto (1-100)

El dataset contiene 200 registros y no presenta valores nulos, lo que permitió trabajar directamente en el modelado.

---

## Metodología

### 1. Preprocesamiento

* Eliminación de variables no relevantes (CustomerID)
* Escalamiento de datos mediante StandardScaler

### 2. Reducción dimensional

* PCA: reducción a 2 componentes principales
* t-SNE: visualización de estructuras no lineales

### 3. Modelos de clustering

Se aplicaron tres enfoques:

* **K-Means** (modelo principal)
* **DBSCAN** (basado en densidad)
* **Clustering jerárquico** (validación estructural)

### 4. Evaluación

* Método del codo → determinación de K=5
* Coeficiente de silueta → ~0.41 (segmentación moderada)

---

## Resultados principales

* Se identificaron **5 segmentos de clientes** claramente diferenciados.
* Se detectaron perfiles de alto valor, oportunidades de crecimiento y patrones de consumo diversos.
* K-Means fue el modelo más efectivo para este dataset.
* DBSCAN no logró capturar adecuadamente la estructura de los datos.
* El análisis jerárquico confirmó la consistencia del número de clusters.

---

## Visualizaciones

El proyecto incluye las siguientes visualizaciones:

* PCA (reducción dimensional)
* t-SNE (estructura no lineal)
* Método del codo
* Clusters con K-Means
* Clusters con DBSCAN
* Dendrograma (clustering jerárquico)

---

## Tecnologías utilizadas

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## Conclusión

Los resultados obtenidos evidencian que existen patrones claros de segmentación de clientes basados en ingresos y comportamiento de gasto.

K-Means demostró ser el modelo más consistente, respaldado por múltiples técnicas de validación, permitiendo obtener una segmentación interpretable y útil para la toma de decisiones.

---

## Autor

**Carolina Tapia Bahamonde**
Ingeniero Civil en Informática
