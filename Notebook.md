# Jupyter Notebook

Es el entregable **más importante** del proyecto (60 %). En él se explica todo el proceso de decisiones, desde la
presentación del problema hasta la publicación del modelo óptimo. El esqueleto está en
[`notebook/plantilla_proyecto.ipynb`](https://github.com/ucvia/dl26-proyecto/blob/main/notebook/plantilla_proyecto.ipynb)
y trae tres ayudas: la semilla a partir de la cédula, `registrar()` / `tabla_resultados()` para la tabla de
regímenes, y la celda de publicación con prueba de recarga.

## 1. Explicación del problema

- Qué se clasifica, cuáles son las clases, para qué serviría el modelo y para quién.
- Si es de su campo laboral, las limitaciones sobre el uso de los datos (implicaciones éticas: datos personales,
  datos médicos, sesgos en las etiquetas).
- **Por qué el modelo base es razonable**: con qué datos y para qué tarea fue preentrenado, y qué esperan que transfiera.

## 2. Análisis de los datos

Carguen el dataset desde el Hub y hagan el análisis exploratorio que corresponda a la modalidad:

- Tamaño de cada partición y **balance de clases** (un gráfico de barras, no una lista).
- Ejemplos de cada clase: imágenes de muestra, o textos con su longitud en tokens.
- Imágenes: resoluciones y canales. Texto: distribución de longitudes y fracción que se trunca con la longitud máxima elegida.
- Verificación de **fugas** (*leakage*): que no haya ejemplos repetidos entre entrenamiento y prueba.

## 3. Preprocesamiento

- El `processor` o `tokenizer` del modelo base define el preprocesamiento (tamaño, normalización, vocabulario):
  úsenlo y expliquen qué hace.
- Si no hay partición de validación, créenla con semilla fija (su cédula) y mantengan la de prueba intacta hasta el final.
- Describan cualquier aumento de datos.

## 4. Experimentos

Todos los regímenes se evalúan sobre **los mismos** conjuntos de validación y prueba, con la misma métrica principal
(exactitud, o **F1 macro** si las clases están desbalanceadas), registrando para cada uno el número de parámetros
entrenables y el tiempo de entrenamiento.

| # | Régimen | Qué es |
|---|---|---|
| 1 | **Baseline sin preentrenamiento** | Modelo pequeño desde cero: CNN de 2–3 bloques (imágenes) o TF-IDF + regresión logística (texto). Referencia de "cuánto se puede hacer sin transferir nada". |
| 2 | **Modelo base sin adaptar** (si aplica) | Cabeza compatible con la tarea o modo *zero-shot*. Si no aplica, explíquenlo y sigan. |
| 3 | **Feature extraction** | Backbone congelado; solo se entrena la cabeza nueva. Reporten cuántos parámetros se entrenan. |
| 4 | **Fine-tuning completo** | Todo descongelado, tasa de aprendizaje baja. Justifiquen tasa, épocas y criterio de parada usando **validación, nunca prueba**. |
| 5 | **Experimento adicional** (cuenta para α) | Curva de eficiencia de datos (10 %, 50 %, 100 %), descongelado gradual, comparación entre dos modelos base, o *catastrophic forgetting* al subir la tasa. |

## 5. Resultados y discusión

Presenten una **única tabla** con todos los regímenes, las curvas de entrenamiento y validación, la **matriz de
confusión** del mejor modelo y **ejemplos de errores**.

| Régimen | Params entren. | Tiempo | Val | Test |
|---|---:|---:|---:|---:|
| Baseline desde cero | … | … | … | … |
| Modelo base sin adaptar | 0 | 0 | … | … |
| Feature extraction | … | … | … | … |
| Fine-tuning completo | … | … | … | … |
| Experimento adicional | … | … | … | … |

La discusión es lo que más pesa: qué régimen ganó y por qué, cuánto costó cada punto de métrica en tiempo y
parámetros, qué clases se confunden y si tiene sentido, qué harían con más datos o más cómputo.
**Un resultado inesperado bien explicado vale más que uno bueno sin explicación.**

## 6. Modelo óptimo y publicación

- Definan por escrito el **criterio de optimalidad** (p. ej. la mejor métrica de validación, la mejor métrica por
  segundo de inferencia, o la mejor con menos de *N* parámetros) y elijan con él el modelo a publicar.
- La última celda lo sube al Hub con `push_to_hub` y verifica que se puede recargar con `from_pretrained`, tal como
  lo hará el API. Ver [[Modelo en el Hub]].

## Rúbrica (60 puntos, luego escalados)

| Criterio | Pts |
|---|---:|
| Problema bien definido; elección justificada del modelo base y del dataset | 6 |
| Análisis de datos pertinente a la modalidad; validación y prueba bien construidas | 8 |
| Baseline sin preentrenamiento correcto | 6 |
| Feature extraction y fine-tuning correctos (lo que se entrena es lo que se dice que se entrena) | 14 |
| Tabla de resultados completa, curvas, matriz de confusión, errores | 10 |
| Discusión: explica el porqué de los resultados, costos y límites | 12 |
| Reproducible: semilla, corre de principio a fin, publica y recarga el modelo | 4 |
| **Total** | **60** |

Ver también: [[Reglas y restricciones]] (reproducibilidad en Colab).
