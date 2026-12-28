# Capítulo 10. Pulsai: un servidor MCP en producción

Pulsai conecta los datos de entrenamiento de Garmin con Claude, ChatGPT y Gemini mediante un servidor MCP. Es el proyecto del que sale buena parte de este libro. Aquí interesa lo que aparece después del prototipo: varios usuarios, costes, fallos y un modelo que a veces se equivoca.

## Partir de algo que ya funciona

Pulsai no escribió su conector desde cero. Parte de `garmin_mcp`, un proyecto abierto pensado para una sola persona en su propio equipo. El trabajo fue convertirlo en un servicio para muchos: identificar a cada usuario, separar sus datos, aplicar su plan y limitar el uso.

El código propio vive en una carpeta aparte, sin mezclarse con el original. Gracias a eso se pueden seguir incorporando las mejoras del proyecto de origen.

**La lección:** cuando adaptes un proyecto abierto, pon tu parte al lado y no encima.

## La IA dentro del producto

Además del servidor MCP, Pulsai tiene un Coach: un chat que responde usando las mismas herramientas. Al ponerlo frente a usuarios reales hicieron falta reglas que un prototipo no tiene.

### Un presupuesto por mensaje

Un modelo con herramientas puede encadenar llamadas sin fin. El Coach tiene un máximo por mensaje, cinco al escribir este capítulo, y también un límite de tiempo.

Lo importante es qué pasa al llegar al límite. El sistema pide una última respuesta **sin herramientas**, en la que el modelo debe usar solo lo que ya comprobó y decir qué le faltó. El usuario recibe una respuesta parcial y honesta en lugar de un error.

### Validar antes de ejecutar

El modelo propone los argumentos y el servidor los valida contra el esquema de la herramienta. Si están mal, devuelve una explicación para que los corrija, y no se ejecuta nada.

### «No lo sé» también es un resultado

Si una escritura se corta por tiempo, puede haberse completado o no. Repetirla podría duplicarla, y anunciar que salió bien podría ser mentira. En ese caso el Coach no afirma que funcionó ni reintenta solo: pide al usuario que lo compruebe.

### El modelo no tiene reloj

Pregúntale qué entrenaste «hoy» y tendrá que adivinar la fecha. Por eso cada petición incluye el día y la fecha en la zona horaria del usuario. Parece un detalle, hasta que alguien pregunta de noche desde Quito y el servidor ya está en mañana.

## Cobrar sin sorpresas

Cada pregunta a un modelo tiene un coste, así que el plan gratuito y el de pago tienen cupos distintos. Hay dos reglas que conviene copiar:

- Reserva el cupo al empezar y devuélvelo si la respuesta falla.
- Ten un interruptor de apagado en el servidor, que no dependa de publicar una versión nueva.

## Lo que te llevas

- Una herramienta MCP es una API que usará alguien muy creativo. Valida todo.
- Diseña qué ocurre al llegar a cada límite, no solo el límite.
- Distingue entre «falló» y «no sé si falló».

**Ejercicio.** Elige una herramienta de tu servidor que escriba datos. Corta la conexión justo después de enviar la petición. ¿Qué le dice tu aplicación al usuario?
