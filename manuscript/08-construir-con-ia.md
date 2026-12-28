# Capítulo 8. Construir con IA: el método detrás del método

Tu app ya está construida, y toca cerrar el círculo del título. Hasta aquí todo trató de construir *para* la IA: una app que un asistente usa. Este capítulo trata de la otra mitad: construir *con* IA. Porque la verdad detrás de todo lo que hiciste es que puedes hacerlo mucho más rápido —y aprender mucho más— si usas un asistente de IA como copiloto, con método. Incluso este libro se escribió así.

## La IA no reemplaza tu criterio; lo amplifica

Empecemos por lo importante, para que nada de lo que sigue se malinterprete: la IA es un acelerador extraordinario y un colaborador falible. Escribe código que a veces está mal, inventa detalles con total seguridad, y no sabe lo que no le contaste. Tu trabajo no desaparece: cambia. Pasas de *escribir cada línea* a *dirigir, revisar y decidir*. El criterio sigue siendo tuyo. Quien delega sin revisar no está programando con IA; está apostando.

## Dónde la IA brilla en un proyecto como este

A lo largo del libro fuiste viendo cajas "Con IA". Reunidas, dibujan un método. La IA rinde especialmente bien en:

- **Entender código ajeno o nuevo.** "Explícame este archivo línea por línea como si fuera nuevo en el framework." Ideal cuando aterrizas en Laravel o en `laravel/mcp`.
- **Escribir código acotado.** "Añade validación a este método", "escribe una migración para esta tabla". Tareas pequeñas y verificables.
- **Diseñar esquemas y estructuras.** "Dado que guardo tokens con caducidad y refresh, ¿qué columnas y qué índices tendría esta tabla?"
- **Escribir y criticar prompts.** Como viste en el capítulo 5, la IA mejora tus propios prompts.
- **Redactar textos de producto.** Descripciones de herramientas MCP, correos de onboarding, el primer comentario de Product Hunt.
- **Escribir pruebas.** "Genera pruebas para este servicio de refresh de token, incluyendo el caso en que el refresh falla."

## El método en cuatro hábitos

Programar con IA de forma seria se reduce a cuatro hábitos:

1. **Da contexto y sé específico.** La diferencia entre una respuesta genérica y una útil casi siempre está en el contexto. "Arréglalo" es una mala petición; "en este método, `days` puede llegar negativo y rompe la consulta; valida que esté entre 1 y 90 y devuelve un error claro" es una buena.
2. **Pide en trozos pequeños.** Cambios de un método, no reescrituras de toda la app. Los trozos pequeños se revisan; los grandes se aceptan a ciegas.
3. **Revisa siempre.** Lee cada línea que aceptas. Si no la entiendes, pide que te la expliquen antes de usarla. Nunca pegues código que no comprendas en algo que toca datos de usuarios.
4. **Cierra el bucle con pruebas.** Un cambio con una prueba que pasa es un cambio en el que puedes confiar. La IA te ayuda a escribir ambas mitades.

> **Con IA.** Existe una categoría de herramientas que llevan esto más lejos: agentes que trabajan dentro de tu proyecto (por línea de comandos o en el editor) y utilidades de primera parte como **Laravel Boost**, un servidor MCP que le da al asistente conocimiento profundo de *tu* app Laravel: tus modelos, tus rutas, tu configuración. Es, de nuevo, MCP —pero ahora al servicio de quien construye, no del usuario final. Otra vez, las dos direcciones de la flecha.

## Cómo se escribió este libro

No es un secreto: este libro se apoyó en IA en cada etapa, con el mismo método que acabas de leer. Se usó para estructurar el índice, para redactar y pulir borradores, para generar los diagramas, para verificar versiones y comandos actuales contra la documentación, y para traducir entre las dos ediciones. Pero cada decisión —qué enseñar, en qué orden, qué ejemplo, qué omitir— fue humana. La IA fue el copiloto incansable; el rumbo lo puso una persona. Ese reparto —la máquina acelera, tú decides— es exactamente el que te recomiendo para tu propio producto.

La segunda edición dejó una lección propia. Al revisarla apareció código de la primera que se leía muy bien y no funcionaba: usaba clases y métodos que las librerías no tienen. Se corrigió consultando la documentación oficial y ejecutando las piezas principales en un proyecto nuevo. Es el tercer hábito visto desde el otro lado: un ejemplo que parece correcto no es un ejemplo comprobado.

## El círculo completo

Piensa en lo que lograste. Empezaste sin saber qué era MCP. Montaste un entorno, creaste un proyecto, escribiste un servidor MCP con herramientas, conectaste datos reales con OAuth, llamaste a un LLM, construiste un digest proactivo, lo convertiste en un producto con planes y seguridad, y aprendiste a lanzarlo. Y lo hiciste programando **con** IA para construir algo **para** la IA.

Esa doble competencia —usar la IA como herramienta y construir productos que la IA usa— es, ahora mismo, una de las más valiosas que puedes tener. El asistente se convirtió en la nueva pantalla de inicio; tú ya sabes construir lo que vive detrás.

## Resumen del capítulo

- La IA **amplifica** tu criterio, no lo reemplaza: pasas de escribir cada línea a dirigir, revisar y decidir.
- Brilla en entender código, escribir cambios acotados, diseñar estructuras, mejorar prompts, redactar textos y escribir pruebas.
- Cuatro hábitos: **contexto y especificidad**, **trozos pequeños**, **revisar siempre**, **cerrar con pruebas**.
- Herramientas como **Laravel Boost** llevan MCP al lado de quien construye.
- Este libro se escribió con ese mismo método: la máquina acelera, la persona decide.

Ya tienes las dos mitades del oficio. En la **Parte 8** las verás trabajar en cinco proyectos reales. El **Capítulo 9** empieza por el método: qué pasa cuando estos cuatro hábitos dejan de depender de tu memoria y se convierten en una herramienta.
