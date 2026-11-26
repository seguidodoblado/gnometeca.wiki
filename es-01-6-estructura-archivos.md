# Estructura de archivos

## Datos de usuario

| Ruta | Contenido |
|---|---|
| `~/.config/comic-identify/config.json` | Ajustes y clave de ComicVine (permisos 600) |
| `~/.local/share/comic-identify/gcd_es.db` | Índice local de GCD (ediciones en español) |
| `~/.local/share/comic-identify/universomarvel.db` | Índice y fichas guardadas de Universo Marvel |
| `~/.local/share/comic-identify/tebeosfera.db` | Índice y fichas guardadas de Tebeosfera |
| `~/.local/share/comic-identify/library.db` | Índice de tu colección (Mi colección) |
| `~/.local/share/comic-identify/renames.log` | Registro de renombrados (para deshacer) |
| `~/.local/share/comic-identify/metadata.log` | Registro de escrituras de metadatos (para deshacer) |
| `~/.local/share/comic-identify/gcstar.log` | Registro de transferencias a GCstar (para deshacer) |
| `~/.cache/comic-identify/logos` | Logotipos de editoriales descargados |
| `~/.cache/comic-identify/icons` | Iconos de las webs (desplegable y créditos) |
| `~/.cache/comic-identify/ai` | Carpeta de trabajo del asistente de IA (solo la portada) |
| `~/.cache/comic-identify/webkit` y `~/.local/share/comic-identify/webkit` | Caché y cookies del panel WebKit (sin cookies persistentes salvo `cf_clearance` de GCD, en memoria) |
| `~/.local/share/comic-identify/logos` | Logotipos de editorial que añade el propio usuario |

## Logotipos de editorial personalizados

Para las editoriales sin logotipo propio, se puede guardar un `.png`, `.jpg` o `.svg` en
`~/.local/share/comic-identify/logos` con el nombre que indica la ayuda de la etiqueta (p. ej. `ediciones-b.png`).
Para las 8 editoriales con logotipo automático (Forum, Panini, Vértice, Planeta DeAgostini, ECC, Zinco, Norma,
Bruguera) el archivo se busca por su nombre corto exacto (`forum.png`, `ecc.png`…); para el resto, por coincidencia
de palabras (ya que Tebeosfera, antes de consultar una ficha, solo da el trozo de editorial de su dirección web).

## Copias de seguridad

Cada copia es un `.zip` con los índices (colección, GCD, Universo Marvel, Tebeosfera), los ajustes y los registros
de deshacer, más un manifiesto con el SHA-256 de cada archivo. Se elige la carpeta destino en **Ajustes**. El
`.gcs` de GCstar y los propios cómics **no** forman parte de la copia.

## Archivos instalados por el paquete

| Ruta | Contenido |
|---|---|
| `/usr/bin/comic-identify` | Lanzador: fija `PYTHONPATH` y ejecuta `python3 -m comic_identify` |
| `/usr/share/comic-identify/` | Código de la aplicación (`comic_identify/`, con las traducciones compiladas) y su icono |
| `/usr/share/applications/comic-identify.desktop` | Entrada del menú de aplicaciones |
| `/usr/share/icons/hicolor/scalable/apps/comic-identify.svg` | Icono |
| `/usr/share/man/man1/comic-identify.1.gz` y `/usr/share/man/es/man1/comic-identify.1.gz` | Página de manual, en inglés y en español |
| `/usr/share/doc/comic-identify/` | `copyright` y `changelog.Debian.gz` |

Hasta la 0.41.1 la aplicación se instalaba en `/opt/comic-identify`.

## Código fuente (repositorio)

```
src/comic_identify/
│
│   # ── Arranque y versión
├── __init__.py        # Versión del paquete y método de entrada de GTK (IBus → «simple»)
├── __main__.py        # Punto de entrada (python -m comic_identify)
├── cli.py             # Órdenes de línea de comandos (buscar en el índice local)
│
│   # ── Identificación
├── identify.py        # Lógica de identificación y candidatos
├── barcode.py         # Lectura del código de barras de la portada (zbarimg)
├── covers.py          # Extracción de la portada de CBZ/CBR
├── hashing.py         # Hash perceptual de portadas y comparación
├── library.py         # Índice local de portadas de la colección
├── collection.py      # Series de la colección y sus huecos
│
│   # ── Fuentes de datos
├── gcd.py             # Índice y acceso a Grand Comics Database
├── gcd_api.py         # API pública de comics.org: último recurso en «Usar esta ficha»
├── universomarvel.py  # Cliente e índice de Universo Marvel
├── umficha.py         # Parser de fichas de Universo Marvel
├── tebeosfera.py      # Cliente e índice de Tebeosfera
├── tbficha.py         # Parser de fichas de Tebeosfera
├── comicvine.py       # Cliente mínimo de la API de ComicVine
├── originals.py       # Años del material original (vía ComicVine)
├── sources.py         # Webs de búsqueda y tiendas
│
│   # ── Metadatos, nombres y exportación
├── comicinfo.py       # Lectura/escritura de ComicInfo.xml en CBZ/CBR/CB7
├── metadata.py        # Escritura de metadatos en lote, con registro para deshacer
├── metaform.py        # Lógica del formulario de metadatos (sin interfaz)
├── naming.py          # Nombres normalizados de archivo según un patrón
├── renamer.py         # Renombrado seguro de archivos y carpetas, con deshacer
├── gcstar.py          # Transferencia de un cómic a una colección de GCstar
│
│   # ── Aplicación
├── backup.py          # Copias de seguridad y restauración
├── settings.py        # Ajustes persistentes (clave de ComicVine, carpetas)
├── assistant.py       # Asistente de IA en un terminal embebido
│
│   # ── Recursos
├── assets/
│   └── comic-identify.svg   # Icono de la aplicación
│
│   # ── Idioma (paquete i18n/)
├── i18n/
│   ├── __init__.py    # Traducciones con gettext: _(), ngettext() e install()
│   └── en/LC_MESSAGES/comic-identify.mo   # Catálogo inglés compilado (no se versiona)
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
    ├── viewer.py      # Visor de páginas del cómic abierto
    ├── metadata.py    # Diálogo de metadatos (ComicInfo.xml) de archivos y carpetas
    ├── normalizers.py # Normalizar nombres de archivos y carpetas
    ├── gcstar.py      # Diálogo de transferencia a GCstar
    ├── assistant.py   # Asistente de IA (terminal embebido)
    ├── library.py     # Pestaña «Mi colección»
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
├── comic-identify.pot # Plantilla con todos los textos traducibles
├── en.po              # Traducción al inglés
└── README.md          # Cómo extraer, traducir y compilar
i18n-extract.sh        # Regenera la plantilla y actualiza los .po
i18n-compile.sh        # Compila los .po en los .mo de src/comic_identify/i18n/
tests/test_i18n.py     # Pruebas del idioma y de la coherencia del catálogo
tests/test_gui.py      # Lanza las pruebas de la interfaz en un entorno aislado
tests/gui/             # Flujos sobre la ventana real (test_flows.py)
```

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
