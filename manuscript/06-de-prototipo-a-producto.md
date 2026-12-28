# Capítulo 6. De prototipo a producto: planes, despliegue y seguridad

Tienes una app que funciona en tu máquina y hace algo genuinamente útil. Convertirla en un **producto** significa tres cosas: que la gente pueda pagarla (planes), que viva en internet (despliegue) y que no se rompa ni te expongan (seguridad). Este capítulo es menos código y más criterio; es el que separa un proyecto de fin de semana de algo que puedes cobrar.

## Planes: el disparador de upgrade debe *sentirse*

El error más común al monetizar es regalar demasiado. Si tu plan gratuito ya incluye las herramientas más útiles sin límite, el usuario avanzado no tiene ninguna razón para pagar: le diste lo mejor gratis. Un plan de pago funciona cuando cruzar la frontera **se siente**: o porque topas con un límite, o porque al pagar desbloqueas un valor que antes no existía.

Por eso conviene estructurar los planes por **profundidad de datos y proactividad**, no por cantidad de herramientas:

- **Gratis**: herramientas básicas, historial de 30 días, solo reactivo (responde cuando preguntas).
- **Pro** (~7 USD/mes): historial completo, *digest* semanal, alertas inteligentes. Es decir: proactividad.
- **Coach** (19–39 USD/mes): el digest de *varios* atletas para un entrenador.

Fíjate en la lógica: lo que separa Gratis de Pro no es "más herramientas", sino **profundidad** (historial completo) y **proactividad** (el digest que construiste en el capítulo 5). Eso es un valor que se siente.

> **Nota estratégica.** El plan **Coach** suele ser el camino de conversión más fuerte, y no por casualidad: es un gasto de negocio. Un entrenador que cobra a sus atletas justifica fácilmente 29 USD/mes como herramienta de trabajo; un consumidor individual, en cambio, sopesa cada suscripción. "Gasto de negocio" es una motivación más durable que "capricho personal". Por eso vale la pena que tu arquitectura (recuerda `forAthlete()`) esté lista para multi-atleta desde temprano.

Técnicamente, un plan es apenas un campo en el usuario y unas comprobaciones. Laravel Cashier integra Stripe para los cobros; una vez cobrado, marcas `$user->plan = 'pro'` y tus herramientas y jobs consultan ese campo para decidir qué ofrecer.

```php
public function handle(Request $request): Response|ResponseFactory
{
    if ($request->user()->plan === 'free' && $request->integer('days', 7) > 30) {
        return Response::error(
            'El historial de más de 30 días es una función Pro.'
        );
    }
    // ...
}
```

Ese pequeño `error` no es un castigo: es el disparador de upgrade, colocado exactamente donde el usuario avanzado siente el límite.

## Despliegue: sácalo de tu máquina

"Funciona en mi máquina" no es un producto. Necesitas que corra en un servidor accesible por internet, con HTTPS. Tienes varias opciones, de más a menos gestionadas:

- **Plataformas gestionadas** (como Laravel Cloud o Forge + un VPS): despliegas con poco esfuerzo, ellas se encargan del servidor, los certificados y las colas.
- **Un VPS a mano**: más control, más trabajo. Instalas PHP, un servidor web, la base de datos y configuras tú los certificados.

En cualquier caso, hay dos cosas que no puedes olvidar:

1. **Las variables de entorno.** Tu `.env` local no viaja al repositorio; en producción, defines esos mismos secretos en el panel del servicio. El `client secret` de Garmin, la clave del LLM, la de Stripe: todas viven ahí, cifradas y fuera del código.
2. **El scheduler y las colas.** Tu digest semanal solo se envía si algo ejecuta el planificador de Laravel de forma continua. En producción eso es una tarea del sistema (un cron que llama a `schedule:run` cada minuto) y, para el trabajo pesado, un *worker* de colas.

> **Cuidado.** Al desplegar, actualiza la *redirect URI* de OAuth: en local apuntaba a `localhost`, pero el proveedor rechazará ese callback en producción. Tu app debe registrar la URL pública real. Es un fallo tan común como frustrante de diagnosticar.

## Seguridad: lo mínimo no negociable

No hace falta ser experto en seguridad para no cometer los errores grandes. Cumple esta lista y estarás por delante de la mayoría:

- **Secretos fuera del código.** Ya lo sabes: `.env`, nunca el repo.
- **Tokens cifrados en reposo.** El cast `encrypted` del capítulo 4.
- **HTTPS siempre.** Sin excepciones; los tokens no viajan en claro.
- **Límite de tasa en las herramientas.** Un usuario (o un asistente en bucle) no debería poder llamar tu herramienta mil veces por minuto. El `throttle` que pusiste en la ruta del servidor en el capítulo 4 hace justo eso; ajusta el número a tu caso.
- **Permisos mínimos.** Al pedir *scopes* de OAuth, pide solo lo que necesitas leer. Menos permisos, menos riesgo, más confianza del usuario.
- **Documenta tu postura de seguridad.** Una página simple que explique qué datos guardas, cómo los cifras y qué permisos pides. En un producto que toca datos de salud, esa transparencia es un diferenciador, no un trámite.

## Diferénciate donde importa

Una realidad del mercado: la ventana de "ser el primero" se cierra rápido. Otros ofrecerán conexiones parecidas. Tu diferenciación duradera no será "llegué primero", sino cosas más difíciles de copiar: acceso de **lectura y escritura** (no solo leer datos, también actuar), **seguridad documentada**, y el plan **Coach** multi-atleta. Construye hacia esas fortalezas.

## Resumen del capítulo

- Estructura los planes por **profundidad y proactividad**, no por cantidad de herramientas; el disparador de upgrade debe **sentirse**.
- El plan **Coach** (gasto de negocio) suele convertir mejor que el consumidor individual; ten la arquitectura lista para multi-atleta.
- Despliega en un servicio con HTTPS, define los **secretos** en el panel, y asegura que el **scheduler y las colas** corran de verdad (o el digest no se envía).
- Actualiza la **redirect URI** de OAuth al pasar a producción.
- Cumple la lista mínima de seguridad: secretos fuera del código, tokens cifrados, HTTPS, límite de tasa, permisos mínimos y una postura de seguridad documentada.

En el **Capítulo 7** ponemos el producto frente a usuarios reales: canales de distribución, las normas de cada comunidad, y por qué reactivar vale más que adquirir.
