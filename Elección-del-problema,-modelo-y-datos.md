# Elección del problema, el modelo y los datos

La combinación **problema–modelo–dataset** es la primera decisión del proyecto y la que se aprueba en la propuesta.

## Criterios

1. **Modalidad.** Imágenes o texto son las opciones recomendadas; audio es posible pero más exigente en
   preprocesamiento y cómputo.
2. **Tamaño.** Entre **1 000 y 20 000** ejemplos etiquetados. Con menos, los resultados son ruido; con más, el
   fine-tuning no cabe en los 30 minutos de Colab. Si el dataset es más grande, usen un subconjunto fijo y justifíquenlo.
3. **Distancia al preentrenamiento.** Cuanto más distinto sea el problema del preentrenamiento del modelo base, más
   interesante es la comparación entre regímenes. Hojas enfermas, radiografías o fotos de productos están lejos de
   ImageNet; gatos y perros, no.

## Combinaciones de ejemplo

Son sugerencias: verifiquen que siguen disponibles en el Hub y, si eligen otra, mejor.

| Modalidad | Modelo base | Dataset de ejemplo |
|---|---|---|
| **Imágenes** | [`microsoft/resnet-50`](https://huggingface.co/microsoft/resnet-50) · [`google/vit-base-patch16-224-in21k`](https://huggingface.co/google/vit-base-patch16-224-in21k) · [`facebook/convnext-tiny-224`](https://huggingface.co/facebook/convnext-tiny-224) | [`AI-Lab-Makerere/beans`](https://huggingface.co/datasets/AI-Lab-Makerere/beans) · [`ethz/food101`](https://huggingface.co/datasets/ethz/food101) (subconjunto) · [`uoft-cs/cifar100`](https://huggingface.co/datasets/uoft-cs/cifar100) · un dataset propio subido al Hub |
| **Texto** | [`dccuchile/bert-base-spanish-wwm-uncased`](https://huggingface.co/dccuchile/bert-base-spanish-wwm-uncased) (BETO) · [`distilbert/distilbert-base-multilingual-cased`](https://huggingface.co/distilbert/distilbert-base-multilingual-cased) · [`PlanTL-GOB-ES/roberta-base-bne`](https://huggingface.co/PlanTL-GOB-ES/roberta-base-bne) | [`cardiffnlp/tweet_sentiment_multilingual`](https://huggingface.co/datasets/cardiffnlp/tweet_sentiment_multilingual) (configuración `spanish`) · [`cardiffnlp/tweet_eval`](https://huggingface.co/datasets/cardiffnlp/tweet_eval) · [`stanfordnlp/imdb`](https://huggingface.co/datasets/stanfordnlp/imdb) · reseñas o tickets propios |
| **Audio** (avanzado) | [`facebook/wav2vec2-base`](https://huggingface.co/facebook/wav2vec2-base) · [`openai/whisper-tiny`](https://huggingface.co/openai/whisper-tiny) | [`google/speech_commands`](https://huggingface.co/datasets/google/speech_commands) (subconjunto de palabras) |

> El API de la plantilla sirve clasificación de **texto** e **imágenes** (`TASK=text` o `TASK=image`). Quien elija
> audio deberá extender el API y la aplicación.

## La propuesta

Medio párrafo por correo con el problema, el modelo base y el dataset. No tiene nota, pero **sin propuesta aprobada
no se corrige el proyecto** (ver [[Evaluación]]).
