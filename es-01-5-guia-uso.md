# Guía de uso

## Identificar un cómic

1. **Abre, pega o arrastra** un CBR/CBZ/CB7 o una imagen de portada.
2. Escribe el **título** (y, si lo sabes, el número, la editorial/distribuidor y el año) para acotar.
3. La lista de candidatos aparece mientras escribes (tu colección, Tebeosfera, Universo Marvel, GCD); pulsa
   **Buscar en ComicVine** (o Enter) para añadir sus resultados.
4. Haz clic en una sugerencia para abrir su ficha en el panel derecho y comparar con tu cómic.
5. En una colección, elige el número y pulsa **Usar esta ficha**: queda marcada como «✓ Ficha en uso».

## Escribir metadatos

Las órdenes de esta sección y de las dos siguientes están en el menú **Catalogar**.

- **Metadatos archivo…**: escribe el `ComicInfo.xml` del cómic abierto, precargado con lo que ya tiene el
  archivo, la serie de GCD, la ficha de Universo Marvel/Tebeosfera elegida y el nombre de la carpeta. Lo que el
  archivo ya tiene no se sobrescribe.
- **Metadatos carpeta…**: igual, para todos los archivos de una carpeta (sin datos por ejemplar como mes o
  créditos de la edición).
- La ventana se organiza en pestañas; los campos que se van a escribir se marcan como nuevos o como cambios.
- **Eliminar datos** (papelera junto al rótulo ComicInfo.xml, solo si el archivo lo tiene): lo quita entero, previa
  confirmación. Es una escritura de metadatos más: se anota en el registro y se deshace
  igual desde Ajustes.
- Todas las escrituras se verifican en una copia antes de sustituir el original y se pueden deshacer por lotes
  desde **Ajustes**.

## Normalizar nombres

- **Normalizar nombre…**: renombra el cómic abierto según el patrón configurable (`{nombre}`, `{volumen}`,
  `{bandera}`, `{edicion}`, `{sello}`, `{editorial}`, `{numero}`), con los valores propuestos desde
  la sugerencia elegida.
- **Normalizar carpeta…**: elige antes una serie de GCD, pulsa el botón y elige la carpeta; propone el nombre de
  carpeta y renombra los archivos de dentro con el número que ya traen (sin inventar los que faltan). Vista previa
  completa antes de aplicar, todo o nada.
- **Metadatos colección…**: a partir de una ficha ya elegida (Universo Marvel, Tebeosfera o ComicVine), busca el resto
  de números de la serie y empareja con ellos los demás archivos de la carpeta por el número de su nombre,
  comparando portadas. Revisas las parejas en cuadrícula, desmarcas las que no sean correctas y escribes los
  metadatos de todo el lote a la vez; los que no se emparejan solos se resuelven a mano en un asistente aparte, con
  **Saltar** para dejarlos.
- **Borrar metadatos carpeta**: quita el `ComicInfo.xml` entero de todos los cómics de una carpeta, para empezar de
  cero. Es un único lote que se deshace con **Deshacer** en Ajustes.
- El nombre ya no lleva los años del contenido: el patrón usa solo el año de la edición (`{edicion}`).
- Cada renombrado se registra y se deshace desde **Ajustes**.

## Organizar la colección

En la pestaña **Colección**, añade carpetas e indexa (se recorren subcarpetas; las siguientes veces solo se
procesan archivos nuevos o modificados). El selector **Lista** / **Mapa** o **Estantería** cambia la vista: la
lista de series con los números que tienes y los que faltan (necesita el «Total de números» en los metadatos para
saber cuántos faltan al final), o la estantería visual.

## Explorar la estantería visual

1. En **Colección**, pulsa **Mapa** (o **Estantería**, si ya bajaste de nivel antes).
2. En el mapa, elige una zona (Tipo y, si aplica, Franquicia o País); sin el paquete del mapa, un aviso indica qué
   instalar. Baja por Categoría hasta una serie.
3. Un clic en una portada la identifica; doble clic la abre en el lector.
4. Los botones de zoom cambian el tamaño de las portadas sin volver a leer nada; el icono de etiqueta muestra u
   oculta el nombre o número bajo cada una.
5. Dentro de una serie, activa **Catalogar** para tener metadatos, normalizar y **leer** bajo cada portada, y las
   mismas órdenes para toda la carpeta en la cabecera.

## Leer un cómic

1. Ábrelo con **Ampliar** (doble clic en la página), desde la estantería (doble clic en una portada, o el botón
   **Leer** en modo Catalogar) o desde «Ampliar la página» en una ficha de personaje.
2. Navega con ← →, los botones de la barra, o Inicio/Fin; Esc o F11 cierran o alternan pantalla completa.
3. Elige el **ajuste de imagen** (página, ancho, alto o tamaño real) y, si quieres comparar un detalle, enciende la
   **lupa**.
4. Para un cómic manga, activa **página doble** y el modo **漫画** (derecha a izquierda); para leerlo todo seguido,
   cambia a **desplazamiento continuo**.
5. Las miniaturas (botón en la barra) llevan directamente a cualquier página.

## Buscar fuera

El botón **Buscar fuera** tiene dos pestañas y una casilla común para añadir editorial y año:

- **Información**: accesos directos agrupados (Generalistas, Marvel, DC); **Todas** las abre a la vez, cada una en
  su pestaña del navegador.
- **Comprar**: busca el ejemplar en tiendas y webs de segunda mano; **Todas** hace lo mismo con todas las tiendas.
  Sin enlaces de afiliado: es tu navegador quien carga la búsqueda.

## Consultar personajes

1. Pulsa un nombre en una ficha, o **Personajes** para buscarlo por escrito.
2. Cambia de fuente con los iconos de la barra. Handbook y Juego de rol solo se abren solos si el nombre coincide;
   si no, eliges la ficha y se recuerda.
3. Con la aplicación en español puedes pulsar **Traducir** («文A», con Google o tu asistente) y alternar con el original
   mediante las banderas.
4. Compara con las páginas y corrige lo que haga falta con **Editar**: en el Handbook, tanto en el original (🇺🇸) como en
   la traducción (🇪🇸), donde además puedes poner el **nombre en español**; en el juego de rol, el botón abre la ficha en
   el taller. **Restablecer** lo deja como se leyó.
5. En el taller, pulsa **+** bajo un poder para añadirle datos, defensas, imagen, una mejora o una
   **manifestación** (lo que tiene nombre propio), y marca los aspectos que tenga. Para un vehículo, **+ Vehículo**.
6. Para ver qué cambia entre dos formas, elige **Forma** y **Comparar con**.
7. Si la traducción deja el nombre en inglés, usa **Sustituir en todo** en el editor del Handbook o en la fila del taller.
8. Al abrir **Personajes**, lo escrito en «Identificar» aparece como sugerencia.

## Asistente de IA

Para los cómics que ninguna fuente reconoce, **Preguntar a Uatu** abre el panel de conversación con tu OpenCode y
le envía el mensaje (editable en Ajustes) y la portada; puede buscar en la web si tu configuración se lo permite.
En Ajustes puedes darle otro nombre, una imagen como icono, una personalidad, un saludo y un fondo para el panel, y
guardarlo todo como **plantilla**. «Importar» admite un «…_personalidad.txt», su «…_avatar» o los dos.

La flecha de al lado ofrece **Preguntar en Claude** o **en ChatGPT** si tienes sus aplicaciones de escritorio: se
abre un chat con el mensaje escrito y la portada queda copiada para pegarla. La aplicación no pega, envía ni lee
nada.

## Órdenes de texto

```bash
gnometeca --help
gnometeca --version
gnometeca buscar "título" [número]
```

Ver también: [Interfaz de usuario](es-01-2-interfaz-usuario), [Solución de problemas](es-01-7-solucion-problemas).
