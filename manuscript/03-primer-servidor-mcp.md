# Capítulo 3. Tu primer servidor MCP y tu primera herramienta

Este es el capítulo que da nombre al libro. Hasta ahora preparamos el terreno; aquí construimos la pieza que convierte tu proyecto en una app *AI-native*: un **servidor MCP** con una **herramienta** que un asistente de IA puede descubrir y llamar. Cuando termines, podrás abrir Claude (o cualquier cliente MCP) y pedirle algo que resuelva *tu* código.

## La idea en una frase

Recuerda el capítulo 1: una app tradicional ofrece una interfaz para una persona; una app AI-native ofrece **capacidades** para un asistente. En MCP, cada capacidad se llama **herramienta** (*tool*). Una herramienta es, en esencia, tres cosas:

- Un **nombre** y una **descripción** en lenguaje natural (para que el asistente sepa cuándo usarla).
- Un **esquema de entrada**: qué argumentos necesita y de qué tipo.
- Un **handler**: el código que se ejecuta y devuelve un resultado.

El asistente lee la descripción, decide si la herramienta encaja con lo que pide el usuario, la llama con los argumentos correctos y explica el resultado. Ese ciclo es el latido de toda app AI-native:

![El ciclo de vida de una llamada MCP, de descubrir la herramienta a explicar el resultado.](ciclo-mcp.png)

## Instala el paquete oficial

Laravel tiene un paquete de primera parte para esto: **`laravel/mcp`**. Dentro de tu proyecto `fitpulse`:

```bash
$ composer require laravel/mcp
$ php artisan vendor:publish --tag=ai-routes
```

El primer comando añade el soporte de MCP. El segundo crea un archivo de rutas dedicado, `routes/ai.php`, donde registrarás tus servidores. La idea es la misma que en `routes/web.php`, pero en lugar de páginas web, expones herramientas para asistentes.

> **Nota.** `laravel/mcp` avanza rápido (los ejemplos de esta edición se probaron con la versión 1.4). Los nombres exactos de clases o comandos pueden variar entre versiones; la documentación oficial, en `laravel.com/docs/mcp`, es tu fuente de verdad. Lo que **no** cambia es el concepto: servidor, herramienta, esquema, handler. Apréndete el concepto y la sintaxis la resuelves siempre.

## Crea tu primera herramienta

Vamos a exponer algo simple pero real: una herramienta que devuelve un resumen del último entrenamiento del usuario. Genera el andamiaje con Artisan:

```bash
$ php artisan make:mcp-tool LatestActivity
```

Esto crea una clase en `app/Mcp/Tools/LatestActivity.php`. Ábrela y déjala así; reconocerás las tres partes:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\ResponseFactory;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

// 1) La descripción: el asistente la lee para decidir cuándo usarla.
#[Description('Devuelve el entrenamiento más reciente del usuario: tipo, duración, distancia y frecuencia cardíaca media.')]
class LatestActivity extends Tool
{
    // 2) El esquema de entrada: qué argumentos acepta (ninguno obligatorio).
    public function schema(JsonSchema $schema): array
    {
        return [
            'days' => $schema->integer()
                ->description('Cuántos días hacia atrás buscar.')
                ->default(7),
        ];
    }

    // 3) El handler: el código que se ejecuta y devuelve el resultado.
    public function handle(Request $request): Response|ResponseFactory
    {
        // El asistente puede enviar cualquier cosa: valida siempre.
        $request->validate(['days' => 'integer|min:1|max:90']);

        // Datos de ejemplo. En el capítulo 4 vendrán de la API real
        // y usaremos "days" para acotar la búsqueda.
        $activity = [
            'tipo' => 'Carrera',
            'duracion_min' => 42,
            'distancia_km' => 7.3,
            'fc_media' => 154,
        ];

        return Response::make(Response::text(
            "Tu actividad más reciente fue: {$activity['tipo']}, "
            . "{$activity['distancia_km']} km en {$activity['duracion_min']} min, "
            . "con {$activity['fc_media']} ppm de media."
        ))->withStructuredContent($activity);
    }
}
```

La respuesta lleva dos cosas: un **texto** que cualquier asistente entiende y los mismos **datos estructurados**, por si el cliente quiere usarlos.

Fíjate en la disciplina: la **descripción** está escrita *para el asistente*, no para un humano que lee documentación. Es una parte del código donde escribir bien en español (o inglés) importa tanto como escribir bien el PHP. Si la descripción es vaga, el asistente no sabrá cuándo llamarla.

## Registra el servidor

Una herramienta se ofrece a través de un servidor. Créalo con Artisan:

```bash
$ php artisan make:mcp-server FitPulseServer
```

En `app/Mcp/Servers/FitPulseServer.php`, añade tu herramienta a la lista:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\LatestActivity;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Attributes\Instructions;
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Version;

#[Name('FitPulse')]
#[Version('1.0.0')]
#[Instructions('Consulta los datos de actividad física del usuario.')]
class FitPulseServer extends Server
{
    protected array $tools = [
        LatestActivity::class,
    ];
}
```

Y dale una dirección en `routes/ai.php`:

```php
<?php

use App\Mcp\Servers\FitPulseServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/fitpulse', FitPulseServer::class);
```

Eso es todo: un servidor que ofrece una herramienta en la ruta `/mcp/fitpulse` de tu app.

> **Cuidado.** Si el asistente no "ve" una herramienta nueva, comprueba primero que está en la lista `$tools`. Si habías guardado las rutas en caché, ejecuta `php artisan route:clear`. Y si sigue igual, vuelve a conectar el servidor en tu cliente: muchos leen la lista de herramientas solo al conectar.

## Pruébalo desde un asistente

Antes de usar un asistente, comprueba la herramienta por separado. Con el servidor de desarrollo en marcha (`php artisan serve`), abre otra terminal y lanza el inspector:

```bash
$ php artisan mcp:inspector mcp/fitpulse
```

Si ahí funciona, conecta tu cliente MCP. En todos le das un nombre y la dirección de tu servidor. Con Claude Code, por ejemplo:

```bash
$ claude mcp add --transport http fitpulse http://localhost:8000/mcp/fitpulse
```

> **Nota.** `localhost` solo existe en tu máquina. Un asistente que corre en la nube, como los de la web o el móvil, no puede llegar a él: para esos necesitarás una dirección pública con HTTPS, que veremos en el capítulo 6.

Una vez conectado, prueba a escribirle al asistente algo natural:

> *"¿Cómo fue mi último entrenamiento?"*

Si todo está bien, el asistente **descubrirá** tu herramienta `LatestActivity`, la **llamará**, recibirá el resumen y te lo **explicará** con sus propias palabras. Acabas de cerrar, por primera vez, el ciclo completo de una app AI-native: el usuario habló, el asistente usó *tu* código, y nadie abrió un dashboard.

> **Con IA.** Este es un momento perfecto para apoyarte en tu copiloto. Un buen *prompt*: *"Tengo esta clase de herramienta MCP en Laravel. Añade un mensaje de error claro, en español, para cuando `days` no esté entre 1 y 90. Muéstrame solo el método `handle` modificado."* Pedir cambios pequeños y acotados —y revisarlos— es mucho más productivo que pedir "hazme toda la app".

## Un apunte de diseño: herramientas pequeñas y honestas

La tentación del principiante es crear una herramienta gigante que "haga todo". Resiste. Los asistentes eligen mejor entre varias herramientas pequeñas y bien descritas que ante una sola enorme y ambigua. Una buena herramienta hace **una cosa**, la describe con claridad y devuelve datos estructurados. En los próximos capítulos añadiremos varias (sueño, HRV, tendencias), cada una enfocada.

## Resumen del capítulo

- Una **herramienta MCP** son tres cosas: nombre/descripción, esquema de entrada y handler.
- Instalaste el paquete oficial `laravel/mcp`, creaste tu primera herramienta con `make:mcp-tool`, la añadiste a un servidor y le diste una dirección en `routes/ai.php`.
- Aprendiste que la **descripción** se escribe *para el asistente*: es tan importante como el código.
- Cerraste por primera vez el **ciclo de vida MCP**: descubrir, llamar, ejecutar, responder, explicar.
- Comprobaste la herramienta con el **inspector** antes de conectar un asistente.
- Regla de diseño: muchas herramientas pequeñas y honestas superan a una sola gigante.

En el **Capítulo 4** reemplazamos los datos de ejemplo por datos reales: conectaremos una API externa mediante **OAuth** y aprenderemos a guardar y refrescar tokens de forma segura.
