# Capítulo 2. Prepara tu taller: entorno y primer proyecto

En el capítulo anterior vimos *qué* vamos a construir y *por qué*. Este capítulo es distinto: aquí ensuciamos las manos por primera vez. Antes de que un carpintero corte una sola tabla, ordena su taller: afila las herramientas, despeja la mesa, tiene todo a mano. Vamos a hacer lo mismo. Al final de este capítulo tendrás un proyecto Laravel vivo, corriendo en tu máquina, listo para convertirse en tu app AI-native.

No te saltes los pasos aunque ya tengas algo instalado. Verificar que cada pieza está en su versión correcta ahora te ahorra horas de confusión después.

## Las piezas que vamos a instalar (y por qué)

Cuatro cosas, y una que se instala casi sola:

- **PHP**, el lenguaje en el que corre Laravel. Necesitamos la versión **8.3 o superior**.
- **Composer**, el gestor de paquetes de PHP. Es quien descarga Laravel y todas sus dependencias, igual que `npm` hace en el mundo de JavaScript.
- **Node.js**, que no ejecuta nuestra app pero sí algunas herramientas de desarrollo del front-end.
- **Un editor de código**. Usaremos **Visual Studio Code**, gratuito y con excelente soporte para IA.
- **El instalador de Laravel**, una pequeña utilidad que crea proyectos nuevos con un solo comando. Se instala junto con PHP si usas los métodos de abajo.

> **Nota.** Laravel evoluciona rápido. Al momento de escribir esto, la versión vigente es **Laravel 13**, publicada en marzo de 2026, que además cuenta con un *AI SDK* oficial (el paquete `laravel/ai`) para hablar con modelos de lenguaje. Usaremos esa capacidad en la Parte 4. Si cuando leas esto hay una versión más nueva, los pasos siguen siendo casi idénticos; la filosofía no cambia.

## El camino corto: instalar PHP y Laravel de una vez

Durante años, instalar PHP fue la parte más frustrante de empezar con Laravel. Hoy hay atajos que instalan PHP, Composer y el instalador de Laravel de un tirón. Elige el que corresponda a tu sistema.

### macOS

La forma más cómoda es **Laravel Herd**: una aplicación que instala PHP, deja un servidor web corriendo en segundo plano y trae el comando `laravel` incluido. Descárgala desde el sitio de Herd, ábrela una vez, y listo.

Si prefieres la terminal, `php.new` hace el trabajo:

```bash
$ /bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

### Windows

Abre **PowerShell como Administrador** y ejecuta el instalador de `php.new` (esto instala PHP, Composer y el instalador de Laravel):

```powershell
# Ejecutar como Administrador
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

> **Nota.** En Windows también existe la opción de trabajar dentro de **WSL** (el subsistema Linux para Windows), que muchos desarrolladores prefieren porque el entorno se parece al de producción. Si ya usas WSL, sigue las instrucciones de Linux dentro de tu distribución.

### Linux

```bash
$ /bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

### Verifica que todo quedó bien

Cierra y vuelve a abrir tu terminal (para que reconozca los comandos nuevos) y comprueba las versiones:

```bash
$ php --version
$ composer --version
$ laravel --version
```

Cada comando debe responder con un número de versión. Si alguno dice "command not found" (comando no encontrado), revisa que la instalación terminó sin errores y que reiniciaste la terminal.

> **Cuidado.** Si `php --version` muestra una versión menor a 8.3, tienes un PHP viejo instalado que está "ganando" en el orden de búsqueda del sistema. En ese caso, los instaladores de arriba suelen resolverlo; si no, es el momento perfecto para pedirle ayuda a la IA (ver la caja al final del capítulo).

## Instala Node.js

Node lo usaremos poco, pero conviene tenerlo. Descárgalo desde su sitio oficial (elige la versión **LTS**, la de soporte prolongado) o, si te gusta la terminal, usa un gestor de versiones como `nvm`. Verifica:

```bash
$ node --version
$ npm --version
```

## El editor: Visual Studio Code

Descarga **VS Code** desde su sitio oficial e instálalo. Ábrelo y, en la pestaña de extensiones (el icono de cuadritos en la barra lateral), instala al menos:

- **PHP Intelephense** — autocompletado y detección de errores para PHP.
- **Laravel Extension Pack** — atajos y ayudas específicas de Laravel.

> **Con IA.** VS Code es también donde vivirá tu copiloto. Puedes usar una extensión de asistente de IA en el editor, o una herramienta de línea de comandos como Claude Code, para pedir cambios, explicaciones y correcciones sin salir del proyecto. A lo largo del libro te iré mostrando *cómo* pedir bien las cosas; por ahora, basta con que sepas que ese ayudante estará a un atajo de teclado de distancia.

## Crea el proyecto

Llegó el momento. Ubícate en la carpeta donde guardas tus proyectos y crea uno nuevo. Vamos a llamar a nuestra app de ejemplo **FitPulse**: una app que conecta datos de actividad física a un asistente de IA. El nombre es solo un marcador de posición didáctico; puedes cambiarlo por el que quieras.

```bash
$ cd ~/Proyectos          # o donde prefieras
$ laravel new fitpulse
```

El instalador te hará algunas preguntas (kit de inicio, framework de pruebas, base de datos). Para seguir el libro, elige las opciones **mínimas / por defecto**: sin kit de inicio, la base de datos **SQLite** (la más simple para empezar, no requiere instalar nada extra). Siempre podremos cambiar esto después.

Cuando termine, entra a la carpeta:

```bash
$ cd fitpulse
```

### Un vistazo a lo que se creó

Laravel genera muchas carpetas, pero no necesitas entenderlas todas hoy. Estas son las que importan para este libro:

![La estructura de un proyecto Laravel, con las carpetas clave resaltadas.](estructura-proyecto.png)

Lo esencial en una frase: tu **código** vive en `app/`, tus **rutas** en `routes/`, tu **configuración** en `config/`, tu **base de datos** se define en `database/`, y tus **secretos** (claves de API, contraseñas) van en el archivo `.env`, que **nunca** debe subirse a un repositorio público.

## Arranca el servidor

Con un solo comando levantas un servidor web de desarrollo:

```bash
$ php artisan serve
```

Verás un mensaje indicando que el servidor corre en `http://localhost:8000`. Abre esa dirección en tu navegador y deberías ver la página de bienvenida de Laravel. Si la ves, **felicidades: tienes una aplicación web corriendo en tu máquina.** Para detener el servidor, vuelve a la terminal y presiona `Ctrl + C`.

> **Nota.** `artisan` es la herramienta de línea de comandos de Laravel; la usaremos constantemente. Si escribes `php artisan list` verás todo lo que sabe hacer. No te abrumes: iremos aprendiendo sus comandos uno a uno, cuando los necesitemos.

## Pon el proyecto bajo control de versiones

Aunque trabajes solo, Git es tu red de seguridad: te deja volver atrás cuando algo se rompe. Laravel suele inicializar Git automáticamente al crear el proyecto; si no, hazlo tú:

```bash
$ git init
$ git add .
$ git commit -m "Proyecto FitPulse inicial"
```

Fíjate en que el archivo `.gitignore` que Laravel incluye ya excluye el `.env` y otras cosas que no deben viajar al repositorio. Ese detalle —mantener los secretos fuera del control de versiones— es tu primera buena práctica de seguridad, y volveremos a él en la Parte 3, cuando guardemos tokens de acceso reales.

## Un primer gesto "con IA"

Ya que tienes el proyecto, prueba algo: abre la carpeta en VS Code y pídele a tu asistente de IA que te dé un tour.

> **Con IA.** Un buen primer *prompt* es específico y acotado. En lugar de *"explícame Laravel"*, prueba: *"Soy nuevo en Laravel. Mírame el archivo `routes/web.php` de este proyecto y explícame, línea por línea, qué hace, como si nunca hubiera visto el framework."* La diferencia entre una respuesta útil y una genérica casi siempre está en cuánto contexto y cuánta especificidad le das a la petición. Practicaremos esto en cada capítulo.

Más adelante también conoceremos herramientas pensadas para que la IA entienda tu proyecto Laravel a fondo, como el propio *AI SDK* de Laravel 13 (para que **tu app** llame a modelos) y utilidades que conectan agentes de IA con el framework (para construir **con** IA). Otra vez, las dos direcciones de la flecha.

## Resumen del capítulo

- Preparaste tu "taller": **PHP 8.3+**, **Composer**, **Node.js** y **VS Code**, usando los instaladores modernos (`php.new` o Herd) que dejan todo listo de un tirón.
- Creaste tu primer proyecto con `laravel new fitpulse` y lo arrancaste con `php artisan serve`, viendo la página de bienvenida en `http://localhost:8000`.
- Conociste las carpetas que importan: `app/`, `routes/`, `config/`, `database/` y el archivo de secretos `.env`.
- Pusiste el proyecto bajo Git y viste tu primera regla de seguridad: los secretos nunca van al repositorio.
- Diste tu primer paso "con IA": pedirle al asistente un tour del proyecto con un *prompt* específico.

En el **Capítulo 3** llegamos al corazón del libro: escribiremos nuestro primer **servidor MCP** y expondremos la primera **herramienta** para que un asistente de IA pueda llamarla. Ahí verás, por fin, la magia de una app que la IA usa por ti.
