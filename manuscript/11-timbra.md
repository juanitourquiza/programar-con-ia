# Capítulo 11. Timbra: IA donde equivocarse cuesta

Timbra es un SaaS de facturación electrónica para varias empresas, que empieza por Ecuador. Una factura no es una pantalla más: tiene efectos fiscales. Es un buen lugar para aprender qué decisiones no se delegan a un agente.

## Auditar antes de reutilizar

Había dos repositorios antiguos de facturación. Lo tentador era pedirle a la IA que los modernizara. Lo primero fue pedirle una auditoría, sin tocar nada.

El resultado cambió el plan: la lógica fiscal estaba dentro de controladores muy grandes, y las únicas pruebas eran las de ejemplo del framework. Se decidió empezar de nuevo y traer solo lo que superara una revisión, pruebas y el contraste con la normativa vigente.

La auditoría también dejó escrito lo que **no** había comprobado. Pídelo siempre: un informe sin límites declarados parece más seguro de lo que es.

## Los estados dicen la verdad

En facturación hay palabras que se parecen y no significan lo mismo:

| Estado | Qué significa |
|---|---|
| Recibida | La solicitud llegó |
| Aprobada | Una persona la revisó |
| Pagada | Se registró el dinero |
| Autorizada | La administración tributaria la aceptó |

Si el código o el agente las mezclan, alguien creerá que tiene una factura válida cuando no la tiene. Por eso la regla está escrita en las instrucciones del proyecto: una solicitud aprobada nunca se describe como una factura emitida.

## Reintentar sin duplicar

Una aplicación envía una venta y se corta la red. ¿Llegó? Si la envía otra vez, podría duplicarla. La solución es una clave de idempotencia, un identificador que acompaña a la operación:

```http
POST /api/v1/integration/invoice-requests
Idempotency-Key: cita-184-finalizada
```

- Misma clave y mismo contenido: devuelve la solicitud que ya existe.
- Misma clave y contenido distinto: la rechaza con un `409`.

La segunda regla se olvida con facilidad, y es la que descubre errores en quien llama.

## Autorizaciones que no se suponen

Las instrucciones de Timbra dicen qué no puede hacer un agente por su cuenta: emitir facturas reales, procesar pagos o desplegar a producción. Cada una necesita un permiso explícito y puntual.

Esas reglas no están solo en un documento. El envío al entorno de pruebas de la administración tributaria está apagado por defecto y hay que activarlo a propósito. **Una instrucción orienta al agente; un control en el código lo detiene.**

## Lo que te llevas

- Pide primero una auditoría y exige que declare sus límites.
- Nombra los estados según lo que de verdad ocurrió.
- Toda operación con dinero necesita idempotencia.
- Lo irreversible se bloquea en el código, no solo en las instrucciones.

**Ejercicio.** Haz una lista de las acciones irreversibles de tu proyecto. Junto a cada una anota qué la detiene hoy: ¿una instrucción o un control?
