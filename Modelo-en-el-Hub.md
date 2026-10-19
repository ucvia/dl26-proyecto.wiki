# Modelo en el Hub y model card

El repositorio del modelo en el Hub de Hugging Face debe contener:

- Los **pesos** del modelo afinado.
- El **`processor`** o **`tokenizer`**.
- Un **`README.md`** (la *model card*).

## Contenido mínimo de la model card

- Modelo base y dataset usados, con enlaces al Hub.
- Preprocesamiento e hiperparámetros del fine-tuning (tasa de aprendizaje, épocas, batch, semilla).
- La tabla de resultados del [[Notebook]], con la métrica de prueba del modelo publicado.
- Uso previsto, limitaciones conocidas y posibles sesgos de los datos.
- Un fragmento de código de dos líneas que muestre cómo cargarlo y usarlo, por ejemplo:

```python
from transformers import pipeline
clf = pipeline("text-classification", model="usuario/mi-modelo")   # o "image-classification"
```

Las etiquetas del repositorio (`tags`: tarea, idioma, dataset) y la plantilla de model card se completan desde la
interfaz del Hub o con `huggingface_hub.ModelCard`.

## Relación con el API

El API carga **exactamente** este modelo por su identificador (`MODEL_ID` en `.env`). Ningún archivo de pesos viaja en
el repositorio de GitHub. Si el modelo no se puede recargar desde el Hub, el proyecto no se corrige
(ver [[Presentación y entrega]]).
