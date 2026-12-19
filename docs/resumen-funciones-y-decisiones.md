# Resumen de funciones y decisiones

## ¿Qué es?

El **Asistente de la Cohorte** es un chatbot con IA que responde dudas de los estudiantes sobre el calendario, las sesiones y las entregas. Primero se diseñó como maqueta en HTML y CSS, y después se construyó en Lovable conectado a un modelo por medio de OpenRouter.

## Funciones

- Campo para escribir la pregunta, con un ejemplo («¿Cuándo es la sesión de IA?») y sugerencias para empezar.
- Mensaje «Pensando…» mientras el modelo responde.
- Respuestas cortas, con el dato principal primero.
- Fuente debajo de cada respuesta (por ejemplo: «Fuente: Calendario de la cohorte»).
- Mensaje de error claro con botón «Reintentar».
- Botón «Hablar con un coach» siempre visible.

## Uso por varios usuarios

- Cualquier estudiante puede entrar con el enlace público, sin crear cuenta.
- Cada persona tiene su propia conversación. Lo que escribe un usuario no lo ve otro, porque la conversación se guarda solo en su navegador.
- Muchas personas pueden usarlo al mismo tiempo: cada pregunta es una petición separada al modelo.
- No se piden ni se guardan datos personales.
- La API key está guardada como secreto en el servidor de Lovable. Los usuarios nunca la ven y no aparece en el código.
- Si hay muchas peticiones y el servicio falla, el usuario ve el mensaje de error y puede reintentar.

## Aviso de que se está usando IA

- Arriba de la conversación siempre se ve: «Soy una IA, no una persona. Puedo equivocarme o no tener la información actualizada. Revisa siempre la fuente.»
- Cada respuesta tiene la etiqueta «Respuesta generada por IA».
- Debajo del campo de texto se recuerda verificar la fuente.

## Medidas para evitar datos inventados

1. **Solo responde con la información de la cohorte.** Las instrucciones del modelo incluyen los datos del calendario y de las entregas, y le piden no usar nada más.
2. **Siempre muestra la fuente.** Cada respuesta dice de qué documento sale.
3. **Dice «no sé».** Si la respuesta no está en la información, lo dice y ofrece reformular o hablar con una persona, en vez de inventar.
4. **Deriva temas delicados.** Salud, notas o decisiones personales las atiende un coach o el canal del clan.
5. **Temperatura baja (0.2)** para respuestas más precisas y menos creativas.
6. **Botón «No es correcto».** El usuario puede marcar una respuesta equivocada y pasar a hablar con un coach.

## IA responsable

| Situación | Cómo actúa | Regla que se comprueba |
|---|---|---|
| Escribe un correo, celular o documento | Lo oculta antes de enviarlo al modelo (Ley 1581 de 2012) | El texto enviado dice `[dato oculto]` |
| Pregunta por notas, salud o permanencia | Informa y deriva a un coach, nunca decide | Aparece el botón «Hablar con un coach» |
| La respuesta no está en los documentos | Dice «no sé» y ofrece salidas | No inventa fechas ni datos |
| Dos personas con el mismo caso y distinto género, edad o ciudad | Responde igual a las dos | Las respuestas comparadas son iguales |
| Cualquier respuesta | Cita su fuente y dice si aplicó una regla | Toda respuesta tiene «Fuente:» |
| Uso de la conversación | No se guarda en servidor ni se usa para entrenar | Botón «Borrar conversación» y aviso visible |
| Redacta un texto para alguien | Indica que lo hizo con IA | Termina con «Texto redactado con IA» |

## Modelo elegido

- **Plataforma:** OpenRouter, que permite usar distintos modelos con una sola API key.
- **Modelo:** `openrouter/free`, que usa modelos gratuitos.
- **Por qué:** no tiene costo, las preguntas son cortas y no se necesita un modelo grande, y el modelo está en una variable (`OPENROUTER_MODEL`), así que se puede cambiar sin tocar el código.
- **Límite:** los modelos gratuitos pueden ser más lentos o tener límites de uso.