# Guía de uso

## Identificar un cómic

1. **Abre, pega o arrastra** un CBR/CBZ/CB7 o una imagen de portada.
2. Escribe el **título** (y, si lo sabes, el número, la editorial/distribuidor y el año) para acotar.
3. La lista de candidatos aparece mientras escribes (tu colección, Tebeosfera, Universo Marvel, GCD); pulsa
   **Buscar en ComicVine** (o Enter) para añadir sus resultados.
4. Haz clic en una sugerencia para abrir su ficha en el panel derecho y comprobar que es el ejemplar correcto (por
   parecido de portada si aplica).
5. Si navegas dentro del panel (GCD, Universo Marvel o Tebeosfera) hasta la ficha real que buscabas, usa **Usar
   esta ficha** para que sea el resultado elegido.

## Escribir metadatos

- **Metadatos archivo…**: escribe el `ComicInfo.xml` del cómic abierto, precargado con lo que ya tiene el
  archivo, la serie de GCD, la ficha de Universo Marvel/Tebeosfera elegida y el nombre de la carpeta. Lo que el
  archivo ya tiene no se sobrescribe.
- **Metadatos carpeta…**: igual, para todos los archivos de una carpeta (sin datos por ejemplar como mes o
  créditos de la edición).
- **Eliminar datos** (botón rojo junto a la etiqueta ComicInfo.xml): quita el `ComicInfo.xml` entero del archivo
  abierto, solo activo si ya tiene uno. Es una escritura de metadatos más: se anota en el registro y se deshace
  igual desde Ajustes.
- Todas las escrituras se verifican en una copia antes de sustituir el original y se pueden deshacer por lotes
  desde **Ajustes**.

## Normalizar nombres

- **Normalizar nombre…**: renombra el cómic abierto según el patrón configurable (`{nombre}`, `{volumen}`,
  `{bandera}`, `{contenido}`, `{edicion}`, `{sello}`, `{editorial}`, `{numero}`), con los valores propuestos desde
  la sugerencia elegida.
- **Normalizar carpeta…**: elige antes una serie de GCD, pulsa el botón y elige la carpeta; propone el nombre de
  carpeta y renombra los archivos de dentro con el número que ya traen (sin inventar los que faltan). Vista previa
  completa antes de aplicar, todo o nada.
- Cada renombrado se registra y se deshace desde **Ajustes**.

## Organizar la colección

En la pestaña **Mi colección**, añade carpetas e indexa (se recorren subcarpetas; las siguientes veces solo se
procesan archivos nuevos o modificados). Debajo aparece la lista de series con los números que tienes y los que
faltan (necesita el «Total de números» en los metadatos para saber cuántos faltan al final).

## Transferir a GCstar

**Transferir a GCstar…** añade el cómic abierto a una colección `.gcs` existente sin tocar el resto del archivo:
nombre, serie, número, créditos, editorial/sello, fecha, sinopsis, notas como comentario, «Color»/«B&N», web,
ISBN, páginas y ruta del archivo, más coste e ISBN de la ficha de Universo Marvel o Tebeosfera elegida. Copia
también la portada y contraportada si el cómic está bajo una carpeta configurada en Mi colección. Se niega a
escribir si detecta GCstar abierto, y se puede deshacer por lotes.

## Buscar en otras webs y comprar

- **Buscar en otras webs**: accesos directos agrupados (Generalistas, Marvel, DC); **Todas** las abre todas a la
  vez, cada una en su pestaña del navegador.
- **Comprar**: busca el ejemplar en tiendas y webs de segunda mano; **Todas** hace lo mismo con todas las tiendas.
  Sin enlaces de afiliado: es tu navegador quien carga la búsqueda.

## Asistente de IA

Para los cómics que ninguna fuente reconoce, **Preguntar a la IA** abre un terminal embebido con tu propia CLI de
IA (Claude Code por defecto, configurable) y un mensaje que le pide identificar la portada; puede buscar en la web
y en el índice local. Requiere `gir1.2-vte-3.91`; la primera vez hay que confiar en la carpeta de trabajo
manualmente.

## Órdenes de texto

```bash
comic-identify --help
comic-identify --version
comic-identify buscar "título" [número]
```

Ver también: [Interfaz de usuario](es-01-2-interfaz-usuario), [Solución de problemas](es-01-7-solucion-problemas).
