# Programa: Machine Learning e Inteligencia Artificial Generativa

> Transcripción estructurada del documento fuente. Se han conservado las cifras y formulaciones originales; al final se señalan las discrepancias internas que conviene confirmar antes de usar el programa como versión definitiva.

## Memoria técnica

Este anexo especifica la oferta de colaboración propuesta por el Grupo de Internet de Nueva Generación (GING) de la Universidad Politécnica de Madrid (UPM) a la Fundación para Internacionalización de las Administraciones Públicas, F.S.P. (FIAP), en el marco del proyecto **Cuba Digital: apoyo a la función pública para la modernización de la economía de Cuba**.

### Introducción

El grupo de investigación Internet de Nueva Generación (UPM-GING) participa en el proyecto en nombre de la UPM. Cuenta con más de 30 investigadores a tiempo completo y experiencia en proyectos europeos y nacionales, así como en computación en la nube, OpenStack, Kubernetes, FIWARE, gestión de identidades, blockchain, inteligencia artificial, lagos de datos, arquitectura de inyección de datos, bases de datos distribuidas, plataformas, grafos sociales y algoritmos de recomendación.

En el ámbito académico, imparte asignaturas de grado y máster sobre Big Data, nube (aplicaciones e infraestructuras), ingeniería web (arquitectura y desarrollo de aplicaciones distribuidas) y desarrollo de aplicaciones móviles nativas e híbridas. Actualmente colabora en el diseño e implementación de los espacios de datos GAIA-X.

## Objetivo y condiciones del curso

El convenio tiene como objetivo impartir formación en Machine Learning e Inteligencia Artificial Generativa.

| Aspecto | Detalle |
| --- | --- |
| Perfil de asistentes | Postgraduados y/o ingenieros del ámbito TIC: computación, telecomunicación, industriales, etc. |
| Modalidad | Presencial, ETSI de Telecomunicación (ETSIT), Avda. Complutense 30, Madrid 28040, España. |
| Cupo | 10 a 15 participantes. |
| Cronograma | Último trimestre de 2026; fechas por confirmar. Sesiones diarias de 4 h: 2 h de aula por la mañana y 2 h de laboratorio por la tarde. Las fechas podrán retrasarse por acuerdo de las partes. |
| Aulario | GING reservará las aulas y el laboratorio necesarios. |
| Jornada de bienvenida | Primer día, a las 10:00. Visita a ETSIT, recursos disponibles (biblioteca, cafetería, aulas y laboratorios) y presentación de profesorado y participantes. |
| Horario | Aula A.141, 11:00 a 13:00; laboratorio A.127-4, 15:00 a 17:00. |

El equipo de trabajo y las tareas podrán adaptarse a las circunstancias de ejecución, previo acuerdo de ambas partes.

## Equipo de trabajo

El responsable del proyecto por parte de GING es el Dr. Gonzalo Martínez Ruiz de Arcaute, responsable de análisis, asesoramiento técnico y gestión del proyecto, con dedicación parcial.

| Docente | Dedicación |
| --- | ---: |
| Gonzalo Martínez Ruiz de Arcaute, profesor UPM | 14 h |
| Javier Conde Díaz, profesor UPM | 14 h |
| Carlos Arriaga Prieto, colaborador docente UPM | 12 h |
| Pedro Reviriego Vasallo, profesor UPM | 10 h |

El profesorado de UPM tiene experiencia en entrenamiento de modelos de Machine Learning, integración de sistemas basados en Grandes Modelos de Lenguaje (LLMs) y docencia de grado, postgrado, máster y doctorado.

## Presupuesto

El presupuesto para la impartición es de **25.000,00 €**. La formación en dependencias de la UPM está exenta de IVA.

## Guía docente

Carga total indicada: **50 h**.

| Módulo | Carga |
| --- | ---: |
| 1. Introducción al Machine Learning | 20 h |
| 2. Grandes Modelos de Lenguaje (LLMs) | 20 h |
| 3. Integración de la IA en aplicaciones reales | 10 h |

### Medios materiales

- **Acceso a internet:** descarga de software, licencias, acceso a información, repositorios de código y datasets.
- **Máquinas:** ordenadores Mac M1 y M2 con 16 GB de memoria y equipos Linux con 32 GB de memoria.

## Temario detallado

### 1. Introducción al Machine Learning (20 h)

#### Descripción

Módulo de fundamentos teóricos y prácticos para comprender cómo los modelos aprenden a partir de datos. No requiere conocimientos previos de Machine Learning, aunque se recomienda familiaridad con Python y nociones básicas de álgebra lineal y estadística.

El objetivo es comprender los paradigmas de aprendizaje automático e implementar, entrenar y evaluar algoritmos clásicos de ML con Python, scikit-learn, NumPy y pandas. Incluye aprendizaje supervisado, no supervisado y por refuerzo; ciclo de vida de un proyecto de ML; y una introducción al Deep Learning, redes neuronales artificiales, CNN, RNN, TensorFlow y PyTorch.

#### Temario y cronograma

1. **Introducción al Machine Learning (6 h)**
   - Conceptos básicos: tipos de datos, modelos, entrenamiento y generalización.
   - Tipos de aprendizaje: supervisado, no supervisado y por refuerzo.
   - Ciclo de vida de un proyecto de ML.
   - Herramientas y entorno: Python, NumPy y pandas.
   - Práctica: gestión de dataframes con pandas y NumPy.
2. **Limpieza y preparación de datos (4 h)**
   - Análisis exploratorio de datos (EDA).
   - Valores ausentes y *outliers*.
   - Normalización, escalado y codificación de variables.
   - Conjuntos de entrenamiento, validación y prueba.
   - Práctica: limpieza y exploración de un dataset.
3. **Algoritmos clásicos de ML (6 h)**
   - Regresión lineal y logística.
   - Árboles de decisión y Random Forest.
   - Support Vector Machines (SVM).
   - K-means y *clustering*.
   - Práctica: clasificación y regresión sobre datasets reales.
4. **Deep Learning (4 h)**
   - Redes neuronales artificiales: perceptrón multicapa (MLP).
   - Redes neuronales convolucionales (CNN) para imagen.
   - Redes neuronales recurrentes (RNN) para secuencias.
   - Introducción a TensorFlow (Jax) y PyTorch.
   - Práctica: entrenamiento de una red neuronal en Python.

### 2. Grandes Modelos de Lenguaje (LLMs) (20 h)

#### Descripción

Módulo sobre Grandes Modelos de Lenguaje, desde sus fundamentos hasta la generación de texto y código, chatbots, asistentes virtuales, *fine-tuning* y generación aumentada por recuperación (RAG). Los participantes estudiarán la arquitectura Transformer, el entrenamiento y escalado de modelos, el uso de APIs públicas y la adaptación de modelos preentrenados.

Combina mecanismos internos (atención, tokenización, preentrenamiento y ajuste fino) con prácticas usando Hugging Face, OpenAI y otros proveedores. También cubre evaluación cuantitativa (BLEU, ROUGE, *perplexity*) y cualitativa mediante Arenas y LLM-as-a-judge.

#### Temario y cronograma

5. **Introducción a los LLM (4 h)**
   - Modelos de lenguaje: probabilidad y generación de texto.
   - Tokenización y representación del lenguaje.
   - Arquitectura Transformer.
   - Embeddings, codificador y decodificador.
   - GPT, LLaMA, Mistral, Gemini y Claude.
   - Entrenamiento y escalabilidad: datos, cómputo y parámetros.
   - Práctica: embeddings y espacio latente.
6. **Aplicaciones de IA generativa (6 h)**
   - Generación de texto: *prompting*, temperatura, logprobs y *batch size*.
   - *Prompt engineering*: zero-shot, few-shot y chain-of-thought.
   - Generación de código: herramientas y casos de uso (GitHub Copilot, Claude Code).
   - Chatbots y asistentes: diseño de conversaciones y gestión de contexto.
   - Práctica: asistente conversacional con LLM.
7. **Fine-tuning y RAG (4 h)**
   - *Fine-tuning* supervisado.
   - PEFT: LoRA y QLoRA.
   - *Fine-tuning* por aprendizaje por refuerzo: GRPO.
   - RAG: arquitectura y componentes.
   - Bases de datos vectoriales.
   - Pipeline RAG sobre documentos propios.
   - Práctica: RAG sobre un dominio específico.
8. **Evaluación de modelos (6 h)**
   - Métricas de ML: accuracy, precision, recall y F1.
   - Evaluación humana y LLM-as-a-judge.
   - Benchmarks: MMLU, HellaSwag y HumanEval.
   - Detección y mitigación de alucinaciones.
   - Guardarraíles y mecanismos de seguridad.
   - Práctica: diseño, ejecución y evaluación de benchmark.

### 3. Integración de la IA en aplicaciones reales (10 h)

#### Descripción

Módulo práctico para llevar modelos de ML y LLMs a producción: integración mediante APIs de OpenAI, Hugging Face y Azure AI; despliegue en servidores dedicados y nube; escalabilidad, monitorización, ética, seguridad y gobernanza.

Los participantes diseñarán arquitecturas de integración, gestionarán credenciales y costes de API, construirán *backends* sencillos y desplegarán soluciones en AWS, Azure o Google Cloud. También se abordan sesgos, privacidad, seguridad y regulación de la IA generativa.

#### Temario y cronograma

9. **Integración en aplicaciones reales (4 h)**
   - APIs: OpenAI, Hugging Face y Azure AI.
   - MCP y Skills para interconectar LLMs con sistemas externos.
   - Práctica: integración de un LLM con herramientas externas mediante Skills y MCP.
10. **Ética y gobernanza en IA (2 h)**
   - Sesgos en ML y LLMs: origen, detección y mitigación.
   - Seguridad y privacidad: protección de datos y guardarraíles.
   - EU AI Act y directrices de UNESCO y OCDE.
   - IA responsable: transparencia, explicabilidad y determinismo.
11. **Despliegue en la nube (4 h)**
   - Introducción a MLOps.
   - AWS, Azure ML y Google Vertex AI.
   - Despliegue en centros de datos propios.
   - Escalabilidad, latencia y optimización de costes: *batch size* y cuantización.
   - Práctica: despliegue de un modelo en centro de datos.

## Observaciones para validación

- La distribución de módulos y el desglose detallado suman 50 h (20 + 20 + 10).
- Las descripciones narrativas de los módulos mencionan 16 h, 16 h y 8 h, respectivamente; no coinciden con el desglose ni con las 50 h declaradas.
- La suma de horas docentes asignadas es 50 h (14 + 14 + 12 + 10).
- En el documento fuente aparece «TensorFlow (Jax)»; se ha mantenido esa formulación, aunque puede requerir revisión técnica.
