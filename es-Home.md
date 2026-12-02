# Gnometeca

Aplicación de escritorio (GTK 4 + PyGObject, interfaz en español e inglés) para identificar y catalogar una colección de
cómics digitales (CBR, CBZ y CB7), con metadatos `ComicInfo.xml` y transferencia a GCstar.

---

## 🚀 Visión general

**Gnometeca** identifica un cómic a partir de su portada o de su título contra varias fuentes —tu propia
colección, Grand Comics Database (GCD), Universo Marvel, Tebeosfera y ComicVine—, normaliza nombres de archivo y
carpeta, escribe metadatos `ComicInfo.xml` y transfiere el resultado a una colección de GCstar. Es una herramienta
personal, sin servidor ni cuenta: todo vive en tu equipo.

---

## 🌟 Características principales

- **Identificación multi-fuente**: tu colección, GCD, Universo Marvel, Tebeosfera y ComicVine, por título/número o
  por parecido de portada.
- **Metadatos completos**: escribe `ComicInfo.xml` con créditos, género, personajes, fecha, ISBN y más, con
  deshacer.
- **Normalización**: renombra archivos y carpetas según un patrón configurable.
- **Transferencia a GCstar**: añade el cómic catalogado, con portada, sin tocar el resto de tu colección `.gcs`.
- **Copias de seguridad** verificadas (SHA-256) de índices y ajustes, con restauración.
- **Buscar y comprar**: accesos directos a webs de cómic y tiendas.
- **Paneles propios**: las colecciones y fichas de Universo Marvel, Tebeosfera y GCD, y tu serie y tu archivo en los
  resultados de «Mi colección».
- **Personajes**: fichas de Universo Marvel, Wikipedia, tu *Official Handbook* y tus libros del juego de rol de TSR,
  con buscador.
- **Asistente de IA opcional** (OpenCode) para los cómics que ninguna fuente reconoce.

---

## 📘 Documentación

1. [Descripción del producto](es-01-1-descripcion-producto)
2. [Interfaz de usuario](es-01-2-interfaz-usuario)
3. [Especificaciones técnicas](es-01-3-especificaciones-tecnicas)
4. [Instalación y configuración](es-01-4-instalacion-configuracion)
5. [Guía de uso](es-01-5-guia-uso)
6. [Estructura de archivos](es-01-6-estructura-archivos)
7. [Solución de problemas](es-01-7-solucion-problemas)
8. [Glosario](es-01-8-glosario)
9. [Historial de versiones](es-01-9-historial-versiones)

---

## 🛠️ Primeros pasos

1. **Instalación**: consulta [Instalación y configuración](es-01-4-instalacion-configuracion).
2. **Uso básico**: consulta la [Guía de uso](es-01-5-guia-uso).
3. **Detalle técnico**: consulta las [Especificaciones técnicas](es-01-3-especificaciones-tecnicas) para las
   fuentes de identificación y cómo funcionan.

---

## 🤝 Contribuir

El proyecto es personal, pero el código es público. Los informes de fallos y las propuestas pueden abrirse como
[issues en GitHub](https://github.com/seguidodoblado/gnometeca/issues).

---

## 📄 Licencia

Este proyecto se distribuye bajo la GNU General Public License, versión 3 o posterior (`COPYING` en el repositorio).

---

## ❓ ¿Necesitas ayuda?

1. Consulta [Solución de problemas](es-01-7-solucion-problemas).
2. Revisa el [Glosario](es-01-8-glosario) para los términos técnicos.
3. Abre un issue en el repositorio si no encuentras respuesta.

---

## 📅 Historial de versiones

Consulta [Historial de versiones](es-01-9-historial-versiones) o el `CHANGELOG.md` completo del repositorio.

---

Gnometeca es un proyecto independiente: no está afiliado ni respaldado por el Proyecto GNOME ni por la Fundación GNOME.

**Última actualización**: 2026-12-02
