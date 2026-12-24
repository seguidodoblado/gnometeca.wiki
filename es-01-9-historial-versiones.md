# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo, versión a versión, está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/gnometeca/blob/main/CHANGELOG.md) del repositorio.

## Versión actual: 2.1.0 (2026-12-24)

## Hitos principales

- **0.20.x–0.21.0** — Copias de seguridad verificadas con restauración.
- **0.22.0–0.24.0** — Integración completa de Universo Marvel (primeras editoriales).
- **0.26.0** — Tema claro/oscuro y logotipos de editorial.
- **0.26.1–0.26.3** — Ajustes del panel derecho.
- **0.27.0** — Créditos, género y personajes de GCD volcados a los metadatos.
- **0.28.0** — «Usar esta ficha» en el panel, candidatos alternativos para series sin número, «Comprar → Todas»,
  campo `BlackAndWhite`.
- **0.29.0** — Traducción/Edición al comentario de GCstar; `BlackAndWhite` → etiquetas «Color»/«B&N» en GCstar.
- **0.30.0** — **Tebeosfera** como fuente para todas las editoriales (índice desde sus sitemaps públicos); nuevo
  orden de resultados (Colección, Tebeosfera, Universo Marvel, GCD).
- **0.31.0** — Universo Marvel ampliado a sus 31 editoriales (antes solo Forum/Planeta, Panini y Vértice).
- **0.32.0** — Créditos de Universo Marvel y Tebeosfera en Ajustes/Acerca de.
- **0.33.0** — Fichas de Tebeosfera más ligeras (bloqueo de terceros y anuncios propios).
- **0.34.0** — Revertido el guardado de cookies en disco de la 0.33.0 (dejaba cookies de seguimiento); sin
  cookies persistentes salvo `cf_clearance` de GCD.
- **0.35.0** — Arreglo de coincidencia de logotipos de editorial para Tebeosfera (nombres parciales).
- **0.36.0** — «Usar esta ficha» también en GCD (resolución instantánea, índice local).
- **0.37.0** — Botón «Eliminar datos» en ComicInfo.xml; Editorial Ivrea entre las webs de compra; eliminada Zona
  Negativa de las búsquedas.
- **0.38.0** — Corrección de un fallo visual del botón «Eliminar datos» (ensanchaba la ventana).
- **0.39.0** — Cambio (luego revertido) del User-Agent del panel para evitar avisos de consentimiento de Universo
  Marvel.
- **0.40.0** — Nuevo intento de evitar el aviso de consentimiento de Universo Marvel: dejar de bloquearle las cookies (el aviso sigue pudiendo salir; es un problema conocido).
- **0.41.0** — Reversión completa del cambio de User-Agent (rompía la comprobación de Cloudflare de GCD);
  corrección de un cruce de logotipos entre editoriales con una palabra en común («Planeta»).
- **0.41.1** — README simplificado y con versión en inglés; el `.deb` toma su versión de `debian/changelog`.
- **0.41.2** — La primera petición a Universo Marvel y a Tebeosfera ya no espera de más en un equipo recién arrancado.
  Empaquetado: el `.deb` pasa lintian sin etiquetas, se instala en `/usr/share/comic-identify` (antes
  `/opt/comic-identify`) e incluye página de manual; el repositorio estrena integración continua.
- **0.41.3** — Despliegue automático de la release: al subir una etiqueta, un workflow construye el `.deb`, le pasa
  lintian y deja la release en borrador para revisarla y publicarla.
- **0.42.0** — Tercer botón «Sistema» en Ajustes, junto a Claro y Oscuro, que sigue el tema claro/oscuro del
  escritorio en vez de fijar uno elegido.
- **0.43.0** — «Usar esta ficha» en GCD consulta la API pública de comics.org como último recurso cuando el número no
  está en el índice local importado (no trae la portada).
- **0.44.0** — Interfaz en español e inglés, con un selector de idioma en Ajustes (Sistema, Español, English). El
  despliegue de la release solo se hace si el CI del commit etiquetado pasa.
- **0.44.1** — «Acerca de» con la licencia GPL-3.0 o posterior estándar de GTK y créditos de traducción, el paquete
  declara GPL-3+ e iconos del sistema en las pestañas.
- **0.44.2** — Identificador de aplicación real (`io.github.seguidodoblado.ComicIdentify`, en lugar del de ejemplo)
  y despliegue de la release que publica el mismo `.deb` que construyó y comprobó el CI.
- **0.44.3** — Corrige las tildes flotantes con IBus 1.5.29 y GTK 4 (#24): con `GTK_IM_MODULE=ibus` se usa el método
  de entrada integrado de GTK.
- **0.45.0** — La interfaz (`gui.py`, 3.495 líneas) se reparte en un módulo por pantalla dentro de `ui/` (#20), sin cambios de
  comportamiento. Corrige la transferencia a GCstar, que se quedaba bloqueada sin mensaje si la portada ya existía, y el
  precio con dos monedas de Universo Marvel (`395 ptas. - 2,37 €`), que acababa en Formato.
- **1.0.0** — La aplicación pasa a llamarse **Gnometeca**, con migración automática de tus datos y de las
  copias de seguridad antiguas. Paneles propios para Universo Marvel, Tebeosfera, GCD y tus archivos; fichas de personajes
  (Universo Marvel, Wikipedia, ComicVine, tu Official Handbook y tus libros del juego de rol de TSR) con buscador; taller de
  fichas del juego de rol (correcciones a mano, formas, imágenes, traducción, caché de lectura); el nombre del personaje en
  español y la corrección del inglés desde la ficha; paneles que se ensanchan arrastrando; el asistente en un panel propio,
  solo con OpenCode; y Ajustes y la pestaña «Identificar» reorganizados.
- **1.1.0** — Extraer la imagen de un personaje del PDF de tu libro o de una imagen tuya, con retoque a mano; las imágenes
  se guardan en WebP y las que sobran se pueden mandar a la papelera; nombres en español en el taller y búsqueda en los dos
  idiomas; el panel derecho puede ocupar todo el centro y el taller se maximiza; fichas conocidas al momento; cierre rápido y
  copias de seguridad solo con las imágenes en uso (5 automáticas).
- **1.2.0** — Fichas de rol completables (datos, defensas, imágenes y mejoras por poder; resumen de poderes, equipamiento
  y vehículos; vista entera en inglés); fichas que se adaptan al ancho, fila «Versión» y niveles del Manual en escaleras;
  traducción con Google por defecto; plantillas de asistente con saludo; imágenes desde Google.
- **1.3.0** — Comparación de formas con los niveles que ganan o pierden, niveles destacados en las descripciones,
  sustitución de palabras en los editores, versiones en inglés de tus textos e imágenes de tamaño fijo.
- **1.4.0** — Textos largos maquetados (solos o con el asistente), aviso de cuota agotada, unidades de alcance y munición,
  objetos que otorgan poderes, «Sin ficha», poderes de ComicVine por familias, dos versiones por personaje en el Handbook
  cuando tiene dos fichas, y zoom en el extractor de imágenes.
- **1.5.0** — Orden de los bloques en el taller y de lo añadido en «Detalles», años del contenido desde una serie de
  Universo Marvel y modelo para identificar también en Ajustes.
- **1.6.0** — Poder unificado con tipo (Ataque, Defensa, Alteración, Equipamiento) y manifestaciones plegables, con migración
  de lo guardado (vista previa y copia de seguridad); identificador interno estable; efecto sobre otro personaje; datos
  distintos por forma; el taller como único sitio donde se corrige una ficha de rol, con «Sustituir en todo» por personaje;
  y avisos de GTK corregidos.
- **1.7.0** — Poderes con varios aspectos, vehículo propio, datos por forma, rediseño del formulario de edición, las tres
  escalas de cada nivel y rangos Nulo y Más allá; se retiran el buscador de imágenes y el relleno desde el texto.
- **1.8.0** — ComicVine con créditos completos, índice de serie, imágenes en las biografías y galería de cómics de cada
  personaje; se retiran la transferencia a GCstar y «Extraer portada».
- **2.0.0** — Estantería visual para recorrer la colección por portadas (con mapa), lector de cómics propio que
  sustituye a Comix, y mejoras de ComicVine y de la ventana de Metadatos.
- **2.0.1** — La lupa del lector funciona también en el modo de scroll vertical.
- **2.1.0** — «Metadatos colección» para etiquetar de una vez una serie entera, «Borrar metadatos carpeta», progreso al
  escribir, ventanas de Catalogar maximizables y el nombre sin años del contenido.

Ver también: [Solución de problemas](es-01-7-solucion-problemas).
