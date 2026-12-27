# ShipFrame: el método convertido en herramienta

Un agente de IA escribe código muy rápido. Eso no significa que entregue bien. Puede empezar a editar antes de entender la tarea, decir que las pruebas pasan sin haberlas ejecutado o aprobar su propio trabajo.

Puedes corregirlo con buenas instrucciones, pero tendrías que repetirlas en cada proyecto y en cada conversación. ShipFrame nace de ahí: es el método de trabajo escrito como archivos que el agente lee y sigue. Es de código abierto, con licencia MIT, y funciona con Claude Code, Codex, OpenCode y otros agentes que leen `AGENTS.md`.

## El recorrido de una tarea

```text
Contexto → Descubrir → Planificar → Probar primero → Implementar → Revisar → Evidencia → PR
```

Cada paso evita un fallo concreto:

| Paso | Qué evita |
|---|---|
| Contexto | Que el agente invente la arquitectura en vez de leerla |
| Planificar | Que resuelva un problema distinto del que pediste |
| Probar primero | Que escriba pruebas a la medida de su propio error |
| Revisar | Que quien escribe el código sea quien lo aprueba |
| Evidencia | Que «listo» signifique «creo que funciona» |

## Pruébalo

Dentro de un proyecto tuyo:

```bash
npx shipframe install --claude
npx shipframe init --dry-run
```

El primer comando lo instala para Claude Code. El segundo muestra el perfil que crearía para tu proyecto, sin escribirlo. Si te convence, repítelo sin `--dry-run`.

Después pide las cosas con normalidad:

```text
Planifica el issue 42 y divídelo en subtareas.
Implementa el límite de intentos del login según el plan, con las pruebas primero.
Revisa mis cambios antes de abrir el PR.
```

Si no tienes un proyecto a mano, `shipframe-demo` es un repo pequeño con issues reales para practicar.

## Un error, paso a paso

Supón que un formulario acepta fechas pasadas. Sin método, pides «arréglalo» y recibes un cambio que parece correcto. Con método:

1. El agente reproduce el error y escribe una prueba que falla.
2. Hace el cambio más pequeño que la hace pasar.
3. Ejecuta el resto de las pruebas.
4. Otro agente, que no escribió el código, revisa el cambio.
5. El PR incluye la salida real de los comandos.

La diferencia está en lo que recibes: además del código, la prueba de que funciona.

## Cuándo no usarlo

Una pregunta no necesita un plan y un cambio de texto no necesita cinco agentes. Cada paso cuesta tiempo y tokens. Usa el recorrido completo cuando un error salga caro, y una parte cuando no.

## Lo que te llevas

- Si repites una instrucción en cada conversación, escríbela en un archivo del repo.
- Pide evidencia, no afirmaciones.
- Separa a quien escribe de quien revisa, también cuando ambos son agentes.

**Ejercicio.** Toma el último error que corregiste con IA. ¿Había una prueba que fallara antes del cambio? Si no la había, escríbela ahora y comprueba que falla sin tu corrección.
