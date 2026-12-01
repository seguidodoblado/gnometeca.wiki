# Descripción del producto

## ¿Qué es?

Comic Identify es una aplicación de escritorio para Linux (GTK 4 + PyGObject) que identifica y cataloga cómics
digitales (CBR, CBZ, CB7). Está pensada para un uso personal: no tiene servidor, no crea cuentas y toda la
información vive en el equipo del usuario.

## Público objetivo

Personas con una colección de cómics digitalizados (escaneados o descargados legalmente) que quieren:

- Saber qué es cada archivo cuando el nombre no lo deja claro.
- Escribir metadatos `ComicInfo.xml` correctos para lectores como Kavita, Komga o ComicTagger.
- Mantener organizada su colección de [GCstar](https://www.gcstar.org/).
- Localizar huecos en sus colecciones (números que faltan).
- Consultar quiénes son los personajes de un cómic, también en sus propios manuales.

## Problema que resuelve

Identificar un cómic manualmente es lento: hay que buscar en varias webs, comparar portadas y rellenar campos a
mano. Comic Identify automatiza ese proceso combinando:

- **Índices locales** (tu colección, Grand Comics Database, Universo Marvel, Tebeosfera) para búsquedas
  instantáneas, sin red y sin límites.
- **Comparación visual de portadas** (hash perceptual) para acertar el ejemplar exacto, incluso sin saber el
  número.
- **ComicVine**, para ediciones americanas y como respaldo.

A partir de ahí, escribe los metadatos, normaliza los nombres de archivo y carpeta, y transfiere el resultado a
GCstar, todo con posibilidad de deshacer.

## Qué NO hace

- No incluye ningún libro ni su contenido: el *Official Handbook* y los manuales del juego de rol los pone el usuario.
- No lee el cómic ni sustituye a un lector (Komga, Kavita, etc.).
- No usa OCR sobre la portada: se descartó porque no lee bien los logotipos de los cómics.
- No rastrea webs de terceros de forma masiva: Universo Marvel y Tebeosfera se consultan página a página, solo
  cuando el usuario elige un resultado, con pausas entre peticiones.
- No gestiona pagos ni enlaces de afiliado en las webs de compra que abre.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
