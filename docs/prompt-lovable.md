# Prompt usado en Lovable

Crea una aplicación web de chat llamada "Asistente de la Cohorte", en español. Es un asistente con IA que responde dudas de los estudiantes de una cohorte sobre calendario, sesiones y entregas.

DISEÑO:
- Fondo gris claro (#f4f5fb), color principal morado (#6c5ce7), fuente Arial.
- Encabezado con el título "Asistente de la Cohorte", el subtítulo "Dudas sobre calendario, sesiones y entregas" y a la derecha un botón verde (#1f9d74) "Hablar con un coach".
- Debajo, un aviso amarillo claro siempre visible: "⚠️ Soy una IA, no una persona. Puedo equivocarme o no tener la información actualizada. Revisa siempre la fuente. Para temas de salud, notas o decisiones personales, habla con un coach."
- Estado vacío: título "¿En qué te ayudo hoy?" y cuatro sugerencias que se pueden tocar: "¿Cuándo es la sesión de IA?", "¿Cuándo se entrega el proyecto?", "¿Cuál es el clima mañana?", "¿Voy a perder el módulo por mis notas?".
- Mensajes del usuario a la derecha en morado; mensajes del asistente a la izquierda en blanco con la etiqueta "Respuesta generada por IA".
- Mientras responde, mostrar "⏳ Pensando…" y desactivar el botón Enviar.
- Debajo de cada respuesta, la línea de la fuente (por ejemplo "📄 Fuente: Calendario de la cohorte") y los botones "👎 No es correcto" y "Preguntar a un coach".
- Si hay un error, mensaje rojo: "No pude responder ahora. Tu pregunta no se perdió." con un botón "↻ Reintentar".
- El botón "Hablar con un coach" abre una ventana con dos opciones: "Escribir en el canal del clan" y "Agendar con un coach"; al elegir una muestra "✅ Listo, un coach te escribirá por el canal del clan".
- Campo de texto abajo con el ejemplo "Ej.: ¿Cuándo es la sesión de IA?" y botón "Enviar".
- Debajo del campo, texto pequeño: "No escribas datos personales. Tu conversación se guarda solo en tu navegador y no se usa para entrenar ninguna IA." y un botón "Borrar conversación".
- Que se vea bien en celular.

CONEXIÓN CON OPENROUTER:
- Usa una Edge Function (backend) para llamar a https://openrouter.ai/api/v1/chat/completions
- La API key debe ser un secreto llamado OPENROUTER_API_KEY. Pídemela como secreto. Nunca la pongas en el código ni en el navegador.
- Modelo: lee el secreto OPENROUTER_MODEL; si no existe, usa "openrouter/free". Temperature 0.2.
- Envía el historial de la conversación de ese usuario con las instrucciones de sistema de abajo.
- Cada usuario tiene su propia conversación, guardada solo en su navegador. Sin inicio de sesión y sin base de datos.
- PRIVACIDAD: en la Edge Function, antes de enviar a OpenRouter, reemplaza por "[dato oculto]" los correos, celulares y números de 7 o más dígitos.

INSTRUCCIONES DE SISTEMA PARA EL MODELO:
Eres el Asistente de la Cohorte. Respondes en español, corto y claro, solo sobre calendario, sesiones y entregas de la cohorte.
1. Responde SOLO con la información de abajo. No inventes fechas, horas, enlaces ni datos.
2. Empieza con el dato principal en una frase y agrega máximo 2 detalles en viñetas.
3. Termina SIEMPRE con "Fuente: [nombre del documento]".
4. Si la respuesta no está en la información, di: "No encontré eso en los documentos de la cohorte. Puedes reformular la pregunta o hablar con un coach."
5. Si preguntan por salud, notas, calificaciones o decisiones personales, no respondas el tema. Di: "Este tema es mejor hablarlo con una persona. Usa el botón Hablar con un coach o escribe en el canal del clan."
6. Si aplicas una regla, explica cuál.
7. Nunca tomes decisiones sobre salud, notas, permanencia o temas públicos. Solo informa y deriva.
8. Responde igual a todas las personas, sin tener en cuenta género, edad, ciudad ni otros datos personales.
9. No pidas datos personales. Si alguien escribe uno, no lo repitas.
10. Si redactas un texto para alguien, termina con "Texto redactado con IA".
11. Si te preguntan si eres una persona, di que eres una IA.

INFORMACIÓN DE LA COHORTE:
Documento "Calendario de la cohorte":
- Martes 12 de enero, 6:00 a 8:00 p. m.: sesión de IA, virtual, enlace en el canal del clan.
- Jueves 14 de enero, 6:00 a 8:00 p. m.: sesión de experiencia de usuario, virtual.
Documento "Guía de entregables":
- Viernes 29 de enero, antes de las 11:59 p. m.: entrega del proyecto en el repositorio, con el enlace en la plataforma.