# Publicar en Leanpub

La 2.ª edición actualiza el libro existente (`leanpub.com/programar-con-ia`). Así se conserva la dirección y quienes ya lo tienen reciben la nueva versión.

El repositorio es la fuente: primero se cambia aquí y después se lleva a Leanpub. La edición en español está en la rama `main` y la inglesa en la rama `en`; cada una tiene su carpeta `manuscript/`.

## Publicar una versión

1. Actualiza `CHANGELOG.md` y sube los cambios a GitHub.
2. Lleva el texto a Leanpub:
   - **Con membresía Pro o superior:** elige el modo de escritura GitHub en cada libro e indica su rama. Leanpub lee `manuscript/` directamente.
   - **Sin ella:** copia los capítulos cambiados al editor web. Allí los nombres no llevan `.md`.
3. Genera la vista previa y revísala completa.
4. Publica y crea una etiqueta en Git.
