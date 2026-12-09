# Plan semanal

Cada semana contiene cuatro bloques de 45 minutos. Hacedlos en días distintos si es posible. El cuarto bloque consolida, no añade teoría pesada.

## Semana 1 - Python, notebooks y datos (11-17 de diciembre)

**Pregunta guía:** ¿puedo abrir un conjunto de datos, entender qué contiene y comunicar tres hallazgos?

| Bloque | Actividad | Resultado esperado |
| --- | --- | --- |
| 1 | Preparar entorno: Python y Jupyter o Google Colab. Crear un notebook y ejecutar variables, listas, diccionarios, `if` y un bucle. | Un notebook ejecutable. |
| 2 | Cargar un CSV pequeño con `pandas`. Usar `head()`, `shape`, `columns`, `info()` y `describe()`. | Tabla con tamaño, tipos y resumen numérico. |
| 3 | Revisar ausentes y duplicados; calcular una media, mediana y una agrupación con `groupby`. Hacer un gráfico simple. | Un gráfico y dos observaciones escritas. |
| 4 | Escribir una nota de 5-8 líneas: qué pregunta responde el dataset, qué limitación tiene y qué dato faltaría. | `entregables/semana-1_exploracion.ipynb` o enlace a Colab. |

**Mínimos que conviene entender:** fila/columna, tipo de dato, valor ausente, variable objetivo, distribución y sesgo de los datos.

**Rúbrica (0-2 por criterio):** ejecución reproducible; exploración correcta; interpretación propia; nota sobre limitaciones. Objetivo: 6/8.

## Semana 2 - Flujo de Machine Learning (18-24 de diciembre)

**Pregunta guía:** ¿sé entrenar un modelo base y no confundir una buena métrica con una buena solución?

| Bloque | Actividad | Resultado esperado |
| --- | --- | --- |
| 1 | Elegir un dataset pequeño de clasificación (por ejemplo, iris o pasajeros del Titanic). Identificar `X` (variables) e `y` (objetivo). | Esquema de problema: entrada, salida y utilidad. |
| 2 | Separar entrenamiento y prueba. Entrenar una regresión logística o árbol de decisión con scikit-learn. | Predicciones sobre el conjunto de prueba. |
| 3 | Calcular accuracy, precision, recall y F1. Mirar una matriz de confusión. | Tabla de métricas y matriz. |
| 4 | Comparar el modelo con una regla base simple. Escribir cuándo sería peligroso usarlo. | `entregables/semana-2_modelo_base.ipynb` y comentario de 6 líneas. |

**Mínimos que conviene entender:** supervisado/no supervisado; clasificación/regresión; entrenamiento, validación y prueba; generalización; sobreajuste; métrica y coste del error.

**Rúbrica:** separación sin fuga de datos; métrica calculada correctamente; explicación de un error; límite o sesgo identificado. Objetivo: 6/8.

## Semana 3 - LLMs y prompting (25-31 de diciembre)

**Pregunta guía:** ¿puedo pedir una tarea concreta a un LLM, comprobar su respuesta y explicar sus límites?

| Bloque | Actividad | Resultado esperado |
| --- | --- | --- |
| 1 | Leer una introducción breve a tokens, embeddings, atención y Transformer. Explicarlos en una frase propia cada uno. | Glosario de cuatro frases. |
| 2 | Diseñar un prompt para resumir, clasificar o extraer información de un texto corto. Incluir rol, tarea, contexto, formato y criterio de calidad. | Prompt versión 1. |
| 3 | Probar tres variantes: zero-shot, con ejemplo (few-shot) y con una restricción de formato. Comparar resultados. | Tabla de comparación. |
| 4 | Detectar una afirmación dudosa o inventada. Definir cómo la verificaríais y reescribir el prompt para pedir incertidumbre y fuentes. | `entregables/semana-3_prompts.md`. |

**Mínimos que conviene entender:** un LLM predice texto probable; token no equivale siempre a palabra; embedding representa similitud; la respuesta debe verificarse; *prompting* no sustituye datos ni evaluación.

**Rúbrica:** prompt completo; comparación real de variantes; criterio explícito de calidad; verificación o reconocimiento de incertidumbre. Objetivo: 6/8.

## Semana 4 - RAG, integración y uso responsable (1-7 de enero)

**Pregunta guía:** ¿puedo dibujar un caso de uso realista sin prometer que el modelo “lo sabe todo”?

| Bloque | Actividad | Resultado esperado |
| --- | --- | --- |
| 1 | Elegir un caso de uso cercano: asistente de normativa, clasificación de consultas, resumen de expedientes o búsqueda documental. Delimitar usuario, decisión y beneficio. | Ficha de una página. |
| 2 | Dibujar el flujo: usuario → aplicación → recuperación de documentos → LLM → respuesta con fuentes. Explicar la diferencia entre RAG y fine-tuning. | Diagrama sencillo y dos párrafos. |
| 3 | Identificar tres riesgos: privacidad, alucinación, sesgo, seguridad, coste o dependencia. Asignar un control concreto a cada uno. | Tabla riesgo-control. |
| 4 | Definir cinco ejemplos de prueba, incluida una pregunta que deba rechazar o escalar a una persona. | `entregables/semana-4_caso_de_uso.md`. |

**Mínimos que conviene entender:** API, credencial, contexto, recuperación, base vectorial, RAG, fuente/cita, guardarraíl, revisión humana, trazabilidad.

**Rúbrica:** problema acotado; flujo coherente; riesgos con controles accionables; pruebas que incluyen fallos. Objetivo: 6/8.

## Cierre - Repaso y orientación (8-9 de enero)

1. Completar la autoevaluación de [progreso.md](progreso.md).
2. Elegir el entregable más débil y dedicar 45 minutos a corregirlo.
3. Formular tres dudas concretas para llevar al curso: una de datos/ML, una de LLMs y una de integración o gobernanza.
4. Escribir un mapa personal de una página: «lo que ya sé hacer», «lo que entiendo a medias» y «lo que necesito aprender».

No hace falta instalar servicios cloud ni pagar APIs para esta preparación. Si se usan LLMs, no introducir datos personales, confidenciales ni documentos de trabajo no autorizados.
