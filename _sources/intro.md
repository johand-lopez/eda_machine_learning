# EDA DE PROYECTO FINAL

### Introducción

En el marco de nuestra entrega, hemos realizado un Análisis Exploratorio de Datos (EDA) sobre un conjunto de datos detallado de estilo de vida y salud. El objetivo principal de este ejercicio es poder preparar los datos para lograr mas adelante construir un modelo para el,proyecto final, capaz de **predecir la probabilidad de que un individuo tenga una enfermedad** basándose en sus hábitos, métricas de salud, demografía e indicadores psicológicos.


### Índice

- **1. Regresión Logística para revisión de scores**
    - 1.1. Carga de datos  
    - 1.2. Exploración inicial de la estructura y datos faltantes  
    - 1.3. Verificación de imputación por KNN  
    - 1.4. Análisis de resultados  
- **2. Análisis Exploratorio de Datos (EDA)**
    - 2.1. Análisis de los datos  
    - 2.2. La columna objetivo (`target`)  
    - 2.3. Visualización de target  
    - 2.4. Variables numéricas vs. target  
    - 2.5. Comparación de distribución  
    - 2.6. Correlación  
    - 2.7. Conclusión del Análisis Exploratorio de Datos

### Descripción del Dataset

El conjunto de datos que utilizamos contiene información de **100,000 individuos** a través de **48 variables**. Estas variables abarcan una amplia gama de información, incluyendo:

-   **Métricas Biométricas:** Edad, IMC, presión arterial, colesterol, glucosa, etc.
-   **Hábitos de Estilo de Vida:** Horas de sueño, tipo de dieta, consumo de alcohol, tiempo de pantalla, etc.
-   **Factores Demográficos y Psicológicos:** Género, nivel de estrés, puntuación de salud mental, ingresos, etc.

La variable objetivo (target) es de tipo binario, indicando si un individuo está sano ("healthy") o enfermo ("diseased").


### Integrantes

-   Johan David Diaz Lopez
-   Luis David Peñaranda Perez
-   Miguel Ange Lugo Cozzarelli
-   Hector David Sanjuan Fabregas

```{tableofcontents}
```
