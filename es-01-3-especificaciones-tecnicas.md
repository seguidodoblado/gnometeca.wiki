# Especificaciones técnicas

## Fuentes de identificación

| Fuente | Alcance | Red | Compara portada |
|---|---|---|---|
| **Tu colección** | Los cómics que ya tienes indexados | No, local | Sí (hash perceptual) |
| **Grand Comics Database (GCD)** | Ediciones en español (volcado importado) | No, local tras importar | No (el volcado no incluye portadas) |
| **Universo Marvel** | 31 editoriales de ediciones españolas de Marvel | Sí, una página por ficha consultada | Sí |
| **Tebeosfera** | Toda la historieta editada en España, cualquier editorial | Sí, una página por ficha consultada | Sí |
| **ComicVine** | Cualquier edición, mejor para americanas | Sí, API oficial | Sí |
| **Código de barras** (`zbarimg`) | Coincidencia exacta en GCD | No, local | No aplica |

### Orden de resultados

Al escribir el título: primero **tu colección**, luego **Tebeosfera**, **Universo Marvel** y **GCD**. Con una
portada abierta: primero tu colección y el código de barras exacto, después por parecido de portada el resto.

### Comparación de portadas

Hash perceptual (dHash) de 256 bits, tolerante a escala, compresión y márgenes. GCD no puede compararse
visualmente porque su volcado descargable no incluye imágenes (solo texto y código de barras).

## Universo Marvel

[fichas.universomarvel.com](https://fichas.universomarvel.com/) no tiene API ni volcado público. La aplicación
descarga una página de índice por editorial (31 peticiones espaciadas) para construir
`universomarvel.db`, y después una ficha por ejemplar solo cuando se elige, con pausa entre peticiones e
identificándose como `comic-identify`. La base guarda el HTML original comprimido, así que releer el formato no
vuelve a pedir nada a la web.

## Tebeosfera

[Tebeosfera](https://www.tebeosfera.com/) tampoco tiene API ni volcado; su `robots.txt` permite sus sitemaps
públicos, de donde sale el índice (~44.000 colecciones, ~490.000 números, `tebeosfera.db`). Cada ficha se pide
solo al elegir un ejemplar, con pausa de 1,5 s, página comprimida e identificación `comic-identify`.

## Grand Comics Database (GCD)

Se importa un volcado SQLite oficial (descarga manual desde comics.org, cuenta gratuita) y se genera un índice
local de ediciones en español (`gcd_es.db`, ~40 MB) con historias y créditos. El sitio web de comics.org está
detrás de Cloudflare: las peticiones automáticas no pueden acceder a sus páginas ni a su CDN de imágenes, por eso
la navegación de fichas de GCD se hace dentro de un panel WebKit real (como un navegador), nunca por scraping.

Como último recurso, si con «Usar esta ficha» el número de la ficha abierta no está en el índice local (es nuevo o de un
país que no se importa), se consulta la **API pública** de comics.org (`/api/`, no está detrás de Cloudflare): ficha,
serie y editorial, tres peticiones con pausa de 2 s e identificación `comic-identify`. Da los mismos metadatos que el
índice local, pero no la portada (su CDN sigue bloqueado), y no sustituye la búsqueda por texto: la API no permite
buscar, solo consultar un número o una serie por su id.

## ComicVine

API pública gratuita, con límite de peticiones por clave. Se usa bajo demanda (botón «Buscar en ComicVine» o
Enter), nunca de forma automática.

## Panel web embebido (WebKitGTK)

Las fichas de GCD y Universo Marvel se muestran en un `WebKit.WebView` real. Detalles relevantes:

- **User-Agent**: el de fábrica de WebKit (un «Safari Version/60.5» inexistente, fallo conocido de la librería).
  Se probó a cambiarlo por uno de Chrome, pero eso hacía que Cloudflare bloqueara la comprobación «no soy un
  robot» de GCD (un WebKit real que dice ser Chrome resulta más sospechoso). Se revirtió.
- **Cookies**: no se guardan en disco. GCD necesita `cf_clearance` (su cookie anti-robots de Cloudflare) para no
  quedarse en «Un momento…»; Universo Marvel necesita las suyas para recordar el consentimiento de cookies dentro
  de la misma sesión; a Tebeosfera se le bloquean todas.
- **Filtrado de contenido**: en Tebeosfera se bloquean medición y publicidad de terceros (Google Tag Manager,
  Analytics, Ads, Ahrefs, Tailwind CDN) y las imágenes de anuncios propios; en GCD solo se bloquea la medición de
  visitas de Cloudflare Insights. Reglas en `ui/webfilter.py`.
- **Limitación conocida**: esta versión de WebKitGTK no soporta await de Promesas JavaScript, y las imágenes de
  GCD no se pueden leer por `fetch()` ni por `<canvas>` (bloqueadas por Cloudflare/CORS), por lo que «Usar esta
  ficha» en GCD no compara portada (sí lo hacen Universo Marvel y Tebeosfera).

## Formato de metadatos

`ComicInfo.xml`, compatible con Kavita, Komga y ComicTagger. Soporta CBZ, RAR (4 y 5, con el programa `rar` para
escribir) y 7-Zip.

## Idioma de la interfaz

La interfaz está en español y en inglés, con `gettext`: el español es el idioma fuente de los textos y el inglés se
lee del catálogo `po/en.po` (compilado a `.mo` al construir el paquete y en el CI, no se versiona). El idioma se elige en
**Ajustes** (Sistema, Español o English; guarda la elección y reinicia la aplicación conservando el cómic abierto). Con
«Sistema» se toma el del escritorio o la variable `$LANGUAGE`; cualquier otro idioma cae en español.

No se traduce lo que es dato o clave: los campos de `ComicInfo.xml`, las variables del patrón de nombres, los nombres
de fuentes y tiendas y lo que se escribe en los archivos del usuario (así un mismo cómic queda igual con cualquier
idioma). Para añadir o corregir una traducción, ver `po/README.md` del repositorio.

Ver también: [Solución de problemas](es-01-7-solucion-problemas), [Glosario](es-01-8-glosario).
