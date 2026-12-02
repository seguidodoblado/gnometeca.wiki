# Gnometeca

Desktop application (GTK 4 + PyGObject, interface in Spanish and English) to identify and catalog a digital comic
collection (CBR, CBZ and CB7), with `ComicInfo.xml` metadata and transfer to GCstar.

---

## 🚀 Overview

**Gnometeca** identifies a comic from its cover or its title against several sources — your own collection,
Grand Comics Database (GCD), Universo Marvel, Tebeosfera and ComicVine —, normalizes file and folder names, writes
`ComicInfo.xml` metadata and transfers the result to a GCstar collection. It's a personal tool, with no server and
no account: everything lives on the user's machine.

---

## 🌟 Key features

- **Multi-source identification**: your own collection, GCD, Universo Marvel, Tebeosfera and ComicVine, by
  title/issue number or by cover similarity.
- **Full metadata**: writes `ComicInfo.xml` with credits, genre, characters, date, ISBN and more, with undo.
- **Normalization**: renames files and folders following a configurable pattern.
- **GCstar transfer**: adds the cataloged comic, with its cover, without touching the rest of your `.gcs`
  collection.
- **Verified backups** (SHA-256) of indexes and settings, with restore.
- **Search and buy**: shortcuts to comic websites and stores.
- **Native panels**: Universo Marvel, Tebeosfera and GCD collections and records, plus your series and file for
  "My Collection" results.
- **Characters**: pages from Universo Marvel, Wikipedia, your *Official Handbook* and your TSR role-playing books,
  with search.
- **Optional AI assistant** (OpenCode) for comics no source recognizes.

---

## 📘 Documentation

1. [Product Description](en-01-1-product-description)
2. [User Interface](en-01-2-user-interface)
3. [Technical Specifications](en-01-3-technical-specifications)
4. [Installation & Setup](en-01-4-installation-and-setup)
5. [Usage Guide](en-01-5-usage-guide)
6. [File Structure](en-01-6-file-structure)
7. [Troubleshooting](en-01-7-troubleshooting)
8. [Glossary](en-01-8-glossary)
9. [Version History](en-01-9-version-history)

---

## 🛠️ Getting started

1. **Installation**: see [Installation & Setup](en-01-4-installation-and-setup).
2. **Basic usage**: see the [Usage Guide](en-01-5-usage-guide).
3. **Technical detail**: see [Technical Specifications](en-01-3-technical-specifications) for the identification
   sources and how they work.

---

## 🤝 Contributing

This is a personal project, but the code is public. Bug reports and proposals can be opened as
[GitHub issues](https://github.com/seguidodoblado/gnometeca/issues).

---

## 📄 License

This project is distributed under the GNU General Public License, version 3 or later (`COPYING` in the repository).

---

## ❓ Need help?

1. Check [Troubleshooting](en-01-7-troubleshooting).
2. Review the [Glossary](en-01-8-glossary) for technical terms.
3. Open an issue in the repository if you can't find an answer.

---

## 📅 Version history

See [Version History](en-01-9-version-history) or the full `CHANGELOG.md` in the repository.

---

Gnometeca is an independent project: it is not affiliated with or endorsed by the GNOME Project or the GNOME Foundation.

**Last updated**: 2026-12-01
