# Asistente de la Cohorte · Entregable T2 IA

Maqueta navegable y flujo de interacción de un **Asistente de la Cohorte**: un asistente con IA que responde dudas sobre calendario, sesiones y entregas.

Está hecha solo con **HTML y CSS** (sin JavaScript y sin modelo conectado). Para verla, abre `index.html` con doble clic.

## Estructura

```
index.html                 Estado 1: vacío, con sugerencias
cargando.html              Estado 2: «Pensando…» (sesión de IA)
cargando-proyecto.html     Estado 2: «Pensando…» (entrega del proyecto)
respuesta.html             Estado 3: respuesta con fuente (sesión de IA)
respuesta-proyecto.html    Estado 3: respuesta con fuente (entrega del proyecto)
fuente.html                Documentos que respaldan las respuestas
error.html                 Estado 4: error con «Reintentar»
no-se.html                 La IA no sabe: mensaje honesto y salidas
delicado.html              Tema delicado: deriva a una persona
coach.html                 Control humano: canal del clan o agendar con un coach
coach-enviado.html         Confirmación de la solicitud al coach
css/
  estilos.css              Diseño de todas las páginas
docs/
  flujo-de-interaccion.md  Recorrido de una pregunta, diagrama, estados, aviso y control humano
```

## Cómo funciona el código

- Cada estado es una página HTML distinta, y los botones son enlaces (`<a href="...">`) que llevan de una página a otra.
- Todas las páginas usan el mismo diseño con `<link rel="stylesheet" href="css/estilos.css">`.
- El formulario tiene `action="cargando.html"`: al tocar «Enviar» abre la página de cargando.
- Las páginas de cargando tienen `<meta http-equiv="refresh" content="2; url=...">`, que las cambia solas a la respuesta en 2 segundos.

## Enlaces de la entrega

- **Repositorio:** https://github.com/yulianadurangoh/asistente-cohorte-ia.git
- **Chatbot publicado:** https://cohort-calendar-compass.lovable.app

## Documentos

- `docs/flujo-de-interaccion.md`: recorrido de una pregunta y estados de la interfaz.
- `docs/resumen-funciones-y-decisiones.md`: uso por varios usuarios, aviso de IA, medidas contra datos inventados, IA responsable y modelo elegido.
- `docs/prompt-lovable.md`: prompt usado para crear el chatbot en Lovable.
- `docs/matriz-seleccion-proveedor.md`: comparación de opciones y modelo elegido.

## Seguridad

La API key de OpenRouter está guardada como secreto en Lovable. No está en este repositorio ni en el .zip.