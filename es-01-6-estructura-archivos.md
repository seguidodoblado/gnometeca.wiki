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

## Código fuente (repositorio)

```
src/comic_identify/
├── gui.py              # Interfaz GTK4, paneles, diálogos
├── identify.py         # Lógica de identificación y candidatos
├── metadata.py         # Lectura/escritura de ComicInfo.xml
├── gcd.py               # Índice y acceso a Grand Comics Database
├── universomarvel.py    # Cliente e índice de Universo Marvel
├── umficha.py           # Parser de fichas de Universo Marvel
├── tebeosfera.py         # Cliente e índice de Tebeosfera
├── tbficha.py            # Parser de fichas de Tebeosfera
├── sources.py            # Webs de búsqueda y tiendas
├── logos.py              # Resolución de logotipos de editorial
├── webfilter.py           # Reglas de bloqueo de contenido del panel WebKit
├── backup.py              # Copias de seguridad y restauración
└── settings.py            # Ajustes persistentes
```

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
