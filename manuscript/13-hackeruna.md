# Capítulo 13. Hackeruna: varios agentes en un mismo repo

Hackeruna es un sitio de noticias y proyectos: Angular delante y WordPress detrás. En ese repo trabaja más de un agente. Como en cualquier equipo, el problema deja de ser escribir código y pasa a ser no pisarse.

## Un archivo para el relevo

Un agente nuevo no recuerda lo que hizo el anterior. `HANDOFF.md` resuelve ese vacío: explica qué es el repo, cómo se trabaja en él y qué debe saber quien llega.

Un buen relevo responde a cuatro preguntas:

1. ¿Qué es esto y dónde está cada parte?
2. ¿Quién puede hacer qué?
3. ¿Qué no se debe tocar sin permiso?
4. ¿Qué quedó a medias?

Debe ser corto. Si crece demasiado, separa la documentación y deja aquí solo los enlaces.

## Reglas de convivencia

- **Un agente por defecto para el código.** Los demás intervienen cuando se les pide.
- **Una rama por agente**, con su nombre delante: `claude/...` o `hermes/...`.
- **Una copia de trabajo para cada uno**, con `git worktree`, para que no compartan archivos a medio editar.
- **Nada va directo a `main`.** Todo termina en un pull request.
- **El despliegue lo decide una persona.**

Crear una copia de trabajo es un solo comando:

```bash
git worktree add ../mi-proyecto-claude -b claude/mejora-buscador
```

## La IA que revisa también se protege

Cada pull request puede recibir la revisión automática de un modelo. Eso añade un riesgo: el revisor lee texto que escribió otra persona, y ese texto puede intentar darle órdenes.

Por eso conviene:

- Dar al revisor solo los permisos que necesita.
- No ejecutarlo con secretos sobre código que llega de un fork.
- Tratar el contenido del pull request como datos, nunca como instrucciones.
- Dejar la decisión final a una persona.

## Este libro funciona igual

El libro que lees vive en un repo abierto, con historial, cambios revisables y una lista de lo pendiente. Los capítulos 9 a 13 se prepararon con un agente, a partir de la documentación y el código de cada proyecto. Qué se cuenta y cuándo se publica lo decide una persona.

Si encuentras un error, abre un issue. Es el mismo método, aplicado al texto.

## Lo que te llevas

- Escribe el relevo antes de necesitarlo.
- Aísla a cada agente con su rama y su copia de trabajo.
- Un revisor automático es otra entrada que hay que proteger.
- Las personas deciden qué se fusiona y qué se publica.

**Ejercicio.** Escribe el `HANDOFF.md` de tu proyecto en menos de una página. Dáselo a un agente en una conversación nueva y pídele que te explique el repo. Lo que responda mal es lo que falta.

## Para seguir

Has llegado al final. Empezaste con una herramienta que devolvía datos inventados y terminas con un método para que varios agentes trabajen en un producto real sin pisarse. Las librerías de este libro cambiarán; las preguntas siguen sirviendo: qué puede salir mal, cómo lo compruebo y quién decide. Ve y construye.
