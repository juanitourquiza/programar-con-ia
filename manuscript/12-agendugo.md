# Capítulo 12. Agendugo: reutilizar sin copiar

Agendugo es un SaaS de reservas y agenda para negocios de servicios. Cuando empezó ya existían dos bases de las que partir: una aplicación de reservas hecha para un solo negocio, y Timbra. La pregunta era cuál copiar.

## La base que más se parece no siempre es la mejor

La aplicación de reservas parecía la opción evidente, porque ya tenía citas y horarios. Pero estaba pensada para un único negocio y un único calendario. Añadir «empresa» a cada tabla, consulta y permiso habría sido reescribirla.

Timbra no tenía agenda, pero sí lo difícil de añadir después: separación entre empresas, accesos y estructura de proyecto. Se decidió usar Timbra como esqueleto y la aplicación de reservas como referencia del dominio.

**La regla:** parte de la base que ya resuelve lo más difícil de cambiar, no de la que tiene más pantallas parecidas.

Con IA esto pesa más. Generar pantallas es barato; corregir una mala base sigue siendo caro.

## Dos personas, el mismo turno

Dos clientes reservan las 10:00 a la vez. Ambos ven el hueco libre y ambos confirman. Si el código solo comprueba y luego guarda, tendrás dos citas en la misma hora.

Es un error clásico en el código generado, porque la versión ingenua pasa todas las pruebas que se ejecutan de una en una. La solución de Agendugo:

1. Abre una transacción.
2. Bloquea la fila del profesional.
3. Vuelve a comprobar que el turno sigue libre.
4. Guarda la cita y libera el bloqueo.

La segunda reserva espera, vuelve a comprobar y recibe un «ya no está disponible».

No basta con pedir «evita las dobles reservas». Pregunta **qué ocurre si dos peticiones llegan a la vez** y pide una prueba que lo demuestre.

## Dos productos que se hablan

Cuando una cita queda pagada por completo, Agendugo puede enviar la venta a Timbra para facturarla. No comparten base de datos, solo una API:

- Cada venta lleva una referencia externa que permite reconocerla.
- Si faltan datos del cliente, la venta puede quedar en espera en lugar de perderse.
- Agendugo consulta el resultado; no lo da por hecho.

Así cada producto puede cambiar por dentro sin romper al otro. Y un agente puede trabajar en uno sin tener que entender los dos.

## Decidir por escrito

El producto empieza por un sector, pero debe servir para otros. Esa decisión está en un documento corto: contexto, decisión y consecuencias. Dice qué se hace ahora y qué queda para una segunda fase.

Para una persona es memoria. Para un agente es más: sin ese documento, cada conversación nueva puede volver a proponer lo que ya descartaste.

## Lo que te llevas

- Elige la base por lo que cuesta cambiar.
- Pregunta siempre por la concurrencia.
- Integra por API, con referencias propias y estados que se consultan.
- Escribe también las decisiones que descartaste.

**Ejercicio.** Busca en tu proyecto un «comprobar y luego guardar». Escribe una prueba con dos peticiones simultáneas y mira qué pasa.
