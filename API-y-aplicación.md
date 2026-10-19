# API y aplicación (repositorio plantilla)

Para que el trabajo se concentre en el notebook, el API y la aplicación vienen **hechos** en el repositorio plantilla:
**<https://github.com/ucvia/dl26-proyecto>**. Hagan un *fork* y trabajen sobre él.

```
dl26-proyecto/
├── notebook/plantilla_proyecto.ipynb   # esqueleto del entregable principal
├── api/                                # FastAPI: carga SU modelo desde el Hub y sirve predicciones
│   ├── main.py                         #   GET /health · POST /predict/text · POST /predict/image
│   ├── inference.py                    #   carga del modelo (una sola vez) e inferencia
│   ├── schemas.py                      #   validación de entrada y estructura de error
│   └── tests/test_api.py               #   pruebas con el modelo simulado
├── cliente/                            # aplicación web con Reflex que consume el API
│   ├── rxconfig.py
│   └── cliente/cliente.py              #   estado, llamadas al API, interfaz
├── requirements.txt
├── .env.example                        # MODEL_ID, TASK, API_URL
└── Dockerfile                          # API lista para desplegar (opcional)
```

## Lo que viene hecho

### API con FastAPI (`api/`)

- Al arrancar carga **una sola vez** el modelo indicado en `MODEL_ID` desde el Hub (un `pipeline` de `transformers` en caché).
- `GET /health`: modelo, tarea, dispositivo y estado de carga. Si responde `"cargado": false`, el campo `detalle` dice por qué.
- `POST /predict/text` o `POST /predict/image`, según la variable `TASK`; solo responde la que coincide.
- Valida la entrada con `pydantic`. **Toda** respuesta de error tiene la misma forma:

  ```json
  {"error": {"codigo": "...", "mensaje": "..."}}
  ```

  | Situación | HTTP |
  |---|---:|
  | Validación | 422 |
  | Formato | 400 |
  | Modelo no cargado | 503 |
  | Fallo de inferencia | 500 |

- Pruebas con `pytest` que **simulan** el modelo y corren en segundos, y un `Dockerfile`.

### Aplicación con Reflex (`cliente/`)

- Una página en Python puro. Al cargar consulta `/health` y muestra el widget de la tarea (área de texto o carga de imagen).
- Envía la entrada al API por HTTP (`httpx`) y presenta la clase predicha con un **gráfico de barras de probabilidades**.
- Los errores del API se muestran en pantalla, sin caerse. **La aplicación nunca carga el modelo.**

### Notebook plantilla (`notebook/`)

Las secciones del enunciado, la semilla a partir de la cédula, `registrar()` / `tabla_resultados()` y la celda de
publicación y recarga del modelo. Ver [[Notebook]].

## Lo que deben hacer

1. Completar el [[Notebook]] y publicar el modelo ([[Modelo en el Hub]]).
2. **Conectar su modelo:** copiar `.env.example` a `.env` con su `MODEL_ID` y su `TASK`. Sin tocar código, el API y
   la app funcionan con su modelo; las pruebas del API deben pasar.
3. **Adaptar los textos de la app:** `TITULO` y `DESCRIPCION` en `cliente/cliente/cliente.py`, en lenguaje llano:
   qué hace el modelo, qué entradas acepta y qué no debe esperarse de él (las limitaciones de la model card).
4. **Al menos una extensión** propia, documentada en el `README`. Ideas, de menor a mayor:
   - ejemplos de entrada con un botón;
   - un interruptor que compare la predicción del **modelo base sin adaptar** con la del afinado sobre la misma
     entrada (la demostración más convincente de que el fine-tuning sirvió; requiere un segundo `MODEL_ID`);
   - un endpoint de predicción por lotes (`/predict/batch`);
   - desplegar el API con el `Dockerfile` o la app en un [Space de Hugging Face](https://huggingface.co/spaces).
5. **Dejar el `README` completo:** enlaces al modelo en el Hub y a la app si está desplegada, cómo correr todo, y la
   declaración de uso de IA generativa (ver [[Reglas y restricciones]]).

La integración es el **25 %** de la nota. Como el código base viene dado, se evalúa que lo entiendan: en la
presentación se puede preguntar por cualquier línea, incluidas las que no escribieron.

## Cómo correrlo

Requiere Python 3.11 o 3.12.

```bash
pip install -r requirements.txt
cp .env.example .env            # y editar MODEL_ID / TASK

# 1) pruebas del API (simulan el modelo, no descargan nada)
pytest api/tests -q

# 2) el API, desde la raíz del repositorio
uvicorn api.main:app --reload   # http://localhost:8000/docs

# 3) la app, en otra terminal
cd cliente
reflex run                      # http://localhost:3000
```

Variables de `.env`:

| Variable | Ejemplo | Uso |
|---|---|---|
| `MODEL_ID` | `usuario/mi-modelo` | Identificador del modelo afinado en el Hub |
| `TASK` | `text` o `image` | Tipo de clasificación que sirve el API |
| `API_URL` | `http://localhost:8000` | Dónde corre el API (lo usa la app) |

La primera llamada a `/health` tarda lo que tarde en descargarse el modelo; después queda en memoria. Causas comunes
de `"cargado": false`: identificador mal escrito, modelo privado sin token, o `TASK` que no corresponde al modelo.
