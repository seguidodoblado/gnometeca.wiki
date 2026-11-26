# Instalación y configuración

## Paquete DEB (recomendado)

Descarga el `.deb` de la [última release](https://github.com/seguidodoblado/comic-identify/releases) e instálalo:

```bash
sudo apt install ./comic-identify_<versión>-1_all.deb
```

`apt` instala por defecto:

- `unrar` o `p7zip-full` — leer RAR y 7-Zip.
- `gir1.2-webkit-6.0` — fichas de GCD y Universo Marvel en el panel.
- `gir1.2-vte-3.91` — asistente de IA.
- (sugerido) `rar` — escribir metadatos en RAR (no es software libre, no se instala solo).

La aplicación queda en `/usr/share/comic-identify`, con el comando `comic-identify` y una página de manual en español e
inglés (`man comic-identify`); el detalle está en [Estructura de archivos](es-01-6-estructura-archivos). Si actualizas
desde una versión anterior, **cierra antes la aplicación** (también en otros escritorios): una instancia abierta sigue
ejecutando la versión vieja, y los arranques nuevos solo la avisan a ella en lugar de abrir otra ventana.

## Entorno de desarrollo

Dependencias del sistema (Debian/Ubuntu/Mint):

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 python3-pil python3-numpy zbar-tools unrar p7zip-full gir1.2-webkit-6.0 gir1.2-vte-3.91
```

Entorno virtual e instalación:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e '.[dev]'
comic-identify [portada.jpg | cómic.cbz]
```

## Fuentes de identificación por título

Se necesita al menos una de estas dos (o ambas) en la pestaña **Ajustes**; identificar por portada contra tu
propia colección no necesita ninguna:

- **GCD** (recomendada para ediciones en español): descarga el volcado SQLite desde
  <https://www.comics.org/download/> (cuenta gratuita, ~1,8 GB comprimido, ~6,7 GB descomprimido) e impórtalo con
  **Importar volcado de GCD…**. Genera un índice de ~40 MB en `gcd_es.db`; el volcado ya no hace falta después. Si
  actualizas desde una versión anterior de Comic Identify, vuelve a importarlo si la app avisa de que el índice es
  antiguo.
- **ComicVine**: clave gratuita en <https://comicvine.gamespot.com/api/>, se guarda en
  `~/.config/comic-identify/config.json` (permisos 600).

## Índices opcionales (Universo Marvel y Tebeosfera)

En **Ajustes**:

- «Descargar el índice de Universo Marvel» — 31 peticiones espaciadas, casi un minuto.
- «Descargar el índice de Tebeosfera» — ~13 peticiones, ~20 segundos, ~13 MB.

Ninguno es obligatorio: sin ellos, la identificación sigue funcionando con GCD, ComicVine y tu colección.

## Construir el paquete DEB desde el código

```bash
./build-deb.sh
sudo apt install ../comic-identify_<versión>-1_all.deb
```

## Comprobaciones (para contribuir)

```bash
sh i18n-compile.sh   # compila las traducciones (las pruebas de idioma las necesitan)
pytest
ruff check .
```

`pytest` incluye las pruebas de la interfaz. Se ejecutan en otro proceso, con un servidor X virtual, un bus D-Bus y un
`HOME` temporales, así que no abren ventanas en tu escritorio ni tocan tus datos. Necesitan PyGObject con GTK 4,
`xvfb-run` y `dbus-run-session` (paquetes `xvfb`, `xauth` y `dbus-daemon`); si falta algo, se omiten. Para ejecutar solo
estas, `pytest tests/test_gui.py`; con `COMIC_IDENTIFY_REQUIRE_GUI=1`, lo que falte es un fallo y no una omisión. Cubren
abrir un cómic, los metadatos, la transferencia a GCstar, ajustes, copia de seguridad, indexación y «Acerca de», pero no
el aspecto ni el ratón y el teclado.

El CI de GitHub compila las traducciones, ejecuta `ruff` y `pytest`, pasa las pruebas de la interfaz en un job aparte (con
el Python del sistema, que es el que ve PyGObject) y construye el `.deb` y le pasa lintian, que falla ante errores.
Para repetirlo en local: `./build-deb.sh && lintian ../comic-identify_<versión>_all.deb`.

Al subir una etiqueta `vX.Y.Z`, el workflow CD ejecuta el CI sobre ese mismo commit (tests, interfaz, ruff,
construcción del `.deb` y lintian). Si pasa, comprueba que la etiqueta coincide con `debian/changelog` y crea la release en borrador con ese mismo
`.deb` (no lo vuelve a construir), las notas y su SHA-256, para que la revises y la publiques desde GitHub. Si algo
falla, no se crea el borrador.

Ver también: [Guía de uso](es-01-5-guia-uso), [Estructura de archivos](es-01-6-estructura-archivos).
