# Interfaz de usuario

## Panel principal (identificación)

- **Abrir…**, pegar (Ctrl+V) o arrastrar un CBR/CBZ/CB7 o una imagen suelta. Se usa la primera imagen del archivo
  como portada.
- **Páginas**: bajo la portada, una línea discreta para ir a la anterior o la siguiente (por ejemplo, la
  contraportada).
- **Ampliar**: doble clic en la página abre el lector de cómics (ver «Lector de cómics» más abajo). Para una imagen
  suelta sin páginas, se abre en su lugar una ventana sencilla, navegable con teclado (← → Inicio Fin Esc) y con
  «Tamaño real».
- **ComicInfo.xml**: una ficha en forma de tabla, con el resumen y las notas en su pestaña. El icono de papelera
  («Eliminar datos») pide confirmación.
- Campo de título + número; editorial y año se despliegan con **Filtros**. **Limpiar** está en la barra superior.
- **Catalogar** reúne normalizar, escribir metadatos. **Buscar fuera** reúne otras webs y
  tiendas, en las pestañas «Información» y «Comprar». **Personajes** abre el buscador de personajes.
- Lista de candidatos en dos líneas, cada uno con el color y el icono de su fuente (GCD en morado, Universo Marvel
  en rojo, Tebeosfera en naranja, ComicVine en verde) y, si la editorial es una de las conocidas, su logotipo.

## Panel derecho (ficha)

Al hacer clic en una sugerencia se abre un panel a la derecha:

- **Universo Marvel**, **Tebeosfera** y **GCD**: panel propio. De una colección, sus números; de un número, su ficha
  en tablas, con la portada y los datos (en GCD, la portada se ve en comics.org con un botón). Se puede volver a la
  colección y pasar al número anterior o siguiente. En Universo Marvel, los originales USA se agrupan por serie.
- **ComicVine**: una ficha propia, con la portada grande, título, editorial, fecha y, al identificar un número, créditos,
  personajes, equipos, lugares y saga. Sin número, o si no coincide, se ofrece el índice de la serie: elegir uno lo
  previsualiza y **Usar esta ficha** lo confirma.
- **«✓ Ficha en uso»**: marca la ficha que usará «Catalogar»; **Completar metadatos…** abre desde ella la ventana
  de metadatos, para completar alternando entre fuentes. No se escribe nada sin confirmarlo.
- **Colección**: «Tu serie» (rejilla con los números que tienes, los que faltan y los repetidos, según la última
  indexación) y «Este archivo» (formato, páginas, tamaño, campos que le faltan al `ComicInfo.xml`), con «Abrir carpeta» y «Abrir este cómic».

**Abrir en el navegador** es un icono de la cabecera y enseña la web de la fuente. Si el lector de una ficha falla,
se puede reintentar o ver la web en el panel (necesita `gir1.2-webkit-6.0`). Al navegar por la web en el panel hasta
otro ejemplar aparece **Usar esta ficha**; en GCD, si ese número no está en el índice local, se consulta su API
pública (sin portada). El panel se adapta al ancho de la pantalla (mínimo 420 px) y la ventana no crece más que la
pantalla ni cambia de tamaño si está maximizada. Los divisores de la columna de la portada y del panel se arrastran
para ensancharlos a costa del centro (que conserva un mínimo); el ancho que dejas se recuerda por tipo de panel.
Un botón de la cabecera hace que el panel **ocupe también el centro**, dejando la columna de la portada: sirve para
trabajar con un personaje o con el asistente.

## Fichas de personajes

Los nombres de personajes de las fichas son pulsables. La ficha tiene una barra de iconos para volver y para cambiar
entre las fuentes disponibles:

- **Universo Marvel** y **Wikipedia**: nombre, imagen, datos en tabla y secciones.
- **Official Handbook** (el tuyo): la lámina, las páginas de datos y, debajo, la ficha en tablas; banderas para
  alternar traducción y original, y **Editar**.
- **Juego de rol** (tus libros de TSR): las páginas arriba, y después el gráfico de estrella de las siete
  características (con el color de cada rango), las tablas con el nombre de cada rango, la comprobación de salud y
  karma y los textos. Si el personaje tiene varias formas, un selector las alterna y puedes compararlas. Arriba, tu
  imagen y la miniatura de las páginas, que abre todas en una ventana grande (rueda para moverse, Mayús + rueda
  para el zoom). La imagen solo se ve y se amplía: se cambia, extrae, retoca o quita en el taller, al que lleva el botón
  **editar en el taller**. Una ficha ya conocida sale al
  momento; solo la primera vez hay que leer el PDF. La ficha abre siempre con solo «Características» y el resumen desplegados. La frase de las sumas sale en verde si cuadran y en el color de aviso
  si no. El botón ⓘ de la esquina del gráfico abre una ventana con cómo se calculan la salud y el
  karma y la escala de valores: los 18 niveles (de Nulo a Más allá), con su color, su sigla y la palabra inglesa.
- **ComicVine**: el personaje de ComicVine, en apartados, con la historia, las imágenes de la biografía en su sitio y **Cómics**, una galería de portadas de los números en los que sale (de 50 en 50); se traduce con Google (o tu asistente, si lo
  eliges en Ajustes), solo cuando lo pides, y el original está siempre a un clic.

**Editar** (un botón redondo junto a las banderas, con el de traducir «文A») sale en las fichas del Handbook, con el original (🇺🇸) y con la traducción (🇪🇸): con el
original corriges lo leído del libro, y se guarda solo lo que cambia; con la traducción
corriges el español y pones el **nombre en español**, que sale arriba con el del libro debajo. La traducción
automática parte del inglés ya corregido y tus correcciones en español no se pierden. «Quitar mis correcciones»
actúa por separado en cada lengua. En las fichas del juego de rol ya no hay editor en línea: el botón redondo de editar
abre esa misma ficha en el taller, que es el único sitio donde se corrige.

La barra de fuentes va centrada: primero las webs (Universo Marvel, Wikipedia, ComicVine) y, tras una línea, tus libros
(Handbook y juego de rol).

**Disposición y versiones** (Manual y Rol): la ficha se adapta al ancho del panel. En ancho, la imagen y los
selectores quedan en una columna y los datos en dos; en el Manual cada apartado va siempre a la misma columna, con
«Poderes y habilidades» arriba a la derecha y la Bibliografía plegada. Si el personaje sale en varios libros, la fila
«Versión» alterna entre ellos. Los niveles del Manual se ven como escaleras, y al editar se eligen pulsando su escalón.

**Ficha de rol**: bajo las características, el **resumen de poderes** (poderes con nivel, daño y alcance; defensas por
tipo; equipamiento; vehículos) y después los apartados: Poderes (plegados), Datos personales, Talentos, Contactos,
Interpretación e Historia. Pulsar un nombre del resumen lleva a él. Cada poder u objeto es
**un Poder con sus aspectos** (Ataque, Defensa y Alteración, varios a la vez si hace
falta, más la marca de equipamiento) y lleva **nivel, resistencia del material, daño y su tipo, alcance, munición,
protecciones y resistencias, datos propios, imagen y mejoras**, y de qué forma es. Los vehículos tienen naturaleza
propia, con Cuerpo, Control, Velocidad y Protección. Lo que tiene nombre propio es una **manifestación**: un hijo del
poder, a un solo nivel, que se pliega y despliega; un chip con su número pliega y despliega las del poder, y «Plegar
todo» / «Desplegar todo» actúa sobre toda la sección. Un poder puede llevar además un **Efecto** sobre otro personaje.
Los poderes que cambian de una forma a otra llevan una marca. Al pulsar una banda con rango se despliegan debajo las
**tres escalas** del juego (corriente, divina y cósmica) con el sitio del valor. Con la bandera 🇺🇸 la
ficha sale en inglés, rótulos incluidos; los controles y los formularios siguen en el idioma de la aplicación.

**Formas, niveles y textos**: con «Comparar con», las características y el resumen muestran debajo la cifra de la otra
forma y los niveles (CS) que gana (en verde) o pierde (en rojo). En las descripciones de los poderes, cada nivel va en
negrita y en su color (en español, «Divino» y «Cósmico» para los Shift y Class). La imagen del personaje ocupa siempre
el mismo hueco, y las de objetos y poderes, el mismo cuadrado. Al editar una ficha del Handbook o del Manual, **«Sustituir
en todo»** cambia una palabra por otra; en el taller hay una fila igual por personaje, que actúa en todo lo escrito, en
los dos idiomas y en lo ya añadido. «Cuándo se aplica», los nombres de tus datos y las variantes del Manual pueden
llevar su versión en inglés, que sale con la bandera 🇺🇸.

**Textos largos**: se maquetan solos cuando el propio texto lo marca (listas con guiones, relaciones separadas por «;»,
apartados «Nombre (P):»). Para la prosa sin marcas, el icono **Maquetar con el asistente**, junto al lápiz, propone un
reparto que decides si guardar. Las palabras no cambian.

**Alcance, munición y mejoras**: el alcance y la munición se eligen con cantidad y unidad. Lo que tiene nombre y nivel
dentro de un objeto sale también entre los poderes («por: …»). Una mejora puede ir **activada de serie**; sus
interruptores están también al principio de «Características».

**Marcas en las fichas**: un personaje que no sale en tus libros se puede marcar como **«Sin ficha»**; en el Handbook, al
editar, un nivel puede ser **«Solo posible»** y la durabilidad **«Se regenera ↻»**. Los poderes de ComicVine van
agrupados por familias. En el taller, cada libro de la lista se pliega y la lista se coloca en la ficha abierta.

**Taller de fichas** (Ajustes → «Taller de fichas…», o «Editar en el taller» en una ficha): lista todas las fichas de
TSR con filtros y marcas de estado, con las páginas al lado y un panel por personaje y por forma. Se corrigen a mano
las características y los recursos (con deslizadores y el gráfico en vivo), la salud y el karma (que se calculan solos
con las características, salvo que escribas una excepción), la popularidad (un número que sube y baja, y es negativo
para los villanos), los datos y los textos, en inglés y en español lado a lado,
y se asocia una imagen a cada forma. Cada personaje tiene su **nombre en español** (el mismo que se pone con
«Editar» en la ficha), la lista lo muestra y la búsqueda encuentra en los dos idiomas, sin importar acentos. La
ventana se puede maximizar. «Traducir lo que falta» usa Google (o tu asistente); «Revisar todas» repasa en paralelo. Lo
que guardas se inserta en el `rpg.json` oficial (sin segundo fichero), y se puede exportar a ZIP e importar (sin los
nombres en español, que van con las traducciones).

En el taller, cada bloque de texto se sube o se baja dentro de su apartado, y lo añadido a un poder le sigue. El
botón **«Detalles»** de un bloque abre sus aspectos, datos, mejoras, imagen, forma y marca de equipamiento en una
ventana que se puede maximizar; «Igual en todas las Formas del personaje» alterna entre un valor único y uno por forma.
Allí lo añadido también se reordena. Los bloques se pliegan, se copian a otro personaje con **Copiar a** y las pestañas
de las formas se reordenan.

Al abrir el taller con datos de versiones anteriores se te ofrece **«Unificar»**: funde los poderes que el libro reparte
en varias entradas de un mismo bloque y da sus aspectos a los poderes y objetos de tus fichas, con una copia de seguridad
previa y un resumen de lo que cambia; después conviene revisar los aspectos propuestos de cada uno. Cada poder, objeto y
añadido con nombre lleva además un identificador interno que no se ve y no cambia al renombrarlo, traducirlo o moverlo.

**Extraer, recortar y retocar imágenes**: se arrastra un rectángulo sobre la figura en las páginas del PDF, o se
abre una imagen tuya. «Quitar el fondo» borra el papel que toca el borde y conserva el interior de la figura; lo que
ya era transparente se respeta. «Retocar a mano» abre el recorte con zoom y un pincel para borrar o recuperar, con
la opción «Solo blanco» y «Deshacer» (Ctrl+Z). Tu archivo no se toca: el resultado se guarda como una imagen nueva,
en WebP.

**Personajes** abre un buscador que mira, sin internet, en el índice de personajes de Universo Marvel guardado, tu
Handbook y tus libros del juego de rol, y marca con iconos dónde está cada uno. Funciona sin ningún cómic abierto.

## Panel del asistente

La conversación con OpenCode, dentro de la ventana, que **saluda en su personaje** antes de ponerse a buscar: respuesta con formato según llega, herramientas que usa,
permisos que pida, **Detener**, preguntas de seguimiento y selector de modelo. «Volver a la ficha» regresa a lo que
había sin cerrar la conversación.

## Pestaña Colección

Añade carpetas, las indexa (con subcarpetas) y marca los archivos aislados que parecen de otra serie. Un selector
(«Lista» / «Mapa» o «Estantería») cambia entre dos vistas de lo mismo:

- **Lista**: las series con los números que tienes y los que faltan, en filas de texto.
- **Estantería visual**: navega la colección por portadas, en niveles — Tipo (Americano, Europeo, Japonés…) →
  Franquicia (Americano) o País (Europeo) → Categoría → Serie → números. Todo sale de las etiquetas que ya tengan
  los metadatos (`Tags` del `ComicInfo.xml`); un cómic sin Tipo puesto va directo a «Por colocar». El nivel de Tipo
  se ve primero como un **mapa** real de OpenStreetMap (necesita `gir1.2-shumate-1.0`; sin él, solo se avisa de
  instalarlo), con una zona por Franquicia o país; al bajar de nivel pasa a ser una rejilla de portadas («Estantería»).
  Cada tarjeta lleva su logotipo (el que hayas puesto o uno simbólico) y, en los números que te faltan, el hueco se
  marca con un borde a rayas y el número en el sitio de la portada.
- En series y números: botones de **zoom** (cuatro tamaños, sin releer nada: solo reescala la portada ya en caché;
  Mayúsculas + rueda del ratón hace lo mismo) y un icono para mostrar u ocultar el nombre/número bajo cada portada
  (se recuerda por separado en cada nivel). Dentro de una serie, el interruptor **Catalogar** añade bajo cada
  portada botones circulares para editar metadatos, normalizar el nombre y **leer** ese cómic, y en la cabecera,
  normalizar o escribir metadatos de toda la carpeta de la serie de una vez.
- Un clic en una portada la identifica (igual que en el panel principal); doble clic abre el lector.

## Lector de cómics

Se abre con **Ampliar** (doble clic en una página), desde la estantería o con **Leer** en el modo Catalogar: una
ventana aparte, maximizable, con su propio carrusel de páginas (← → o las flechas de la barra avanzan o retroceden;
Inicio, Fin y Esc también funcionan). Guarda por separado la página por la que ibas en cada archivo.

- **Miniaturas**: un botón las despliega en un lateral para saltar directamente a una página.
- **Ajuste de imagen**: cuatro botones (con icono, sin texto) — ajustar a la página, al ancho, al alto o tamaño
  real; en los tres últimos, si la página no cabe entera, aparecen barras de desplazamiento y las flechas arriba/abajo
  (o la rueda) se mueven por ella como en cualquier ventana con scroll.
- **Lupa**: un botón la activa (oculta el cursor normal); mientras está encendida, sigue al puntero sobre la página
  mostrando esa zona ampliada en un círculo, en cualquier ajuste.
- **Página doble** y **modo manga** (lectura de derecha a izquierda, botón con 漫画): cambian el reparto y el sentido
  en que avanzan las páginas y los botones de avanzar/retroceder.
- **Pantalla completa** (F11): oculta la barra de herramientas.
- Un botón alterna a **desplazamiento continuo** (todas las páginas apiladas, como una web de manga), con el mismo
  ajuste de imagen elegido.

## Pestaña Ajustes

Un menú lateral con cinco secciones: **General** (tema e idioma), **Fuentes de datos** (ComicVine, GCD,
índices de Universo Marvel y Tebeosfera, tu Handbook, tus libros del juego de rol y Wikipedia), **Asistente**
(nombre, icono, personalidad, saludo, fondo del panel y su opacidad, **plantillas** que se guardan e importan, mensaje,
modelos y el botón **Probar**), **Copias de seguridad** (deshacer, limpieza de imágenes sin usar y su paso a WebP) y
**Créditos** (con «Acerca de…»). La explicación completa de cada recuadro está tras su botón ⓘ.

## Temas claro, oscuro y del sistema

Tres botones: «Claro», «Oscuro» y «Sistema». «Claro» y «Oscuro» cambian al tema GTK hermano del que tenga el
sistema, conservando el acento de color. «Sistema» (el tercer botón, con icono de apariencia del escritorio) deja
de fijar un modo propio y sigue el claro/oscuro que tenga el escritorio en cada momento, como antes de elegir
«Claro» u «Oscuro» por primera vez. El ajuste elegido se recuerda al reiniciar («Tema actual: claro/oscuro
(elegido/el del sistema)»), y cambiarlo reinicia la aplicación (conservando el cómic abierto, lo escrito en los
campos y la pestaña activa).

Ver también: [Guía de uso](es-01-5-guia-uso).
