# Toma de datos CE3X

App web para tomar datos en visitas a viviendas y locales y pasarlos después al programa CE3X (certificación energética). Incluye también cédula de habitabilidad por estancias, croquis con cotas y superficies, amianto con fotos y datos del encargo.

## Usar la app

Abre: **https://fdoingedif-droid.github.io/toma-datos-ce3x/**

- **Móvil (Android, Chrome):** menú ⋮ → *Instalar aplicación* / *Añadir a pantalla de inicio*.
- **iPhone (Safari):** botón Compartir → *Añadir a pantalla de inicio*.
- **Ordenador (Chrome o Edge):** icono de instalar en la barra de direcciones.

Funciona sin conexión una vez abierta por primera vez. Los datos se guardan solo en el propio dispositivo (no se suben a ningún servidor); para pasarlos a otro sitio usa *Resumen* o *Dropbox*.

## Dictado por voz

Pulsa el botón 🎤 y di el nombre de la casilla seguido de su valor, por ejemplo: «dirección calle Mayor 5, año de construcción 1975, superficie útil 85 coma 5». Rellena las casillas de la pestaña abierta.

- «Nueva ventana», «nueva fachada», «nuevo dormitorio», «nuevo elemento»: añade un elemento a la lista.
- «Ir a huecos», «pestaña equipos»…: cambia de pestaña.
- En Equipos, di primero el grupo: «calefacción…», «agua caliente…», «refrigeración…».

Funciona en Chrome, Edge y Safari y necesita conexión a internet mientras se dicta.

## Dropbox (subida directa)

La pestaña *Dropbox* sube el resumen, los datos, el croquis y las fotos a `/Bubis/CEE/<año>/<MES>/<dirección>/` (el mes es el de la primera subida de esa visita; si ya existe una carpeta del mes en castellano o catalán, se usa esa) sin pasar por el menú de compartir. Antes hay que crear una app propia de Dropbox (gratis, una sola vez):

1. Entra en https://www.dropbox.com/developers/apps → **Create app** → *Scoped access* → *Full Dropbox* → ponle un nombre.
2. En la pestaña **Permissions**, marca `files.content.write` y pulsa **Submit**.
3. En **Settings**, copia la **App key**.
4. En la app: pestaña Dropbox → pega la App key → *Abrir Dropbox y pulsar Permitir* → copia el código → pégalo → *Conectar*.

Si la App key se escribe en la constante `DBX_KEY` de `index.html`, no hará falta pegarla en cada dispositivo.

## Pestañas

General · Envolvente · Huecos · Equipos · Estancias · Croquis · Amianto · Resumen · Dropbox

## Publicar cambios

1. Edita `index.html`.
2. En `sw.js`, sube el número de `CACHE` (por ejemplo `ce3x-v2`) para que los dispositivos instalados reciban la nueva versión.
3. Sube los cambios a la rama `main`; GitHub Pages publica automáticamente.

## Archivos

- `index.html` — la app completa
- `manifest.webmanifest` — datos para instalarla
- `sw.js` — funcionamiento sin conexión
- `icon-192.png`, `icon-512.png` — iconos
