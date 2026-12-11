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
identificándose como `gnometeca`. La base guarda el HTML original comprimido, así que releer el formato no
vuelve a pedir nada a la web.

## Tebeosfera

[Tebeosfera](https://www.tebeosfera.com/) tampoco tiene API ni volcado; su `robots.txt` permite sus sitemaps
públicos, de donde sale el índice (~44.000 colecciones, ~490.000 números, `tebeosfera.db`). Cada ficha se pide
solo al elegir un ejemplar, con pausa de 1,5 s, página comprimida e identificación `gnometeca`.

## Grand Comics Database (GCD)

Se importa un volcado SQLite oficial (descarga manual desde comics.org, cuenta gratuita) y se genera un índice
local de ediciones en español (`gcd_es.db`, ~40 MB) con historias y créditos. El sitio web de comics.org está
detrás de Cloudflare: las peticiones automáticas no pueden acceder a sus páginas ni a su CDN de imágenes, por eso
la navegación de fichas de GCD se hace dentro de un panel WebKit real (como un navegador), nunca por scraping.

Como último recurso, si con «Usar esta ficha» el número de la ficha abierta no está en el índice local (es nuevo o de un
país que no se importa), se consulta la **API pública** de comics.org (`/api/`, no está detrás de Cloudflare): ficha,
serie y editorial, tres peticiones con pausa de 2 s e identificación `gnometeca`. Da los mismos metadatos que el
índice local, pero no la portada (su CDN sigue bloqueado), y no sustituye la búsqueda por texto: la API no permite
buscar, solo consultar un número o una serie por su id.

## ComicVine

API pública gratuita, con límite de peticiones por clave. Se usa bajo demanda (botón «Buscar en ComicVine» o
Enter), nunca de forma automática.

## Wikipedia

Solo al pulsar un personaje: una consulta a la API oficial de la Wikipedia en español. De cada artículo se muestran
los datos y la imagen de su ficha lateral, la introducción y las secciones, con el enlace y su licencia (CC BY-SA
4.0). Solo se abre directamente si el artículo trata claramente de ese nombre; si no, se ofrece elegir.

## Tu Official Handbook y tus libros del juego de rol

La aplicación no trae nada de ellos ni modifica tus archivos. Todo se lee en tu equipo:

- **Handbook** (CBZ/CBR que añadas): el índice se crea leyendo con `tesseract` el nombre que encabeza cada página
  de datos. La ficha en tablas se lee de la página, que queda debajo para comprobarla. En español, apartados,
  etiquetas y valores comunes salen de un glosario propio, y altura y peso en el sistema métrico.
- **Gamer's Handbook of the Marvel Universe de TSR** (PDF): el índice sale de la hoja «Contents» de cada libro
  (unos segundos por libro; necesita `poppler-utils` y `tesseract`). De cada ficha se leen las siete
  características, salud, karma, datos y textos. Las sumas de salud y karma se comprueban y se avisa si no cuadran;
  una cifra mal leída solo se corrige si la suma pide la que corresponde al rango leído, y se marca. Lo que no se
  lee se marca con «?». En las fichas de grupo que no se pueden separar con seguridad se enseñan solo las páginas.

La lectura es por OCR y puede fallar: las páginas son la referencia y **Editar** permite corregir. Las correcciones
se guardan aparte y mandan sobre lo leído y lo traducido. «Traducir» solo envía, cuando se pulsa, los datos y textos
pendientes de ese personaje (no las páginas) a Google o, si lo eliges, a tu modelo en una sesión aparte.

Lo que añades a un poder se guarda en `rpg.json` como dato estructurado, separado de lo leído del libro: niveles, daño
con una **clave fija en inglés** para su tipo (`Shooting`, `Energy`…), defensas por tipo con claves propias, datos
libres, imagen, mejoras y formas (con datos distintos por forma), con un **tipo** (Ataque, Defensa, Alteración o
Equipamiento) y **manifestaciones** con nombre propio como hijos, a un solo nivel; cada poder, objeto y manifestación lleva
un identificador interno estable y puede llevar un efecto sobre otro personaje. Un vehículo es el objeto de tipo
Equipamiento que tiene al menos dos de Cuerpo, Control y Velocidad como hijos (o, en datos anteriores, como datos
sueltos); qué poder otorga un objeto ya no se deduce, solo cuenta si lo marcas. Los datos guardados antes se migran con
copia de seguridad previa, acotada a `rpg.json` y `rpg-es.json`. «Rellenar desde el texto» se hace en tu equipo, sin red ni modelos, igual que el marcado de niveles en las
descripciones: en español, las palabras corrientes («bueno», «normal») solo cuentan si el inglés del libro nombra ese
nivel o van junto a «rango», «intensidad» o «nivel».

**Google Imágenes** es una ventana WebKit con sesión efímera que navegas tú; la aplicación no lee ni recorre los
resultados y solo descarga la imagen que eliges.

## Asistente de IA (Agent Client Protocol)

La aplicación arranca `opencode acp` y habla con él por JSON-RPC; no hay terminal ni otro agente. Los permisos, las
herramientas y el proveedor los decide la configuración de OpenCode: la aplicación no aprueba, rechaza ni filtra
nada. La portada no se envía hasta que el modelo previsto está puesto. Antes de la tarea hay un turno de saludo, sin
imagen y con los permisos denegados.

El **reparto de un texto** envía las frases numeradas y solo se aceptan números como respuesta. Para saber si te has
quedado **sin cuota** se leen, del registro de OpenCode, solo las líneas nuevas de los procesos de la propia aplicación.

## Panel web embebido (WebKitGTK)

Las webs de las fuentes se pueden ver en un `WebKit.WebView` real (las fichas se muestran por defecto en el panel
propio). Detalles relevantes:

- **User-Agent**: el de fábrica de WebKit (un «Safari Version/60.5» inexistente, fallo conocido de la librería).
  Se probó a cambiarlo por uno de Chrome, pero eso hacía que Cloudflare bloqueara la comprobación «no soy un
  robot» de GCD (un WebKit real que dice ser Chrome resulta más sospechoso). Se revirtió.
- **Cookies**: no se guardan en disco. GCD necesita `cf_clearance` (su cookie anti-robots de Cloudflare) para no
  quedarse en «Un momento…»; Tebeosfera y Universo Marvel se consultan sin cookies.
- **Filtrado de contenido**: en Tebeosfera y Universo Marvel se bloquean la medición y la publicidad (en Universo
  Marvel, Google AdSense y su aviso de consentimiento); en GCD solo la medición de visitas de Cloudflare Insights.
  Reglas en `ui/webfilter.py`.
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
