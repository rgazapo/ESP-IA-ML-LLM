# Recursos opcionales

Usad solo los que desbloqueen una actividad. No es una lista de lectura obligatoria.

| Necesidad | Recurso sugerido | Uso |
| --- | --- | --- |
| Ejecutar Python sin instalar nada | [Google Colab](https://colab.research.google.com/) | Crear y ejecutar notebooks en el navegador. |
| Repasar Python para análisis | [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) | Consultar NumPy, pandas y visualización. |
| Primer modelo de ML | [scikit-learn: Getting Started](https://scikit-learn.org/stable/getting_started.html) | Seguir el flujo `fit` / `predict` / evaluación. |
| Conceptos de ML | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | Revisar lecciones concretas, no completar todo el curso. |
| Introducción a LLMs | [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) | Leer los capítulos iniciales sobre Transformers y uso de modelos. |
| Uso responsable | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Inspirar la tabla de riesgos y controles. |

## Dataset sugerido

Para las semanas 1 y 2 basta con un dataset pequeño y conocido. `load_iris()` de scikit-learn permite practicar sin descargar archivos. Si se prefiere un CSV, usar un dataset público no sensible y anotar su origen.

## Plantilla mínima de notebook

```python
import pandas as pd
from sklearn.datasets import load_iris

iris = load_iris(as_frame=True)
df = iris.frame
df.head()
```

La plantilla solo sirve para iniciar la exploración; el valor del ejercicio está en las observaciones y decisiones que documentéis.
