# Arquitectura: diagrama de interacción

```mermaid
flowchart LR
    datos["<b>Datos</b><br/>Hub de Hugging Face<br/><code>load_dataset</code>"]
    nb["<b>Notebook (Colab)</b><br/>baseline, feature extraction,<br/>fine-tuning, análisis"]
    hub["<b>Hub de Hugging Face</b><br/>modelo afinado<br/>+ model card"]
    api["<b>API (FastAPI)</b><br/><code>GET /health</code><br/><code>POST /predict</code>"]
    app["<b>App (Reflex)</b><br/>entrada del usuario,<br/>predicción y probabilidades"]
    usuario((usuario))

    datos --> nb
    nb -- "push_to_hub" --> hub
    hub -- "from_pretrained<br/>(al arrancar)" --> api
    api <-- "HTTP / JSON<br/>o estructura de error" --> app
    app <--> usuario
```

- **Notebook:** semilla = cédula; corre de principio a fin. Carga los datos desde el Hub, entrena y compara los
  regímenes y publica el modelo óptimo con su model card.
- **API:** carga ese mismo modelo desde el Hub **una sola vez** al arrancar y expone un método de predicción. Valida
  la entrada; nunca cae: si algo falla responde con una estructura de error que la aplicación entiende.
- **App:** es la única que habla con el usuario: recoge la entrada, llama al API por HTTP y muestra la predicción con
  sus probabilidades.

El modelo **no** viaja en el repositorio: vive en el Hub, y tanto el notebook como el API lo referencian por su
identificador. Ver [[API y aplicación]] y [[Modelo en el Hub]].
