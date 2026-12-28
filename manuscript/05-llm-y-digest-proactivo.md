# Capítulo 5. IA de verdad: el LLM y el digest proactivo

Hasta aquí, tu app responde cuando le preguntan. En este capítulo aprende a **hablar** (a convertir datos fríos en lenguaje cálido usando un modelo de lenguaje) y a **adelantarse** (a hacer trabajo por su cuenta, sin que nadie pregunte). Ese segundo salto —de reactivo a proactivo— es, para muchos productos AI-native, la diferencia entre "curioso" y "imprescindible".

## Dos IAs, no las confundas

Recupera la anatomía del capítulo 1. Hay dos lugares donde aparece la IA:

- El **asistente del usuario** (Claude, ChatGPT…), que tú no controlas y que llama a tus herramientas.
- La **API de LLM que tu app llama por su cuenta**, que sí controlas y programas.

Este capítulo trata de la segunda. Tu app va a usar un modelo de lenguaje como una herramienta interna, igual que usa una base de datos: le manda datos, le pide un texto, recibe la respuesta.

## Llamar a un modelo desde tu código

Laravel tiene un *AI SDK* oficial que ofrece una interfaz única para varios proveedores (OpenAI, Anthropic, Gemini y otros). Instálalo y publica su configuración:

```bash
$ composer require laravel/ai
$ php artisan vendor:publish --provider="Laravel\Ai\AiServiceProvider"
$ php artisan migrate
```

Guarda la clave de tu proveedor en `.env` (por ejemplo, `ANTHROPIC_API_KEY` u `OPENAI_API_KEY`) y elige el que usarás por defecto en `config/ai.php`. La forma es simple: das unas **instrucciones** fijas, envías un *prompt* y recibes texto.

```php
use function Laravel\Ai\agent;

$resumen = (string) agent(
    instructions: 'Eres un entrenador cercano y motivador.',
)->prompt($prompt);
```

El SDK lo llama **agente**: un modelo con instrucciones y, si quieres, con herramientas propias. Para un resumen no hacen falta herramientas. Si prefieres el cliente de tu proveedor, el patrón es idéntico: construir un prompt, enviarlo, leer la respuesta. Lo que importa no es la librería, sino **el prompt**.

## El prompt importa más que el modelo

Una lección incómoda pero liberadora: para tareas de resumen como esta, **la calidad del prompt influye más que el tamaño del modelo**. Un modelo mediano con un prompt excelente supera a uno enorme con un prompt perezoso. Compara.

Prompt perezoso:

> *"Resume estos datos de fitness."*

Prompt cuidado:

```php
$prompt = <<<TXT
Eres un entrenador cercano y motivador. Con estos datos de los últimos
7 días de {$user->name}, escribe un resumen breve (4-5 frases), en segunda
persona, cálido pero honesto. Destaca UNA cosa positiva y UNA a vigilar.
No inventes datos que no estén aquí. No uses tecnicismos.

Datos:
- Sueño medio: {$data['sleep_avg']} h
- HRV media: {$data['hrv_avg']} ms
- Entrenamientos: {$data['workouts']}
- Carga vs. semana anterior: {$data['load_delta']}%
TXT;
```

La diferencia es enorme: rol, tono, longitud, estructura, y una regla de oro (*no inventes datos*) que reduce las alucinaciones. Escribir buenos prompts es una habilidad de producto, no un truco.

> **Con IA.** Puedes usar tu copiloto para *mejorar tus propios prompts*. Un buen meta-prompt: *"Este es el prompt que le paso a un LLM para generar un resumen de entrenamiento. Critícalo: ¿qué ambigüedades tiene, qué podría hacer que alucine, cómo lo harías más robusto?"*.

## De reactivo a proactivo: el digest semanal

Ahora lo interesante. En vez de esperar a que el usuario pregunte, tu app va a **enviarle** cada semana un resumen por email. Este *digest proactivo* es, además, tu primera función de pago: algo que el plan gratuito no ofrece.

El trabajo completo, cada semana, tiene este pipeline:

![El pipeline del digest proactivo: del scheduler que despierta al email que se envía.](pipeline-digest.png)

### Una abstracción reusable desde el día uno

Antes de escribir el job, define un servicio que encapsule "generar el digest de un atleta". Lo llamamos `DigestService::forAthlete()`. ¿Por qué molestarse? Porque más adelante venderás un plan **Coach** donde un entrenador recibe el digest de *varios* atletas. Si desde hoy la lógica vive en `forAthlete()`, el plan Coach será un bucle sobre atletas, no una reescritura.

```php
use function Laravel\Ai\agent;

class DigestService
{
    public function __construct(private GarminTokenService $tokens) {}

    public function forAthlete(User $athlete): string
    {
        $token  = $this->tokens->validAccessTokenFor($athlete);
        $data   = $this->pullLastSevenDays($token);
        $prompt = $this->buildPrompt($athlete, $data);

        return (string) agent(
            instructions: 'Eres un entrenador cercano. No inventes datos.',
        )->prompt($prompt);
    }
}
```

Los dos métodos que faltan son tuyos: `pullLastSevenDays()` pide los datos al proveedor, como en el capítulo 4, y `buildPrompt()` arma el prompt cuidado de antes.

> **Nota.** Al llamar a un modelo externo, envías datos de tu usuario a un tercero. Manda solo lo que el resumen necesita (¿hace falta el nombre completo?) y cuéntalo en tu política de privacidad.

### El job programado

Laravel tiene un *scheduler*: defines tareas y él las corre a la hora indicada. Crea un comando de Artisan:

```bash
$ php artisan make:command SendWeeklyDigests
```

Cambia su firma a `digests:send-weekly`. Su núcleo recorre a los usuarios de pago y, para cada uno, genera y envía el digest —evitando duplicados con una tabla de control:

```php
public function handle(DigestService $digests): void
{
    User::where('plan', 'pro')->each(function (User $athlete) use ($digests) {
        // Deduplicación: si ya le enviamos el digest de esta semana, saltar.
        if (UserAlert::sentThisWeek($athlete, 'weekly_digest')) {
            return;
        }

        try {
            $summary = $digests->forAthlete($athlete);
            Mail::to($athlete)->send(new WeeklyDigestMail($summary));
            UserAlert::record($athlete, 'weekly_digest');
        } catch (GarminTokenExpired $e) {
            // Si su Garmin se desconectó, email de reconexión en vez de fallar.
            Mail::to($athlete)->send(new ReconnectGarminMail());
        }
    });
}
```

Y lo programas (en `routes/console.php` o el planificador), por ejemplo los lunes a las 8:00:

```php
Schedule::command('digests:send-weekly')->weeklyOn(1, '08:00');
```

> **Nota.** La tabla `user_alerts` con `sentThisWeek()` no es un adorno: los trabajos programados a veces se ejecutan dos veces (reintentos, despliegues). Sin deduplicación, un usuario recibiría el mismo correo repetido, que es la forma más rápida de perder su confianza.

Ese control cabe en un modelo pequeño, con una tabla de dos columnas (`user_id` y `type`) más las fechas:

```php
class UserAlert extends Model
{
    protected $fillable = ['user_id', 'type'];

    public static function sentThisWeek(User $user, string $type): bool
    {
        return static::where('user_id', $user->id)
            ->where('type', $type)
            ->where('created_at', '>=', now()->startOfWeek())
            ->exists();
    }

    public static function record(User $user, string $type): void
    {
        static::create(['user_id' => $user->id, 'type' => $type]);
    }
}
```

Protege de un segundo envío posterior, no de dos ejecuciones simultáneas. Para eso, añade `->withoutOverlapping()` a la tarea programada. En el capítulo 12 volvemos sobre este problema.

### Costo bajo control con procesamiento por lotes

Generar cientos de resúmenes con un LLM cuesta dinero. Si tus digests no son urgentes (y uno semanal no lo es), usa la **API de lotes** (*Batch API*) del proveedor: envías todas las peticiones juntas y las recoges más tarde, normalmente a menor precio. Suele requerir el cliente propio del proveedor en lugar del *AI SDK*. Es la diferencia entre pagar taxi individual y compartir el autobús.

### Valida antes de escalar

Un principio que te ahorrará meses: **valida el digest semanal antes de construir alertas diarias o entrega por WhatsApp**. Es tentador construir las tres cosas a la vez, pero si el resumen semanal por email no engancha, las otras tampoco lo harán. Lanza una, mídela, aprende, y solo entonces amplía. Para probar sin esperar al lunes, crea un comando de prueba que genere el digest de un solo usuario:

```bash
$ php artisan digests:test --user=1
```

## Resumen del capítulo

- Distinguiste las **dos IAs**: el asistente del usuario y el LLM que tu app llama por su cuenta.
- Llamaste a un modelo desde tu código (con el *AI SDK* de Laravel o el cliente de tu proveedor) y aprendiste que **el prompt pesa más que el modelo**.
- Diste el salto de reactivo a **proactivo** con un *digest* semanal por email —tu primera función de pago.
- Encapsulaste la lógica en `DigestService::forAthlete()` para reutilizarla en el futuro plan Coach.
- Añadiste **deduplicación** (`user_alerts`), manejo de tokens caducados, **Batch API** para el costo, y un comando de prueba.
- Grabaste el principio: **valida antes de escalar**.

En el **Capítulo 6** convertimos este prototipo en un producto: planes de pago con un disparador de upgrade que se *sienta*, despliegue y seguridad.
