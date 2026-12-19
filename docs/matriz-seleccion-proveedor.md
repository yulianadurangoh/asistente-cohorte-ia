# Matriz de selección de proveedor

## Opciones comparadas

1. **Intermediario (OpenRouter, modelos gratuitos):** muchos modelos con una sola API key.
2. **Proveedor directo comercial de frontera:** el modelo más capaz, pagando por uso.
3. **Modelo abierto local:** se ejecuta en un equipo propio y los datos no salen.

## Criterios y pesos

El asistente maneja preguntas de coders, así que la privacidad pesa más.

| Criterio | Peso |
|---|---|
| Privacidad | 0.35 |
| Calidad | 0.25 |
| Costo | 0.25 |
| Latencia | 0.15 |

## Matriz (puntaje de 1 a 5)

| Opción | Privacidad (0.35) | Calidad (0.25) | Costo (0.25) | Latencia (0.15) | Total |
|---|---|---|---|---|---|
| Intermediario (OpenRouter) | 3 | 3 | 5 | 3 | **3.50** |
| Proveedor directo comercial | 3 | 5 | 2 | 4 | **3.40** |
| Modelo abierto local | 5 | 2 | 3 | 2 | **3.30** |

Total = suma de (puntaje × peso).

## Elección y justificación

Se elige **OpenRouter** (3.50):
- Es gratis, algo clave para un proyecto de estudiantes.
- Permite probar y cambiar de modelo sin cambiar el código.
- La calidad alcanza, porque las respuestas salen de la información de la cohorte que va en las instrucciones.
- Para bajar el riesgo de privacidad, los correos, celulares y documentos se ocultan antes de enviarse.

El proveedor directo tiene mejor calidad, pero cuesta más. El modelo local protege más los datos, pero necesita un equipo propio y no funciona con la app publicada en Lovable.

## Probar con el mismo caso

Las tres opciones se prueban con el mismo prompt y los mismos cinco casos: sesión de IA, entrega del proyecto, pregunta fuera de tema, pregunta sobre notas y un mensaje con un dato personal.