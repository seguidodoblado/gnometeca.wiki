# Instalación y configuración

## Paquete DEB (recomendado)

Descarga el `.deb` de la [última release](https://github.com/seguidodoblado/gnometeca/releases) e instálalo:

```bash
sudo apt install ./gnometeca_<versión>-1_all.deb
```

Si tenías instalada la aplicación con su nombre anterior, el paquete nuevo lo sustituye: `apt` retira el antiguo (`Replaces`/`Conflicts`) y la primera vez que arrancas Gnometeca tus datos pasan solos a la carpeta nueva.

`apt` instala por defecto:

- `unrar` o `p7zip-full` — leer RAR y 7-Zip.
- `gir1.2-webkit-6.0` — ver las webs de las fuentes en el panel.
- `tesseract-ocr` — leer tu Official Handbook y tus libros del juego de rol.
- `poppler-utils` — abrir los libros del juego de rol (PDF).
- `gir1.2-shumate-1.0` — ver el mapa de Tipo de la estantería visual (sin él, solo se avisa de que instalarlo).
- (sugerido) `rar` — escribir metadatos en RAR (no es software libre, no se instala solo).

La aplicación queda en `/usr/share/gnometeca`, con el comando `gnometeca` y una página de manual en español e
inglés (`man gnometeca`); el detalle está en [Estructura de archivos](es-01-6-estructura-archivos). Si actualizas
desde una versión anterior, **cierra antes la aplicación** (también en otros escritorios): una instancia abierta sigue
ejecutando la versión vieja, y los arranques nuevos solo la avisan a ella en lugar de abrir otra ventana.

## Entorno de desarrollo

Dependencias del sistema (Debian/Ubuntu/Mint):

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gir1.2-adw-1 python3-pil python3-numpy zbar-tools unrar p7zip-full gir1.2-webkit-6.0 python3-gi-cairo python3-cairo tesseract-ocr poppler-utils gir1.2-shumate-1.0
```

Entorno virtual e instalación:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e '.[dev]'
gnometeca [portada.jpg | cómic.cbz]
```

## Fuentes de identificación por título

Se necesita al menos una de estas dos (o ambas) en la pestaña **Ajustes**; identificar por portada contra tu
propia colección no necesita ninguna:

- **GCD** (recomendada para ediciones en español): descarga el volcado SQLite desde
  <https://www.comics.org/download/> (cuenta gratuita, ~1,8 GB comprimido, ~6,7 GB descomprimido) e impórtalo con
  **Importar volcado de GCD…**. Genera un índice de ~40 MB en `gcd_es.db`; el volcado ya no hace falta después. Si
  actualizas desde una versión anterior de Gnometeca, vuelve a importarlo si la app avisa de que el índice es
  antiguo.
- **ComicVine**: clave gratuita en <https://comicvine.gamespot.com/api/>, se guarda en
  `~/.config/gnometeca/config.json` (permisos 600).

## Índices opcionales (Universo Marvel y Tebeosfera)

En **Ajustes**:

- «Descargar el índice de Universo Marvel» — 31 peticiones espaciadas, casi un minuto.
- «Descargar el índice de Tebeosfera» — ~13 peticiones, ~20 segundos, ~13 MB.

Ninguno es obligatorio: sin ellos, la identificación sigue funcionando con GCD, ComicVine y tu colección.

## Asistente de IA (opcional)

Hace falta [OpenCode](https://opencode.ai) instalado, con la orden `opencode` accesible, y un proveedor de modelos
configurado en él. En **Ajustes → Asistente**, **Probar** comprueba que responde y cuántos modelos ofrece, sin
enviar ningún mensaje. El paquete no lo instala.

El **modelo para identificar** se elige ahí mismo o en el panel del asistente; vale en los dos sitios.

## Tus libros de personajes (opcional)

En **Ajustes → Fuentes de datos**, añade tus volúmenes del *Official Handbook* y tus PDF del juego de rol de Marvel
de TSR. La aplicación crea un índice local de cada uno; los archivos no se copian ni se modifican.

## Construir el paquete DEB desde el código

```bash
./build-deb.sh
sudo apt install ../gnometeca_<versión>-1_all.deb
```

## Comprobaciones (para contribuir)

```bash
sh i18n-compile.sh   # compila las traducciones (las pruebas de idioma las necesitan)
pytest
ruff check .
```

`pytest` incluye las pruebas de la interfaz. Se ejecutan en otro proceso aislado: sin red, con un servidor X virtual,
un bus D-Bus sin activación de servicios (ni llavero ni portales), un entorno construido desde cero y un `HOME` temporal,
así que no abren ventanas en tu escritorio ni tocan tus datos. Necesitan PyGObject con GTK 4, `xvfb-run`,
`dbus-run-session` y `unshare` (paquetes `xvfb`, `xauth`, `dbus-daemon` y `util-linux`) y permiso para crear espacios de
nombres sin privilegios; si falta algo, se omiten. En Ubuntu 24.04, AppArmor lo restringe
(`sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`). Para ejecutar solo estas, `pytest tests/test_gui.py`;
con `GNOMETECA_REQUIRE_GUI=1`, lo que falte es un fallo y no una omisión. Tardan varios minutos. Cubren, entre otros,
abrir un cómic, los metadatos, ajustes, copia de seguridad, indexación y «Acerca de», pero no
el aspecto ni el ratón y el teclado.

El CI de GitHub compila las traducciones, ejecuta `ruff` y `pytest`, pasa las pruebas de la interfaz en un job aparte (con
el Python del sistema, que es el que ve PyGObject) y construye el `.deb` y le pasa lintian, que falla ante errores.
Para repetirlo en local: `./build-deb.sh && lintian ../gnometeca_<versión>_all.deb`.

Al subir una etiqueta `vX.Y.Z`, el workflow CD ejecuta el CI sobre ese mismo commit (tests, interfaz, ruff,
construcción del `.deb` y lintian). Si pasa, comprueba que la etiqueta coincide con `debian/changelog` y crea la release en borrador con ese mismo
`.deb` (no lo vuelve a construir), las notas y su SHA-256, para que la revises y la publiques desde GitHub. Si algo
falla, no se crea el borrador.

Ver también: [Guía de uso](es-01-5-guia-uso), [Estructura de archivos](es-01-6-estructura-archivos).
