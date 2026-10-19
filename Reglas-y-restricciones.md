# Reglas y restricciones

## Reproducibilidad

La prioridad es el notebook donde se comparan los regímenes de adaptación. Para que el grupo docente reproduzca sus resultados:

1. Asignen al comienzo del notebook, como semilla de todos los generadores aleatorios, su **cédula de identidad**.
2. El notebook se corre en **Google Colab de principio a fin sin intervención**, en **menos de 30 minutos con una GPU T4**.
   Los datos se cargan desde el Hub (`load_dataset`) o desde una URL pública; **no puede depender de archivos locales**.
   Con un dataset propio, la vía recomendada es subirlo al Hub como dataset (ante dudas, contacten al grupo docente).
3. El `requirements.txt` del repositorio lleva las **versiones exactas** con las que probaron el proyecto.
4. El modelo que carga el API es **el mismo** que publicaron en el Hub: ningún archivo de pesos viaja dentro del repositorio.

## Restricciones

1. El problema debe ser **distinto** del preentrenamiento del modelo base. Un ViT de ImageNet clasificando un
   subconjunto de ImageNet no es transfer learning.
2. El modelo base debe venir del Hub de Hugging Face y cargarse con `from_pretrained`. Se recomiendan modelos
   *base* o *small*: el objetivo es la metodología, no el tamaño.
3. Se deben entrenar y comparar **como mínimo** el baseline sin preentrenamiento, el régimen de *feature extraction*
   y el de *fine-tuning* completo, con los mismos datos de validación y prueba.
4. El notebook debe usar adecuadamente los encabezados (`#`), separando cada nivel según la sección.
5. Asuman que el notebook lo lee una persona del equipo de toma de decisiones de una empresa, con conocimiento previo
   de aprendizaje automático. La explicación teórica debe ser mínima; **el análisis de resultados es lo más importante**.
   Justifiquen cada decisión. **No hay soluciones únicas.**
6. La creatividad forma parte de la evaluación de α.
7. De usar un dataset de Kaggle o del Hub, **no se pueden usar soluciones que provea la plataforma** ni modelos ya
   afinados para ese mismo dataset. Revisar soluciones de terceros está bien, pero la solución debe ser producto de
   **su** trabajo. Plagios se penalizan con nota mínima.
8. Se incentiva la colaboración según el **código de honor** de la materia; las copias se penalizan con nota mínima.

## Uso de inteligencia artificial generativa

| | Permitido | Condiciones |
|---|---|---|
| **Código** (extensiones del API y la app, funciones auxiliares del notebook) | ✅ Sí | Declararlo en el `README` (herramienta y propósito por componente) y **comentar** el código generado para demostrar que lo entienden. |
| **Análisis de datos y discusión de resultados** | ❌ No | Deben ser redacción propia. |

Texto o código generado sin declarar, sin modificar o sin comentar implica la **nota mínima en el componente
correspondiente**. En la presentación se puede preguntar por cualquier línea del proyecto.
