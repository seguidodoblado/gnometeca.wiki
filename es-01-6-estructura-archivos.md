# Estructura de archivos

## Datos de usuario

La primera vez que arranca viniendo del nombre anterior de la aplicación, mueve las carpetas `~/.config/comic-identify`, `~/.local/share/comic-identify` y `~/.cache/comic-identify` a `gnometeca` (sin copiar nada). Si la carpeta nueva ya existe, no mezcla nada y deja la antigua como estaba. Las copias de seguridad `comic-identify-*.zip` se siguen listando y restaurando.

| Ruta | Contenido |
|---|---|
| `~/.config/gnometeca/config.json` | Ajustes, clave de ComicVine y ancho que has dado a los paneles (permisos 600) |
| `~/.local/share/gnometeca/gcd_es.db` | Índice local de GCD (ediciones en español) |
| `~/.local/share/gnometeca/universomarvel.db` | Índice y fichas guardadas de Universo Marvel |
| `~/.local/share/gnometeca/tebeosfera.db` | Índice y fichas guardadas de Tebeosfera |
| `~/.local/share/gnometeca/library.db` | Índice de tu colección (pestaña Colección: lista y estantería visual) |
| `~/.local/share/gnometeca/handbook.json` | Índice de tu Official Handbook y fichas elegidas |
| `~/.local/share/gnometeca/handbook-es.json` | Traducciones, correcciones, correcciones del inglés y nombres en español de esas fichas |
| `~/.local/share/gnometeca/rpg.json` | Índice de tus libros del juego de rol, con las fichas corregidas en el taller |
| `~/.local/share/gnometeca/rpg-es.json` | Traducciones, correcciones, correcciones del inglés y nombres en español de esas fichas |
| `~/.local/share/gnometeca/rpg-images/` | Tus imágenes de las fichas del juego de rol (WebP) |
| `~/.local/share/gnometeca/records.db` | Lo ya leído de las fichas de tus libros (se puede borrar: se vuelve a leer) |
| `~/.local/share/gnometeca/assistants.json` y `asistentes/` | Tus plantillas de asistente, con su fondo e icono |
| `~/.local/share/gnometeca/comicvine.db`, `comicvine.json` y `comicvine-es.json` | Personajes de ComicVine consultados (caché de un mes), el que elegiste y sus traducciones |
| `~/.local/share/gnometeca/renames.log` | Registro de renombrados (para deshacer) |
| `~/.local/share/gnometeca/metadata.log` | Registro de escrituras de metadatos (para deshacer) |
| `~/.cache/gnometeca/logos` | Logotipos de editoriales descargados |
| `~/.cache/gnometeca/icons` | Iconos de las webs (desplegable y créditos) |
| `~/.cache/gnometeca/miniaturas` | Miniaturas de las páginas de las fichas (se rehacen solas) |
| `~/.cache/gnometeca/ai` | Carpeta de trabajo del asistente de IA (solo la portada) |
| `~/.cache/gnometeca/webkit` y `~/.local/share/gnometeca/webkit` | Caché y cookies del panel WebKit (sin cookies persistentes salvo `cf_clearance` de GCD, en memoria) |
| `~/.local/share/gnometeca/logos` | Logotipos de editorial que añade el propio usuario |

## Logotipos de editorial personalizados

Para las editoriales sin logotipo propio, se puede guardar un `.png`, `.jpg` o `.svg` en
`~/.local/share/gnometeca/logos` con el nombre que indica la ayuda de la etiqueta (p. ej. `ediciones-b.png`).
Para las 8 editoriales con logotipo automático (Forum, Panini, Vértice, Planeta DeAgostini, ECC, Zinco, Norma,
Bruguera) el archivo se busca por su nombre corto exacto (`forum.png`, `ecc.png`…); para el resto, por coincidencia
de palabras (ya que Tebeosfera, antes de consultar una ficha, solo da el trozo de editorial de su dirección web).

## Copias de seguridad

Cada copia es un `.zip` con los índices (colección, GCD, Universo Marvel, Tebeosfera, Handbook y juego de rol, con sus traducciones, correcciones e imágenes, y los personajes de ComicVine que elegiste; no los libros ni la lectura de las fichas, que se rehace), los ajustes y los registros
de deshacer, más un manifiesto con el SHA-256 de cada archivo. De tus imágenes van las que usa alguna ficha. Se
elige la carpeta destino en **Ajustes**. Al cerrar se hace una automática solo si algo ha cambiado (la ventana
desaparece y la copia termina por detrás) y se conservan las 5 últimas de serie; las manuales no se borran solas. Los
propios cómics **no** forman parte de la copia.

## Archivos instalados por el paquete

| Ruta | Contenido |
|---|---|
| `/usr/bin/gnometeca` | Lanzador: fija `PYTHONPATH` y ejecuta `python3 -m gnometeca` |
| `/usr/share/gnometeca/` | Código de la aplicación (`gnometeca/`, con las traducciones compiladas) y su icono |
| `/usr/share/applications/gnometeca.desktop` | Entrada del menú de aplicaciones |
| `/usr/share/icons/hicolor/scalable/apps/gnometeca.svg` | Icono |
| `/usr/share/man/man1/gnometeca.1.gz` y `/usr/share/man/es/man1/gnometeca.1.gz` | Página de manual, en inglés y en español |
| `/usr/share/doc/gnometeca/` | `copyright` y `changelog.Debian.gz` |

Hasta la 0.41.1 la aplicación se instalaba en `/opt/comic-identify`.

## Código fuente (repositorio)

```
src/gnometeca/
│
│   # ── Arranque y versión
├── __init__.py        # Versión del paquete y método de entrada de GTK (IBus → «simple»)
├── __main__.py        # Punto de entrada (python -m gnometeca)
├── cli.py             # Órdenes de línea de comandos (buscar en el índice local)
│
│   # ── Identificación
├── identify.py        # Lógica de identificación y candidatos
├── barcode.py         # Lectura del código de barras de la portada (zbarimg)
├── covers.py          # Extracción de la portada de CBZ/CBR
├── hashing.py         # Hash perceptual de portadas y comparación
├── library.py         # Índice local de portadas de la colección
├── collection.py      # Series de la colección y sus huecos
├── collectionfill.py  # «Metadatos colección»: busca el resto de números de una serie y empareja los archivos
├── shelf.py           # La estantería visual: Tipo → Franquicia/País → Categoría → Serie → números
│
│   # ── Fuentes de datos
├── gcd.py             # Índice y acceso a Grand Comics Database
├── gcd_api.py         # API pública de comics.org: último recurso en «Usar esta ficha»
├── universomarvel.py  # Cliente e índice de Universo Marvel
├── umficha.py         # Parser de fichas de Universo Marvel
├── tebeosfera.py      # Cliente e índice de Tebeosfera
├── tbficha.py         # Parser de fichas de Tebeosfera
├── comicvine.py       # Cliente mínimo de la API de ComicVine
├── wikipedia.py       # Personajes en la Wikipedia en español (su API oficial)
├── wikiarticle.py     # Partes de un artículo de Wikipedia que enseña el panel
├── personajes.py      # Fichas de personajes de Universo Marvel: índice y enlaces
├── charsearch.py      # Buscador de personajes en lo que ya tienes, sin red
├── catalogview.py     # Qué enseña el panel de los catálogos (sin interfaz)
├── handbook.py        # Tu Official Handbook como fuente de personajes
├── glossary.py        # Apartados y valores del Handbook ya en español
├── rpg.py             # Tus Gamer's Handbook de TSR como fuente de personajes
├── rpgindex.py        # Lee la hoja «Contents» de un Gamer's Handbook
├── rpgtables.py       # Tablas de características con varias columnas (Thor), a partir de las palabras de la página
├── rpgfixes.py        # Fichas del juego de rol corregidas a mano, dentro de rpg.json
├── rpgimages.py       # Tus imágenes para esas fichas (carpeta rpg-images/)
├── rpgworkshop.py     # Lógica del taller de fichas: estado de cada ficha, mover entre personajes
├── readcache.py       # Lo ya leído de las fichas (records.db): no repite el OCR
├── thumbs.py          # Miniaturas de las páginas, guardadas en la caché
├── imagecut.py        # Recortar una imagen y quitarle el fondo (sin interfaz)
├── retouch.py         # Retocar a mano un recorte: pincel y deshacer (sin interfaz)
├── cvcharacters.py    # Personajes de ComicVine: búsqueda, ficha en apartados y trozos a traducir
├── cvpowers.py        # Los poderes de ComicVine por familias
├── pagelayout.py      # Cuentas de la ventana de páginas: apilado, centrado y zoom
├── rpgrecord.py       # Texto de una ficha de TSR: características, datos y textos
├── gtranslate.py      # Traducir con Google sin clave
├── levels.py          # Niveles en palabras del Manual: su escalón en cada escala
├── reflist.py         # Las relaciones de apariciones, una por entrada
├── versions.py        # Versiones de un personaje (libros) y su rótulo
├── boosts.py          # Lo que añades a una ficha de rol y las mejoras que dan
├── rpgsummary.py      # Resumen de poderes, equipamiento, vehículos y defensas
├── rpgforms.py        # Datos personales de cada forma
├── rankwords.py       # Dónde se nombra un nivel en la descripción de un poder
├── units.py           # Unidades del alcance y de la munición
├── textsub.py         # Cambiar una palabra o un nombre por otro en un texto
├── textlayout.py      # Reparte un texto largo en párrafos y listas sin tocar sus palabras
├── layouts.py         # Pide al asistente ese reparto y guarda el que aceptes
├── personas.py        # Plantillas de asistente
├── sources.py         # Webs de búsqueda y tiendas
│
│   # ── Metadatos, nombres y exportación
├── comicinfo.py       # Lectura/escritura de ComicInfo.xml en CBZ/CBR/CB7
├── metadata.py        # Escritura de metadatos en lote, con registro para deshacer
├── metaform.py        # Lógica del formulario de metadatos (sin interfaz)
├── naming.py          # Nombres normalizados de archivo según un patrón
├── renamer.py         # Renombrado seguro de archivos y carpetas, con deshacer
├── tools.py           # Programas externos (unrar, rar, 7z) sin que pregunten nada
│
│   # ── Aplicación
├── backup.py          # Copias de seguridad y restauración
├── settings.py        # Ajustes persistentes (clave de ComicVine, carpetas, ancho de los paneles)
├── legacy.py          # Migración desde el nombre anterior: mueve ajustes, datos y caché a la carpeta nueva
├── assistant.py       # Asistente de IA: tu OpenCode, en el panel de la aplicación
├── acp.py             # Cliente de Agent Client Protocol (JSON-RPC)
├── quota.py           # Detecta en el registro de OpenCode que el asistente se ha quedado sin cuota
├── translate.py       # Traducir una ficha con el asistente, en sesión aparte
├── chatmarkup.py      # Markdown de las respuestas, en marcado de Pango
├── chatapps.py        # Preguntar en las aplicaciones de Claude y ChatGPT
│
│   # ── Recursos
├── assets/
│   ├── gnometeca.svg   # Icono de la aplicación
│   └── icons/               # Iconos simbólicos propios (Handbook, juego de rol, Uatu, traducir, categorías de la
│                             #   estantería, ajustar al ancho/alto del lector)
│
│   # ── Idioma (paquete i18n/)
├── i18n/
│   ├── __init__.py    # Traducciones con gettext: _(), ngettext() e install()
│   └── en/LC_MESSAGES/gnometeca.mo   # Catálogo inglés compilado (no se versiona)
│
│   # ── Interfaz gráfica (paquete ui/)
└── ui/
    ├── __init__.py    # Paquete de la interfaz
    ├── gui.py         # Punto de entrada de la interfaz (run_gui)
    ├── window.py      # Ventana principal (Window, ensamblada con los mixins) y la aplicación GTK
    ├── constants.py   # Constantes de la interfaz y CSS
    ├── widgets.py     # Carga de GTK, iconos, botones y cuadro de notas
    ├── identify.py    # Pestaña «Identificar»: portada, búsqueda y candidatos
    ├── results.py     # Filas de resultados y logotipos de editorial
    ├── preview.py     # Panel derecho: ficha web o nativa de la fuente elegida
    ├── viewer.py      # Abre el lector al ampliar una página o desde la estantería
    ├── comic_reader.py # Lector de cómics: carrusel, miniaturas, ajustes de imagen, lupa y modo manga
    ├── metadata.py    # Diálogo de metadatos (ComicInfo.xml) de archivos y carpetas
    ├── fillcollection.py # Ventana de «Metadatos colección»: parejas por número y portada, y asistente de pendientes
    ├── normalizers.py # Normalizar nombres de archivos y carpetas
    ├── assistant.py   # Asistente de IA (conversación con OpenCode)
    ├── catalog.py     # Panel propio de Universo Marvel, Tebeosfera y GCD
    ├── localpanel.py  # Panel de «Colección»: tu serie y ese archivo
    ├── charpanel.py   # Buscador de personajes
    ├── handbook.py    # Tu Official Handbook: Ajustes y su pestaña
    ├── rpgpanel.py    # Libros de TSR: Ajustes y pestaña «Juego de rol»
    ├── rpgrecordview.py # Ficha del juego de rol: tablas, traducción y correcciones
    ├── rpgmedia.py    # Imagen del personaje y miniatura de las páginas, en la cabecera de la ficha
    ├── extractor.py   # Extraer, recortar y retocar la imagen de una ficha
    ├── retouchview.py # El lienzo del retoque, con zoom y pincel
    ├── pageviewer.py  # Ventana grande de páginas: rueda para moverse, Mayús + rueda para el zoom
    ├── taller.py      # Taller de fichas: lista, paneles por personaje, sliders, imágenes y traducción
    ├── workshop.py    # Cómo se abre el taller desde la ventana principal
    ├── cvpanel.py     # Personajes de ComicVine: pestaña, lista para elegir y traducción
    ├── powerchips.py  # Las etiquetas de poderes, en filas que se adaptan
    ├── rpgchart.py    # Gráfico de estrella de las características
    ├── rpgscale.py    # Las tres escalas de un nivel, desplegadas bajo su banda
    ├── arranged.py    # Caja que coloca ella misma a sus hijos
    ├── replacebar.py  # La fila «Sustituir en todo» de los editores de fichas
    ├── layoutbar.py   # Textos largos maquetados y «Maquetar con el asistente»
    ├── confirm.py     # «Restablecer» una ficha: botón y confirmación
    ├── recordlayout.py# Disposición de una ficha según el ancho del panel
    ├── versionrow.py  # La fila «Versión» de las fichas
    ├── unitinput.py   # Casillas de alcance y munición: cantidad y unidad
    ├── wrapline.py    # Línea de dos grupos que pasa a dos si no caben
    ├── uatu.py        # Panel de conversación con el asistente
    ├── chatapps.py    # Menú «Preguntar en el chat» y barra de copia
    ├── library.py     # Pestaña «Colección»: lista de series y estantería visual
    ├── shelfview.py   # Estantería visual: rejilla de portadas por niveles, zoom y «Catalogar»
    ├── shelfmap.py    # Mapa de Tipo de la estantería (OpenStreetMap vía libshumate)
    ├── settings.py    # Pestaña «Ajustes»: claves, fuentes, tema, idioma, «Acerca de»
    ├── backup.py      # Copias de seguridad y restauración (diálogos)
    ├── theming.py     # Tema claro/oscuro e iconos de cada modo
    ├── icons.py       # Iconos (favicon) de las webs
    ├── logos.py       # Resolución de logotipos de editorial
    └── webfilter.py   # Reglas de bloqueo de contenido del panel WebKit
```

En la raíz del repositorio, además del código:

```
po/
├── gnometeca.pot # Plantilla con todos los textos traducibles
├── en.po              # Traducción al inglés
└── README.md          # Cómo extraer, traducir y compilar
i18n-extract.sh        # Regenera la plantilla y actualiza los .po
i18n-compile.sh        # Compila los .po en los .mo de src/gnometeca/i18n/
tests/test_i18n.py     # Pruebas del idioma y de la coherencia del catálogo
tests/test_gui.py      # Lanza las pruebas de la interfaz en un entorno aislado
tests/gui/             # Flujos sobre la ventana real (test_flows.py), su andamiaje (conftest.py) y dobles (fakes.py)
tests/covers.py        # Portadas sintéticas para las pruebas
tests/test_packaging.py # Comprueba que debian/control coincide con el paquete construido
build-deb.sh           # Construye el .deb
debian/                # Ficheros del paquete (changelog, control, rules, copyright, lanzador, manuales…)
```

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
