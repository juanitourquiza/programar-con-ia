{mainmatter}

# Capítulo 1. Qué es una app AI-native

> *El asistente es la nueva pantalla de inicio.*

## Un cambio de puerta de entrada

Piensa en cómo usas el software hoy. Quieres saber cuánto gastaste este mes: abres una app de banca, buscas la pestaña correcta, aplicas un filtro por fecha, interpretas una gráfica. Quieres saber cómo dormiste: abres otra app, tocas "sueño", deslizas hasta la semana pasada, comparas números pequeños en una pantalla pequeña.

En cada caso hay un patrón silencioso: **tú haces el trabajo de navegación**. La app guarda los datos, pero eres tú quien recuerda dónde está cada cosa, qué botón toca y cómo se interpreta el resultado. El software te da una vitrina; tú eres quien la recorre.

Durante cuarenta años esa fue la única forma posible. La interfaz —los menús, los botones, los dashboards— *era* el producto. Aprender una app significaba aprender su mapa.

Los asistentes de IA rompen ese contrato. Ahora puedes escribir, en tu idioma, *"¿cómo dormí esta semana comparado con la anterior?"* y esperar una respuesta directa. No hay pestañas que recordar ni filtros que aplicar. La pregunta *es* la interfaz.

Esto tiene una consecuencia enorme para quien construye software: **si el usuario ya está en la conversación, ¿por qué obligarlo a salir de ella?** La puerta de entrada a tu producto deja de ser un ícono en el teléfono y pasa a ser el propio asistente. A eso me refiero cuando digo que *el asistente es la nueva pantalla de inicio*.

## Qué significa "AI-native" (y qué no)

"AI-native" está de moda y, como toda palabra de moda, se usa mal. Vamos a fijar el significado que usaremos en este libro.

**No** es AI-native meterle un chatbot a una app que ya existe. Poner una burbuja de chat en la esquina de tu web para que responda preguntas frecuentes es útil, pero sigue siendo una app tradicional con un ayudante pegado encima. La interfaz principal —la pantalla con botones— manda; el chat es decoración.

**Sí** es AI-native cuando el asistente es el lugar *primario* donde ocurre el trabajo, y tu aplicación existe para darle a ese asistente dos cosas: **datos que no tiene** y **acciones que no puede hacer solo**. El asistente aporta el lenguaje y el razonamiento; tu app aporta el acceso al mundo real: la base de datos del usuario, la API de un tercero, la capacidad de enviar un correo o crear un registro.

Dicho de otra forma:

- Una app **tradicional** entrega una **interfaz** para que la use una persona.
- Una app **AI-native** entrega **capacidades** para que las use un asistente en nombre de una persona.

Ese cambio —de "interfaz para humanos" a "capacidades para un asistente"— es el corazón de todo el libro. Cambia cómo diseñas, cómo pruebas y hasta cómo cobras.

## Las dos direcciones de la flecha

Vale la pena separar con claridad las dos capas que ya mencioné en el prefacio, porque es fácil confundirlas:

- **Programar *con* IA** es una cuestión de *cómo trabajas*. Usas un asistente para escribir código más rápido, entender un error, o diseñar un esquema de base de datos. La IA está de tu lado del teclado.
- **Programar *para* la IA** es una cuestión de *qué construyes*. El producto final está pensado para que un asistente lo consuma. La IA está del lado del usuario.

Puedes hacer una sin la otra. Puedes construir una app tradicional usando IA como copiloto (solo la primera capa). Y podrías, en teoría, construir una app AI-native escribiendo cada línea a mano sin ayuda (solo la segunda). Pero la combinación es lo interesante, y es lo que harás en este libro: **usarás IA para construir un producto que, a su vez, la IA usará.**

## MCP en lenguaje llano

Si el asistente es la puerta de entrada, hace falta un mecanismo estándar para que ese asistente descubra tu app y la use. Ese mecanismo se llama **MCP**, por *Model Context Protocol* (Protocolo de Contexto para Modelos).

La mejor analogía es el **USB-C**. Antes de un conector universal, cada dispositivo traía su propio cable y su propio enchufe; conectar dos cosas de fabricantes distintos era una lotería. USB-C puso de acuerdo a todos: un solo conector, y cualquier dispositivo que lo respete se entiende con cualquier otro.

MCP hace lo mismo, pero para conectar asistentes de IA con aplicaciones. Es un estándar abierto que define cómo un asistente:

1. **Descubre** qué sabe hacer tu app (sus "herramientas" disponibles).
2. **Llama** a una de esas herramientas con los datos necesarios.
3. **Recibe** el resultado en un formato que puede entender y explicarle al usuario.

Lo importante es esto: **si tu app habla MCP, no tienes que integrarte por separado con Claude, con ChatGPT y con Gemini.** Hablas el protocolo una vez y cualquier asistente compatible puede usar tu producto. Escribes una vez, te conectas a muchos.

En este libro construirás un **servidor MCP**: una aplicación que expone un conjunto de herramientas a través de este protocolo. No te preocupes si suena abstracto todavía —en la Parte 2 escribiremos el primero, línea por línea, y todo encajará.

## La anatomía de lo que vas a construir

Antes de escribir una sola línea, conviene tener el mapa completo en la cabeza. Esta es la forma general de casi cualquier app AI-native, y la que tendrá la nuestra:

![Anatomía de una app AI-native: el asistente es la puerta de entrada; tu servidor MCP vive detrás y se conecta a los datos, a un LLM y a una base de datos.](arquitectura-general.png)

Léelo de izquierda a derecha:

- **Tú (el usuario)** no abres una app: le hablas a un **asistente de IA**.
- El **asistente** entiende la petición y, a través de **MCP**, descubre y llama a las herramientas que tu app expone. Esta es la conexión resaltada en verde: el puente que construiremos.
- **Tu app** (el **servidor MCP**, escrito en Laravel) es el cerebro. Cuando recibe una llamada, hace el trabajo real y devuelve una respuesta.
- Para hacer ese trabajo, tu app se apoya en tres cosas detrás de escena:
  - una **API externa**, de donde vienen los datos del usuario;
  - una **API de LLM**, que usarás para tareas de IA como redactar resúmenes en lenguaje natural;
  - una **base de datos**, donde guardas usuarios, tokens de acceso y otra información.

Fíjate en un detalle clave: hay **dos** momentos donde aparece la IA en este dibujo. Una es el asistente del usuario (a la izquierda), que tú **no** controlas. La otra es la API de LLM que tu app llama por su cuenta (abajo, en el centro), que sí controlas y programas. Confundirlas es un error frecuente; a lo largo del libro las mantendremos bien separadas.

## Qué necesitas antes de empezar

En el próximo capítulo montaremos el entorno con calma, pero para que no haya sorpresas, esto es lo que usaremos:

- Una computadora con **macOS, Linux o Windows** (con WSL en el caso de Windows; lo explico en su momento).
- **PHP** y **Composer** (el gestor de paquetes de PHP), para Laravel.
- **Node.js**, para algunas herramientas de desarrollo.
- Un editor de código; recomiendo **Visual Studio Code**, gratuito.
- Una cuenta en un **asistente de IA** que soporte MCP, para probar tu app desde el lado del usuario.
- Una **clave de API de un proveedor de LLM** para las tareas de IA de tu servidor (crearás la cuenta más adelante, cuando la necesitemos).

No hace falta que tengas nada de esto listo ahora mismo. Solo quería que vieras el terreno completo antes de dar el primer paso.

## Resumen del capítulo

- El software tradicional te da una **interfaz** que tú navegas; una app **AI-native** da **capacidades** que un asistente usa por ti.
- El asistente de IA se convierte en la **puerta de entrada** —la nueva pantalla de inicio— y tu app vive detrás de él.
- Construir hoy tiene **dos capas**: programar *con* IA (cómo trabajas) y programar *para* la IA (qué construyes). Este libro cubre las dos.
- **MCP** es el estándar —el "USB-C" de las apps de IA— que permite que cualquier asistente descubra y use tu producto. Escribes una vez, te conectas a muchos.
- Toda app AI-native tiene la misma anatomía: usuario → asistente → (MCP) → tu servidor → datos, LLM y base de datos.

En el **Capítulo 2** dejamos la teoría y montamos el entorno de desarrollo desde cero, para crear el proyecto sobre el que trabajaremos el resto del libro.
