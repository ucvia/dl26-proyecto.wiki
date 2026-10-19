# Proyecto final — Transfer learning y fine-tuning con Hugging Face

**Redes Neuronales Profundas (UCV) · 2026** · Profesor: Fernando Crema García

Esta wiki resume el enunciado del proyecto final y explica cómo usar el repositorio plantilla
([ucvia/dl26-proyecto](https://github.com/ucvia/dl26-proyecto)).

## De qué se trata

En lugar de entrenar un modelo desde cero, el proyecto cierra el curso con lo que hoy se hace en la práctica:

1. Tomar un modelo preentrenado del [Hub de Hugging Face](https://huggingface.co/models).
2. Adaptarlo a un problema **distinto** de aquel para el que fue entrenado, mediante **transfer learning** y **fine-tuning**.
3. Medir con rigor cuánto aporta cada etapa.
4. Publicar el modelo resultante en el Hub con su *model card*.
5. Ponerlo en producción detrás de un API (FastAPI) consumido por una aplicación (Reflex).

La ingeniería (API, aplicación y esqueleto del notebook) **viene hecha** en el repositorio plantilla, para que el
trabajo se concentre en los experimentos y su análisis.

## Objetivos específicos

1. Elegir un problema de clasificación (imágenes, texto o audio) y un dataset público o propio que el modelo base
   **no haya visto** durante su preentrenamiento.
2. Adaptar un modelo preentrenado del Hub en tres regímenes: tal cual (si aplica), *feature extraction* (backbone
   congelado) y *fine-tuning* completo; compararlos entre sí y contra un *baseline* sin preentrenamiento.
3. Documentar todo el pipeline y el análisis de resultados en un Jupyter Notebook reproducible.
4. Publicar el modelo afinado en el Hub con su *model card*.
5. Poner el modelo en producción con el API y la aplicación del repositorio plantilla: conectarlos, adaptarlos y extenderlos.

## Páginas

| Página | Contenido |
|---|---|
| [[Evaluación]] | Pesos, fórmula de la nota, fechas y penalizaciones |
| [[Reglas y restricciones]] | Reproducibilidad, restricciones y uso de IA generativa |
| [[Elección del problema, modelo y datos]] | Criterios y combinaciones de ejemplo |
| [[Notebook]] | Secciones, experimentos, tabla de resultados y rúbrica |
| [[Modelo en el Hub]] | Qué debe contener el repositorio del modelo y su *model card* |
| [[API y aplicación]] | Qué trae la plantilla, qué deben hacer y cómo correrlo |
| [[Arquitectura]] | Diagrama de cómo se conectan los componentes |
| [[Presentación y entrega]] | Estructura de la presentación y qué se entrega |

## Flujo en una línea

```
Datos (Hub) → Notebook (Colab) → push_to_hub → Modelo en el Hub → from_pretrained → API (FastAPI) ⇄ App (Reflex) ⇄ usuario
```
