# Encuesta (arkencuesta.netlify.app)

Aquí va `index.html` de la encuesta publicada. Es un solo archivo de unos 110 KB, con los logos y las fotos del equipo incrustados.

Cómo conseguirlo: descárgalo de https://arkencuesta.netlify.app (Claude te lo puede bajar) y guárdalo aquí como `encuesta/index.html`.

Puntos clave del archivo:
- `EQUIPO`: clave `?v=` → nombre, foto y página de reservas de Google Calendar de cada vendedor.
- `GENERAL`: agenda que se usa cuando el link no trae `?v=`.
- Envía las respuestas a Netlify Forms (`encuesta-app`), con el campo `vendedor`.
- Después de Netlify Forms llama a la Edge Function `lead-encuesta` (función `enviarLead`), así el prospecto aparece solo en Clientes de ARK, asignado al vendedor del link.

## Versión en inglés (`en/index.html` → arkencuesta.netlify.app/en/)

- Mismo diseño, vendedores (`/en/?v=clave`) y preguntas. Solo cambia el texto visible.
- Envía al mismo formulario `encuesta-app` y a `lead-encuesta` con los **valores en español** (cada opción es `[icono, valor, descripción, texto en inglés]`), para que el proceso de venta la lea igual.
- Marca el idioma con `[Encuesta en inglés]` al inicio de `comentarios`. También envía `idioma = English`, pero en la prueba del 21-dic-2026 Netlify no guardó ese campo: la marca confiable es la de `comentarios`.
- El campo `idioma` está declarado en el formulario estático de `index.html` (español). Si cambias preguntas, opciones o `EQUIPO` ahí, cámbialas también aquí.
