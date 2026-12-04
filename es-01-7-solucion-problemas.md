# Solución de problemas

## Después de instalar una nueva versión, «no funciona» el cambio publicado

Gnometeca es de **instancia única** y no se reinicia solo al instalar un `.deb` nuevo. Si la aplicación ya
estaba abierta antes de instalar, sigue ejecutando el código anterior en memoria hasta que se cierra del todo y se
vuelve a abrir. Antes de asumir que hay un fallo: **cierra la aplicación por completo y vuelve a abrirla** tras
instalar.

## La tilde se queda flotando al escribir (IBus)

Con IBus 1.5.29 y GTK 4 la tecla muerta no se confirmaba y la tilde quedaba como pre-edición en los campos de texto. Desde la 0.44.3, si la sesión usa `GTK_IM_MODULE=ibus`, la aplicación usa el método de entrada integrado de GTK (`simple`), que compone bien las teclas muertas. Dentro de la aplicación no funcionan los motores de IBus que componen caracteres (japonés, chino, coreano…).

## GCD se queda en «Un momento…» o no pasa la comprobación de Cloudflare

El panel necesita la cookie `cf_clearance` para superar la comprobación anti-robots de Cloudflare de comics.org.
Si el panel no la recibe (por ejemplo, bloqueo de cookies de terceros a nivel de sistema), la ficha no cargará.
Esta cookie solo vive en memoria mientras la aplicación está abierta.

## Universo Marvel muestra el aviso de consentimiento de cookies en cada ficha

Puede ocurrir a usuarios de la Unión Europea; la web necesita su propia cookie de sesión para recordar que ya se
aceptó. Es un problema conocido y no crítico de la web (a veces vuelve a salir más de una vez por sesión); no
afecta a la identificación ni a los metadatos.

## Un logotipo de editorial no aparece o aparece el de otra editorial

- Comprueba que el archivo está en `~/.local/share/gnometeca/logos` con el nombre exacto que indica la ayuda
  de la etiqueta (para las 8 editoriales con logotipo automático: Forum, Panini, Vértice, Planeta DeAgostini, ECC,
  Zinco, Norma, Bruguera).
- Para el resto de editoriales, el nombre del archivo debe compartir todas las palabras con el nombre de la
  editorial (en cualquier sentido); si el archivo no aparece, revisa que no haya erratas en el nombre (por
  ejemplo, un punto de más antes de la extensión).
- Si acabas de instalar una nueva versión y el cambio no se refleja, revisa primero la sección de arriba.

## «Usar esta ficha» no compara la portada en GCD

Es una limitación conocida y permanente: el CDN de imágenes de comics.org (`files1.comics.org`) está detrás de
Cloudflare y bloquea tanto `fetch()` como la lectura por `<canvas>` de una imagen ya cargada (CORS). Universo
Marvel y Tebeosfera sí comparan portada porque no tienen esa protección.

## «Usar esta ficha» en GCD dice «No se pudo consultar la API pública de GCD»

Pasa cuando el número de la ficha no está en tu índice local y la consulta de respaldo a la API pública de comics.org
falla (sin conexión, servicio caído o un número que la API no tiene). Reinténtalo más tarde; si el número es de España,
vuelve a importar el volcado de GCD en Ajustes para tenerlo en el índice local.

## Los candidatos de GCD no comparan portada

El volcado descargable de GCD no incluye imágenes, solo texto y código de barras: es una limitación del propio
volcado, no de la aplicación. Solo el índice de tu colección, Universo Marvel, Tebeosfera y ComicVine comparan
imagen.

## El índice de GCD parece antiguo tras actualizar

Si la aplicación avisa de que el índice de GCD es antiguo tras actualizar de versión, vuelve a importar el
volcado con **Importar volcado de GCD…**.

## Escribir metadatos en RAR no funciona

Hace falta el programa `rar` (no es software libre, no se instala automáticamente). Sin él, se puede leer RAR
(con `unrar` o `7z`) pero no escribir metadatos en él.

## El asistente no responde o no encuentra OpenCode

Pulsa **Probar** en Ajustes → Asistente. Comprueba que la orden `opencode` está instalada y accesible para la
aplicación y que tiene un proveedor configurado. Los errores de un proveedor (por ejemplo, de su búsqueda web) vienen
de OpenCode y se resuelven en su configuración.

## El asistente dice que no queda cuota

Los modelos gratuitos de OpenCode tienen un límite. Elige otro modelo en Ajustes → Asistente o espera a que se renueve.

## Un personaje del Handbook con dos trajes sale en una sola ficha

Los libros añadidos antes de la 1.4.0 conservan el índice antiguo: quita el volumen y vuelve a añadirlo. Lo que hubieras
corregido en la ficha conjunta no pasa solo a las dos nuevas.

## No sale la pestaña «Juego de rol» o falla al añadir un libro

Hacen falta `poppler-utils` y `tesseract-ocr`. Si un personaje no se abre solo, puede que su nombre se leyera con
alguna errata: elígelo en la lista y se recordará. Si añadiste un libro con una versión de desarrollo anterior,
quítalo y vuelve a añadirlo para rehacer su índice.

## Una ficha de personaje muestra «?», «Revisar» o datos erróneos

La lectura es por OCR. «?» es un dato que no se pudo leer y «Revisar», una suma que no cuadra. Compara con las
páginas y usa **Editar**.

## Otras limitaciones conocidas

- Los créditos y géneros de GCD dependen de lo que hayan anotado sus colaboradores (no todos los números los
  tienen). Las sinopsis de GCD casi siempre están en inglés (solo ~7 % de las historias las tiene).
- El umbral de coincidencia de portadas está calibrado con portadas sintéticas; puede necesitar ajuste con
  portadas reales.
- La lectura de código de barras depende de `zbarimg` y de que el código sea legible en la imagen.
- ComicVine limita las peticiones por clave; cada identificación consume unas pocas.
- La lista de series de Mi colección supone que una carpeta es una serie: en carpetas con varias series mezcladas
  no se calculan huecos correctamente.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
