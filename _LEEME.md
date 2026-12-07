# _LEEME · Portafolio de Olimpo (olimpo-web/portafolio)

Mapa de esta carpeta. Es la **raíz del repo `codecap2.github.io`** (GitHub Pages) y el sitio de marca del estudio Olimpo. Sitio en vivo: https://codecap2.github.io/
Dominio técnico de **Hefesto** (construcción). La marca/logo/voz se deciden con **Aurora** (ver `Olimpo/Apolo/Marca`).

## Qué SÍ se publica (el sitio)
- `index.html` — la página (una sola, con secciones y "templos" por #hash).
- `css/estilo.css` — todos los estilos. Se carga con `?v=<versión>`; subir la versión en cada cambio.
- `js/` — JavaScript, un módulo por tema:
  - `idioma.js` (ES/EN) · `sonido.js` (audio WebAudio + grabaciones) · `cielo.js` (día/noche, clima real, estaciones, fiestas, fase lunar) · `panteon.js` (15 dioses + códice + templos) · `fiestas.js` (adornos de temporada) · `detalles.js` (botones "probar en vivo").
- `img/` — imágenes (logo, isotipo, vistas previas de trabajos, íconos).
- `sonidos/` — audio del sitio (ambiente, dioses, fuegos, música), por tema.
- `demos/artista/` — demo "Estudio Aurora" (concepto de página de artista).
- `robots.txt` (buscadores sí, bots de entrenamiento de IA no) · `sitemap.xml` · `_headers` (CSP a la medida; inerte en GitHub Pages, listo para Cloudflare).

## Qué NO se publica (taller local)
GitHub Pages usa Jekyll (no hay `.nojekyll`), así que **ignora todo lo que empieza con `_`**. Además, lo siguiente está **sin rastrear en git** (ni siquiera llega al repo):
- `_bocetos.html` — bocetos del wordmark del logo (territorio de Aurora).
- `_LEEME.md` — este mapa.

**Movidos / bajados (6 dic 2026, orden quirúrgico):**
- `_laboratorio/` (~96 MB de experimentos) se movió a `olimpo-web/_laboratorio` (fuera de la carpeta del sitio).
- El **CV se bajó del sitio** (anonimato): ya no se publica ni se enlaza desde el códice. Respaldo en `olimpo-web/_respaldo/CV_IECS_2026.pdf`. Por ahora; se puede volver a poner una versión sin datos.

## Reglas al trabajar aquí
- Nada se publica sin el "sí" de Capitán. Vista previa local antes de publicar.
- Cache-busting: subir `?v=` al tocar CSS/JS.
- Voz enigmática y humilde, sin tics de IA. Recursos libres con crédito.
- No borrar; mover con plan a la vista.
