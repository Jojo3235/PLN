# Tema 2.3.2 TF-IDF. Práctica 1: Sistema de Recuperación de Información con TF-IDF

## Descripción del Problema
Has sido contratado por una biblioteca digital que necesita implementar un sistema de búsqueda para su colección de artículos científicos. EL sistema debe contemplar que los usuarios realicen consultas en lenguaje natural y para recibir los documentos más relevantes ordenados por puntuación de similitud.

## Tareas a Realizar
A continuación se detallan las tareas a realizar para completar la práctica.
Algunas observaciones:
- Unicamente se podrán utilizar DataFrames de Pandas para mejorar la visualización de resultados y no para la carga de documentos o procesado de los mismos.

### 1. Preprocesamiento del Corpus (2,5 puntos)
- Cargar el dataset `articulos_cientificos.csv`.
- Implementar limpieza de texto: eliminación de caracteres especiales, conversión a minúsculas.
- Aplicar tokenización y eliminación de palabras vacías (stopwords) en español.
- Aplicar lemmatización.

### 2. Construcción de la Matriz TF-IDF (3,5 puntos)
- Construir la matriz TF-IDF completa para todo el corpus por medio de la librería Scikit-Learn (TfidfVectorizer).
- Mostrar las 10 palabras con mayor peso TF-IDF para 3 documentos seleccionados. En este punto se pueden utilizar DataFrames de Pandas si se considera oportuno.

### 3. Sistema de Consultas (2,5 puntos)
- Implementar una función que procese consultas del usuario con el mismo preprocesamiento.
- Calcular el vector TF-IDF de la consulta.
- Calcular la similitud coseno entre la consulta y todos los documentos.
- Devolver los 10 documentos más similares con sus puntuaciones.

### 4. Evaluación del Sistema (1,5 puntos)
- Probar el sistema con estas dos consultas por palabras clave (que son sinónimas):
    1. "machine learning"
    2. "aprendizaje automático"
- Para cada consulta, analizar cualitativamente si los resultados tienen sentido.
- ¿Qué está pasando?
- Identificar posibles limitaciones del enfoque TF-IDF observadas en los resultados.

## Entregables
- Jupyter Notebook comentando con tus propias palabras cada uno de los pasos que se proponen en la práctica.