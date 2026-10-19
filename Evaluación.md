# Evaluación

La nota del proyecto es el promedio ponderado de sus tres componentes, multiplicado por un **coeficiente de calidad
α ∈ [0.8, 1.2]** que premia la claridad del informe, la creatividad de la solución y el cuidado del trabajo.

## Componentes

| Componente | Peso |
|---|---:|
| **Notebook (NB):** datos, experimentos de transfer learning y fine-tuning, análisis | 60 % |
| **Modelo en el Hub (HUB):** modelo publicado con su *model card* | 15 % |
| **Integración (INT):** API y aplicación de la plantilla corriendo con su modelo, textos adaptados, una extensión, `README` | 25 % |

## Nota final

```
Nota = min{ α · (0.60·NB + 0.15·HUB + 0.25·INT), 20 }
```

## Fechas

| Hito | Detalle |
|---|---|
| **Propuesta** | DD/MM/2026. Problema, modelo base y dataset elegidos, en medio párrafo por correo. No tiene nota, pero **sin aprobación de la propuesta no se corrige el proyecto**. |
| **Entrega** | DD/MM/2026, 23:59 (hora Caracas). |
| **Presentaciones** | DD/MM/2026. Diez minutos por proyecto, con demostración en vivo. |
| **Penalización** | 2 ptos/día de retraso, hasta un máximo de 5 días. Después, la nota es 0. |

> Las fechas exactas se publicarán en el enunciado definitivo.

## Qué suma a α

- Claridad del informe y del análisis.
- Creatividad: un dataset propio, un problema de su campo laboral, una comparación adicional bien hecha.
- El experimento adicional del notebook (ver [[Notebook]]) y la extensión de la integración (ver [[API y aplicación]]).

Ver también: [[Notebook]] (rúbrica detallada de los 60 puntos).
