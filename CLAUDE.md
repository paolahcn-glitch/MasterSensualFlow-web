# Master Sensual Flow 2027 · notas para Claude

Quien trabaja aquí es Paola, organizadora del evento. Está aprendiendo a usar Claude Code y no programa. Háblale en español, explica en palabras simples qué cambiaste y por qué, y antes de cambios grandes cuéntale el plan en 2 o 3 líneas.

## El evento
- Master Sensual Flow, tercera edición. Bachata, centrado en la técnica del baile social.
- 16, 17 y 18 de abril de 2027 (Paola lo cambió el 17 dic 2026; antes la página decía solo 17 y 18).
- En la sección de competencia, Roots y One vs One están ocultos (atributo `hidden`) hasta que Paola diga que se publiquen.
- Sede: Centro Social y Cultural Ícaro, C. Amado Nervo 53, Col. Agricultura, Ciudad de México. Explanada grande y piso de arriba abierto. No se permite alcohol.
- Incluye clases, masterclass, Jack and Jill (pasa a Geneva World Bachata Cup), Jam Sessions (con Bachata Social Congress Colombia) y tres noches de social.
- Full Pass por fases: Lanzamiento $1,850 (30 nov al 31 dic 2026), Preventa $2,100 (1 ene al 28 feb 2027), Última fase $2,400 (1 mar al 10 abr 2027). La venta cierra el 10 de abril.
- Pago solo por transferencia SPEI, sin comisiones. El boleto con QR llega por correo cuando se valida el pago.
- La inscripción al Jack and Jill es aparte, con su propio pago, y solo para quien tiene Full Pass.
- Instagram: @masterssensualflow (con doble s).

## Identidad visual 2027
- Fuego rojo/naranja sobre fondo casi negro. Logo con flama. Lema "Cuerpo · Mente · Alma". "MSF Tercera edición".
- NO usar el morado de la edición 2026.
- Tipografías: Oswald (títulos), Montserrat (texto), desde Google Fonts. Paola NO quiere letra gótica ni degradados dentro de las letras ("se ve de puesto de tacos"): acentos en rojo sólido. Estilo "fuego urbano": colores del póster, sellos, estrellas de 4 puntas y texto vertical.
- Los colores están como variables al inicio del `<style>` de `index.html` (`--noche`, `--brasa`, `--vino`, `--rojo`, `--fuego`, `--ambar`, `--oro`, etc.).

## Reglas técnicas
- Es una página estática: un solo `index.html` con CSS y JavaScript adentro, e imágenes en `img/`. No hace falta instalar nada.
- Debe verse bien en celular (la mayoría de la gente entra desde Instagram).
- El registro real vive en la app de Google Apps Script de la boletera. La página enlaza a `/registro`, y el archivo `_redirects` (de Netlify) lo manda a la dirección de la boletera. Si la dirección de la boletera cambia, solo se cambia en `_redirects`.
- Nunca pongas datos privados en este repositorio (CLABE, correos de asistentes, PIN de staff): el repositorio es público.
- Todo texto va en lenguaje incluyente: formas neutras o desdobladas ("quienes asistan", "competidoras y competidores"). Nada de "todes", "x" ni "@".

## Datos fáciles de cambiar (al inicio del `<script>` de `index.html`)
- `FASES`: precios y fechas del Full Pass. El termómetro y el botón de la portada se actualizan solos.
- `ARTISTAS`: las personas artistas ya anunciadas. Las tarjetas que faltan para llegar a `TOTAL_ARTISTAS` salen como "Por revelar". Fotos en `img/artistas/`.
- `GALERIA`: fotos y videos de ediciones pasadas, guardados en `img/galeria/`. Si está vacía se ven espacios "Muy pronto".
- El horario está escrito directo en el HTML, en la sección `id="horario"`, y es tentativo.
