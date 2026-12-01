# Glosario

**ComicInfo.xml**
: Formato estándar de metadatos para cómics digitales, leído por lectores como Kavita, Komga y ComicTagger.
Comic Identify lo lee y escribe dentro del propio archivo CBZ/CBR/CB7.

**GCD (Grand Comics Database)**
: Base de datos colaborativa de cómics ([comics.org](https://www.comics.org/)), con licencia CC BY-SA 4.0. Se usa
mediante un volcado SQLite descargable que el usuario importa localmente.

**Universo Marvel**
: Web personal ([fichas.universomarvel.com](https://fichas.universomarvel.com/)) con el catálogo más completo de
ediciones españolas de Marvel (31 editoriales).

**Tebeosfera**
: Web de la Asociación Cultural Tebeosfera ([tebeosfera.com](https://www.tebeosfera.com/)) con el catálogo de
toda la historieta editada en España, de cualquier editorial.

**ComicVine**
: Base de datos de cómics con API pública ([comicvine.gamespot.com](https://comicvine.gamespot.com/)), mejor
cobertura de ediciones americanas.

**GCstar**
: Gestor de colecciones ([gcstar.org](https://www.gcstar.org/)) al que Comic Identify puede transferir los cómics
catalogados.

**dHash (hash perceptual)**
: Huella digital de una imagen que permite comparar el parecido visual entre dos portadas, tolerante a escala,
compresión y márgenes.

**Ficha**
: Página de un catálogo (GCD, Universo Marvel, Tebeosfera o ComicVine) con los datos de una serie o de un
ejemplar concreto.

**Usar esta ficha**
: Botón del panel derecho, en la ficha de un número; la convierte en el resultado elegido para la identificación.

**ACP (Agent Client Protocol)**
: Protocolo con el que la aplicación conversa con OpenCode desde su propio panel.

**FASERIP**
: Las siete características del juego de rol de Marvel de TSR: Fighting, Agility, Strength, Endurance, Reason,
Intuition y Psyche.

**OCR**
: Lectura del texto de una imagen (aquí, con `tesseract`), usada en tu Handbook y tus libros del juego de rol.

**Ficha en uso**
: La ficha elegida, de la que «Catalogar» toma los datos.

**Índice**
: Base de datos local (SQLite) que permite buscar sin conexión y sin límites: de tu colección, de GCD, de
Universo Marvel o de Tebeosfera. Los de tus libros de personajes son archivos JSON.

**Volcado (dump)**
: Copia completa descargable de la base de datos de GCD, en SQLite, que se importa una vez para generar el
índice local.

**Sello**
: Marca editorial concreta bajo una editorial (p. ej. «Forum» es un sello de Planeta DeAgostini).

**Normalizar**
: Renombrar un archivo o una carpeta según un patrón configurable a partir de los datos de la ficha elegida.

**BlackAndWhite**
: Campo de `ComicInfo.xml` que indica si el cómic es en blanco y negro o en color.

**Cloudflare (comprobación anti-robots)**
: Sistema de protección de algunas webs (como comics.org) que exige comprobar que quien accede es un navegador
real; Comic Identify lo supera navegando dentro de un panel WebKit real, nunca automatizando peticiones a esas
páginas.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
