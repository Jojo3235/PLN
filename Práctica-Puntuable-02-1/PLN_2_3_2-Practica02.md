# Práctica: Sistema de Detección de Plagio mediante TF-IDF

## Descripción del problema
Esta práctica simula el funcionamiento básico de sistemas como Turnitin o Copyscape, utilizando técnicas fundamentales de Procesamiento del Lenguaje Natural (PLN).

Desarrollar un sistema de detección de plagio basado en el modelo TF-IDF (Term Frequency-Inverse Document Frequency) que permita identificar similitudes textuales entre una frase de consulta y un corpus de documentos, calculando el grado de coincidencia mediante la similitud de coseno.

## Descripción del Dataset

Se proporciona un corpus de 75 documentos (`corpus_textos_autoria.txt`) con las siguientes características:

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único del documento |
| `contenido` | Texto completo del documento |
| `autor` | Identificador del autor (autor_a, autor_b, autor_c, autor_d) |
| `tipo_texto` | Estilo del texto (académico, literario, técnico) |

Los documentos abordan temáticas distintas y están escritos en distintos estilos para evaluar la capacidad del modelo de detectar similitudes conceptuales independientemente del estilo de redacción.

## Tareas a Realizar

### Tarea 1: Carga y Exploración de Datos (10%)
- Cargar el archivo CSV proporcionado
- Explorar la estructura del dataset
- Visualizar estadísticas básicas (longitud de textos, distribución por tipo)
- Realizar preprocesamiento básico si es necesario

### Tarea 2: Implementación del Modelo TF-IDF (10%)
- Implementar la vectorización TF-IDF utilizando scikit-learn
- Configurar parámetros apropiados (~~n-gramas~~, eliminación de stopwords)
- Generar la matriz TF-IDF del corpus
- Explicar la matriz resultante y su interpretación

### Tarea 3: Sistema de Detección de Plagio (20%)
- Crear una función que reciba una frase de consulta
- Vectorizar la consulta usando el mismo vocabulario del corpus
- Calcular la similitud de coseno entre la consulta y cada documento
- Retornar documentos ordenados por similitud con porcentajes

**OBSERVACIÓN** _Experimentar con diferentes rangos de similitud para determinar si la frase de consulta es un plagio o no._

### Tarea 4: Experimentación y Análisis (60%)
_Para el desarrollo de esta tarea se deberá escoger un mínimo de similitud entre la frase de consulta y los documentos originales y trabajar con él de manera consistente para todos los experimentos._

- Probar con al menos 5 frases diferentes:
  - Frases copiadas literalmente del corpus
  - Frases parafraseadas. Una frase parafraseada es la explicación de una idea o texto usando las propias palabras del autor, manteniendo el significado original pero sin copiar el texto literalmente. Introducir alguna palabra literal de la frase
  - Frases completamente originales
  - Frases que mezclen contenido de múltiples documentos
- Analizar los resultados y la efectividad del modelo.
- Realizar un informe completo de los resultados obtenidos. No te olvides de indicar en el informe cuál es el valor mínimo de similitud que has escogido para el estudio.

## Entregables

1. **Notebook Jupyter** (.ipynb) con:
   - Código completamente ejecutable y sin errores.
   - Comentarios explicativos en cada sección.
   - Un informe detallado e interpretado de los resultados obtenidos de la Tarea 4 (Experimentación y Análisis). Incluye aquí cualquier elemento que consideres de utilidad para tu evaluación (tablas, gráficas, texto explicativo, etc.).