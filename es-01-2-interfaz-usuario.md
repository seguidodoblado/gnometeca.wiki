# Interfaz de usuario

## Panel principal (identificación)

- **Abrir…**, pegar (Ctrl+V) o arrastrar un CBR/CBZ/CB7 o una imagen suelta. Se usa la primera imagen del archivo
  como portada.
- **Páginas**: flechas bajo la portada (primera, anterior, siguiente, última) para mirar otras páginas, por
  ejemplo la contraportada.
- **Ampliar**: doble clic en la página abre una ventana grande, navegable con teclado (← → Inicio Fin Esc) y con
  «Tamaño real».
- **ComicInfo.xml**: debajo de las flechas, los metadatos del archivo abierto, actualizados al escribir o deshacer.
- **Extraer portada…**: guarda la primera página como imagen junto al archivo.
- Campo de título + número, editorial/distribuidor y año para acotar la búsqueda.
- Lista de candidatos, cada uno con el color y el icono de su fuente (GCD en morado, Universo Marvel en rojo,
  Tebeosfera en naranja, ComicVine en verde) y, si la editorial es una de las conocidas, su logotipo.

## Panel derecho (ficha)

Al hacer clic en una sugerencia se abre un panel a la derecha:

- **GCD**: la propia página de comics.org dentro de un `WebView` de WebKit (si está instalado
  `gir1.2-webkit-6.0`; si no, se abre en el navegador). Con número abre el ejemplar; sin número, la galería de
  portadas de la serie.
- **Universo Marvel** y **Tebeosfera**: su página de la serie o del ejemplar, también embebida.
- **ComicVine**: una ficha propia de la aplicación (sin WebKit), con la portada grande, título, editorial y fecha.

Al navegar dentro del panel de GCD, Universo Marvel o Tebeosfera hasta la ficha de otro ejemplar aparece el botón
**Usar esta ficha**, que lo convierte en el resultado elegido; en GCD, si ese número no está en el índice local, se
consulta su API pública (sin portada). «Abrir en el navegador» está en la cabecera del
panel. El panel se adapta al ancho de la pantalla (mínimo 420 px) y la ventana no crece más que la pantalla ni
cambia de tamaño si está maximizada.

## Pestaña Mi colección

Añade carpetas, las indexa (con subcarpetas) y lista las series con los números que tienes y los que faltan.
Marca los archivos aislados que parecen de otra serie.

## Pestaña Ajustes

Tema claro/oscuro/sistema, clave de ComicVine, volcado de GCD, índices de Universo Marvel y Tebeosfera, comando y
mensaje del asistente de IA, deshacer de renombrados/metadatos/transferencias a GCstar, ruta del `.gcs`, copias de
seguridad y restauración, y el botón **Acerca de…** con los créditos de cada fuente.

## Temas claro, oscuro y del sistema

Tres botones: «Claro», «Oscuro» y «Sistema». «Claro» y «Oscuro» cambian al tema GTK hermano del que tenga el
sistema, conservando el acento de color. «Sistema» (el tercer botón, con icono de apariencia del escritorio) deja
de fijar un modo propio y sigue el claro/oscuro que tenga el escritorio en cada momento, como antes de elegir
«Claro» u «Oscuro» por primera vez. El ajuste elegido se recuerda al reiniciar («Tema actual: claro/oscuro
(elegido/el del sistema)»), y cambiarlo reinicia la aplicación (conservando el cómic abierto, lo escrito en los
campos y la pestaña activa).

Ver también: [Guía de uso](es-01-5-guia-uso).
