# Guía: trabajar la página con Claude Code

## Las palabras que vas a oír

- **Repositorio (repo):** la carpeta del proyecto en GitHub. Guarda cada versión, así que nada se pierde.
- **Commit:** una "foto" guardada de los cambios, con una nota de qué se hizo.
- **Rama (branch):** una copia para probar cambios sin tocar la versión publicada. La principal se llama `main`.
- **Pull request (PR):** la propuesta de pasar los cambios de una rama a `main`. Tú la revisas y le das **Merge** para aprobarla.
- **Netlify:** donde vive la página publicada. Cada vez que algo entra a `main`, se actualiza sola.

## Primera vez

1. Abre la app de Claude en tu compu y entra a la pestaña **Code**.
2. Elige el repositorio `MasterSensualFlow-web`.
3. Escribe lo que quieres. Claude lee `CLAUDE.md` solo, así que ya sabe del evento y del diseño.

## Cómo pedir cosas (ejemplos)

Empieza con algo chico para agarrarle la onda:

- "Cambia el texto de la portada a: ..."
- "Haz que los botones sean más redondos."
- "Muéstrame cómo se ve en celular."

Luego cosas más grandes:

- "Antes de cambiar nada, dime 3 ideas para que la portada se sienta menos como cualquier página de eventos."
- "Haz que las brasas de la portada se muevan más cuando bajo con el scroll."
- "Agrega una sección 'Cuerpo · Mente · Alma' con una columna para cada palabra."
- "Agrega una galería con las fotos de la carpeta img/galeria."

Trucos:

- Pide **primero el plan**: "Explícame qué vas a hacer antes de hacerlo".
- Si algo no te gusta: "Regrésalo como estaba".
- Si no entiendes algo: "Explícamelo como si nunca hubiera programado".
- Para fotos nuevas, súbelas a la carpeta `img/` en GitHub (botón **Add file → Upload files**) o arrástralas al chat de Claude.

## Cómo se publica un cambio

1. Claude hace los cambios en una rama y abre un **pull request**.
2. Tú abres el PR en GitHub, revisas, y si te gusta le das **Merge pull request**.
3. Netlify lo publica solo en un par de minutos.

## Conectar Netlify (una sola vez)

1. Entra a [netlify.com](https://www.netlify.com) y elige **Sign up → GitHub**.
2. **Add new site → Import an existing project → GitHub** y elige `MasterSensualFlow-web`.
3. No cambies nada en la configuración: es una página sencilla. Dale **Deploy**.
4. Netlify te da una dirección tipo `algo.netlify.app`. En **Site configuration → Change site name** puedes ponerle `mastersensualflow`.
5. Si luego compras un dominio propio, se conecta en **Domain management**.

## Cosas que vas a cambiar seguido

- **Revelar a una persona artista:** "Revela a Ozkar Hernández en la página, es de CDMX, especialista en bachata tradicional, su Instagram es bachateros_con_ashe". Si tienes su foto, súbela primero a `img/artistas/`.
- **Agregar fotos de ediciones pasadas:** súbelas a `img/galeria/` y pide "Agrega a la galería las fotos nuevas de img/galeria".
- **Cambiar el horario:** "En el horario del sábado, la masterclass ahora es a las 17:30".
- **Cambiar un precio:** "La preventa ahora cuesta $2,150". El termómetro se ajusta solo.
