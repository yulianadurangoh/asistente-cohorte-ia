# Flujo de interacción · Asistente de la Cohorte

**Entregable semana 1:** Taller de experiencia de usuario para una aplicación con IA
**Maqueta navegable:** páginas HTML separadas + `css/estilos.css`, sin JavaScript y sin modelo conectado (las respuestas son de ejemplo). Se empieza por `index.html`.

## 1. Idea de la aplicación

Un asistente con IA para estudiantes de la cohorte que responde dudas sobre **calendario, sesiones y entregas** usando los documentos oficiales de la cohorte. Parte de una idea clave: un LLM puede alucinar, cambiar de respuesta o no saber algo. Por eso la interfaz no lo oculta, sino que ayuda al usuario a **entender, verificar y corregir**.

**Usuario principal:** estudiante de la cohorte que necesita una fecha o un dato rápido.
**Tarea principal:** «Averiguar cuándo es la sesión de IA» o «cuándo se entrega el proyecto».

## 2. El recorrido de una pregunta

| Paso | Qué ve el usuario | Decisión de diseño |
|---|---|---|
| 1. Consulta | Un campo claro con el ejemplo «Ej.: ¿Cuándo es la sesión de IA?» y tarjetas de sugerencias. | El ejemplo enseña qué tipo de pregunta funciona. |
| 2. Espera | Mensaje «⏳ Pensando… estoy buscando en el calendario de la cohorte». A los 2 segundos pasa sola a la respuesta. | Nadie cree que la app se colgó. |
| 3. Respuesta | Frase principal en negrita con el dato, y una lista corta con detalles (modalidad, qué preparar). | Formato corto y legible, siempre igual: dato principal + 2 viñetas. |
| 4. Fuente | Línea «📄 Fuente: Calendario de la cohorte» con enlace a `fuente.html`, donde se ve el documento y su fecha de actualización. | Pasa de «confía en mí» a «compruébalo tú». En el Trayecto 4 la fuente vendrá de RAG. |
| 5. Error o «no sé» | Mensaje honesto («No encontré eso en los documentos…») con salidas: reformular, probar un ejemplo o hablar con una persona. | La IA prefiere decir «no sé» antes que inventar. Siempre hay una salida. |

## 3. Diagrama del flujo

```
            ┌──────────────────────────┐
            │  VACÍO: bienvenida +     │
            │  sugerencias + aviso IA  │
            └────────────┬─────────────┘
                         │ escribe o toca una sugerencia
                         ▼
            ┌──────────────────────────┐
            │  CARGANDO: «Pensando…»   │
            └────────────┬─────────────┘
         ┌───────────────┼────────────────┬───────────────────┐
         ▼               ▼                ▼                   ▼
 ┌──────────────┐ ┌──────────────┐ ┌───────────────┐ ┌──────────────────┐
 │ RESPUESTA    │ │ «NO SÉ»      │ │ TEMA DELICADO │ │ ERROR servicio   │
 │ + fuente     │ │ reformular / │ │ (notas, salud,│ │ mensaje claro +  │
 │ 👎 incorrecto│ │ hablar con   │ │ decisiones)   │ │ ↻ Reintentar     │
 └──────┬───────┘ │ una persona  │ │ → derivar a   │ └────────┬─────────┘
        │ 👎      └──────┬───────┘ │ coach / clan  │          │ reintentar
        └───────────────►│         └───────┬───────┘          └──► CARGANDO
                         ▼                 ▼
               ┌────────────────────────────────┐
               │ CONTROL HUMANO: «Hablar con un │
               │ coach» o canal del clan        │
               └────────────────────────────────┘
```

## 4. Los estados de la interfaz

Cada estado es una página HTML. El menú oscuro de arriba («Menú de la maqueta») permite saltar a cualquiera.

| Estado | Archivo |
|---|---|
| Vacío | `index.html` |
| Cargando | `cargando.html` y `cargando-proyecto.html` |
| Respuesta con fuente | `respuesta.html` y `respuesta-proyecto.html` |
| Documento fuente | `fuente.html` |
| Error | `error.html` |
| No sé | `no-se.html` |
| Tema delicado | `delicado.html` |
| Hablar con un coach | `coach.html` y `coach-enviado.html` |

1. **Vacío:** antes de la primera pregunta. Título «¿En qué te ayudo hoy?» y cuatro sugerencias: sesión de IA, entrega del proyecto, una pregunta fuera de tema (lleva al «no sé») y una sobre notas (lleva a tema delicado).
2. **Cargando:** mensaje «⏳ Pensando…» que a los 2 segundos lleva a la respuesta.
3. **Respuesta:** con su fuente y enlace, y botones «Hacer otra pregunta», «👎 No es correcto» y «Preguntar a un coach».
4. **Error:** si el servicio falla, «No pude responder ahora. Tu pregunta no se perdió.» con **↻ Reintentar** y opción de hablar con un coach.

Estados extra que también están maquetados:

- **«No sé»:** la pregunta no está en los documentos.
- **Tema delicado:** la pregunta menciona notas, salud o decisiones personales.

## 5. Aviso de límites

Siempre visible bajo el encabezado:

> ⚠️ **Soy una IA, no una persona.** Respondo con los documentos de la cohorte, pero puedo equivocarme o no tener la información actualizada. Revisa siempre la fuente. Para temas de salud, notas o decisiones personales, habla con un coach.

Además, cada respuesta lleva la etiqueta «respuesta generada por IA» y bajo el campo de texto se recuerda verificar la fuente.

## 6. Control humano

- Botón fijo **«🙋 Hablar con un coach»** en el encabezado, visible en todos los estados.
- Lleva a la página `coach.html` con dos salidas: **Canal del clan** y **Agendar con un coach**. Al elegir una, `coach-enviado.html` confirma que la solicitud se envió.
- Aparece también dentro de la respuesta, del error y del «no sé».
- **Temas delicados** (salud, notas, decisiones sobre una persona): el asistente **no responde el contenido** y deriva siempre a una persona.

## 7. Cómo recorrer la maqueta

1. Abre `index.html` en el navegador con doble clic (no necesita instalar nada).
2. Toca «¿Cuándo es la sesión de IA?» → verás *Cargando* y a los 2 segundos la *Respuesta con fuente*. Toca la fuente para ver el documento.
3. Vuelve y toca «¿Cuándo se entrega el proyecto?» → otra respuesta, con la Guía de entregables.
4. En una respuesta toca «👎 No es correcto» → estado *No sé*, con sus salidas.
5. Vuelve al inicio y toca la pregunta de las notas → estado *Tema delicado*.
6. En el menú de arriba toca «4. Error» y luego «↻ Reintentar».
7. Toca «Hablar con un coach» en cualquier momento y elige una opción.

> Nota: es una maqueta. Cualquier pregunta que escribas en el campo lleva al mismo ejemplo, porque todavía no hay un modelo conectado. Las fechas y documentos son de ejemplo.
