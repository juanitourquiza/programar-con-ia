# Prefacio

## Para quién es este libro

Este es un libro para quien ya escribió alguna línea de código —un script en Python, algo de JavaScript en el navegador, un par de consultas SQL— y quiere dar un salto que hasta hace poco sonaba a ciencia ficción: **construir una aplicación que la inteligencia artificial usa por ti**.

No necesitas ser experto. No doy por sentado que sepas Laravel, ni PHP avanzado, ni qué es OAuth, ni mucho menos qué es MCP. Todo eso lo aprenderás aquí, paso a paso, sin saltarme nada. Pero sí asumo tres cosas de ti:

1. No te asusta abrir una terminal y escribir comandos.
2. Entiendes qué es una variable, una función y un bucle, aunque sea en otro lenguaje.
3. Tienes la paciencia de seguir instrucciones, equivocarte, leer un error y volver a intentarlo.

Si eso te describe, estás en el lugar correcto. Si nunca has programado absolutamente nada, este libro te va a costar; te recomiendo primero un curso introductorio de cualquier lenguaje y luego volver.

## Las dos capas de este libro

El título no es un juego de palabras gratuito. Este libro trata de **dos cosas a la vez**, y esa doble mirada es justo lo que hace distinto a construir software hoy:

- **Programar *con* IA.** Vas a usar un asistente de IA como copiloto para escribir código, entender errores, diseñar tu base de datos y hasta redactar los textos de lanzamiento. No como un truco, sino como una forma seria y disciplinada de trabajar.
- **Programar *para* la IA.** Vas a construir una aplicación pensada para que un asistente de IA la use: un producto que no vive en una pantalla con botones, sino *dentro* de la conversación con Claude, ChatGPT o Gemini.

La mayoría de los tutoriales cubren, con suerte, la primera capa. Este libro te lleva por las dos hasta tener algo real, desplegado y —si quieres— cobrable.

## Qué vas a construir

A lo largo del libro construirás, desde cero, una aplicación **AI-native** completa: un servidor que conecta datos reales (usaremos datos de actividad física y bienestar como ejemplo, porque son ricos y visuales) a cualquier asistente de IA a través de un estándar abierto llamado **MCP** (Model Context Protocol).

Cuando termines, un usuario podrá abrir su asistente de IA favorito y, sin dashboards ni configuración técnica, preguntar cosas como *"¿cómo dormí esta semana comparado con la anterior?"* y recibir una respuesta construida por **tu** aplicación. Y no solo eso: tu app podrá adelantarse y enviar resúmenes proactivos por su cuenta.

Para llegar ahí aprenderás, en el camino:

- Montar un entorno de desarrollo profesional y crear un proyecto con **Laravel**.
- Qué es MCP y cómo exponer tu primera *herramienta* (tool) para un asistente.
- Conectar una API de terceros con **OAuth**, y guardar y refrescar tokens de forma segura.
- Llamar a un **LLM** (un modelo de lenguaje) desde tu propio código y escribir buenos *prompts*.
- Convertir el prototipo en un **producto**: planes de pago, despliegue, seguridad y límites.
- Lanzarlo al mundo y usar la IA para acelerar cada parte del proceso.
- Trabajar con agentes en proyectos reales: con método, con pruebas y con límites.

## Cómo está organizado

El libro avanza como avanza un proyecto real, no como una lista de temas sueltos:

- **Parte 0 — Mentalidad.** Qué es una app AI-native y por qué cambia las reglas.
- **Parte 1 — Fundamentos.** Entorno, primer proyecto, control de versiones.
- **Parte 2 — El corazón: MCP.** Tu primer servidor y tu primera herramienta.
- **Parte 3 — Datos reales.** OAuth y conexión con una API externa.
- **Parte 4 — IA de verdad.** Llamar a un LLM y construir un resumen proactivo.
- **Parte 5 — De prototipo a producto.** Monetización, despliegue, seguridad.
- **Parte 6 — Lanzamiento.** Cómo poner tu app frente a usuarios reales.
- **Parte 7 — Construir con IA.** El meta-capítulo: cómo la IA aceleró todo lo anterior.
- **Parte 8 — Casos reales.** ShipFrame, Pulsai, Timbra, Agendugo y Hackeruna: qué cambia cuando el producto sale del tutorial.

Cada capítulo termina donde empieza el siguiente. Si sigues el orden, al final tendrás **una sola aplicación**, no diez ejemplos inconexos. La Parte 8 es distinta: son casos independientes y puedes leerlos en cualquier orden.

## Qué cambia en la segunda edición

- **Cinco capítulos nuevos**, del 9 al 13, sobre proyectos en los que apliqué este método.
- **Código corregido.** Los ejemplos de MCP y del *AI SDK* de los capítulos 3 a 6 usan ahora la forma actual de las librerías. Las piezas principales se probaron con Laravel 13.49, `laravel/mcp` 1.4 y `laravel/ai` 1.7, simulando el proveedor de datos y el modelo.
- **Un paso que faltaba:** cómo sabe tu servidor MCP qué usuario pregunta.
- **Libro abierto.** El texto vive en un [repositorio público de GitHub](https://github.com/juanitourquiza/programar-con-ia), donde puedes avisar de un error o proponer una mejora.

## Convenciones

A lo largo del libro verás algunos elementos repetidos:

Los **bloques de código** se muestran así, con el lenguaje indicado:

```php
// Un comentario explica qué hace esta línea
$saludo = "Hola, mundo AI-native";
echo $saludo;
```

Los comandos de terminal empiezan con `$` para indicar que van en tu consola (no copies el `$`):

```bash
$ php artisan serve
```

Y de vez en cuando encontrarás cajas como estas:

> **Nota.** Una aclaración útil que no interrumpe el hilo principal.

> **Cuidado.** Un error común o un riesgo de seguridad que conviene evitar.

> **Con IA.** Un momento donde te muestro exactamente cómo pedirle ayuda al asistente para esta tarea.

## Una promesa y una advertencia

La **promesa**: si haces cada ejercicio con las manos —no solo leyendo— saldrás con una app funcionando y con criterio propio para construir otras.

La **advertencia**: la tecnología alrededor de la IA se mueve rápido. Algún comando o versión de librería puede cambiar entre que escribo esto y que tú lo lees. Por eso el libro enfatiza los *principios que no caducan* (cómo pensar el problema) por encima de la sintaxis exacta, y te enseña a usar la propia IA para resolver los desajustes cuando aparezcan.

Empecemos.
