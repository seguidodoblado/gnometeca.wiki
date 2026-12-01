# Glossary

**ComicInfo.xml**
: Standard metadata format for digital comics, read by apps like Kavita, Komga and ComicTagger. Comic Identify
reads and writes it inside the CBZ/CBR/CB7 file itself.

**GCD (Grand Comics Database)**
: Collaborative comics database ([comics.org](https://www.comics.org/)), CC BY-SA 4.0 licensed. Used via a
downloadable SQLite dump that the user imports locally.

**Universo Marvel**
: Personal website ([fichas.universomarvel.com](https://fichas.universomarvel.com/)) with the most complete
catalog of Spanish-language Marvel editions (31 publishers).

**Tebeosfera**
: Website of the Tebeosfera cultural association ([tebeosfera.com](https://www.tebeosfera.com/)) with a catalog
of every comic published in Spain, from any publisher.

**ComicVine**
: Comics database with a public API ([comicvine.gamespot.com](https://comicvine.gamespot.com/)), with better
coverage of American editions.

**GCstar**
: Collection manager ([gcstar.org](https://www.gcstar.org/)) that Comic Identify can transfer cataloged comics
to.

**dHash (perceptual hash)**
: A digital fingerprint of an image that lets two covers be compared for visual similarity, tolerant to scale,
compression and margins.

**Record**
: A catalog page (GCD, Universo Marvel, Tebeosfera or ComicVine) with the data for a series or a specific issue.

**Use this record**
: Button in the right panel, on an issue's record; makes it the chosen result for identification.

**ACP (Agent Client Protocol)**
: Protocol the app uses to talk to OpenCode from its own panel.

**FASERIP**
: The seven abilities of TSR's Marvel role-playing game: Fighting, Agility, Strength, Endurance, Reason, Intuition
and Psyche.

**OCR**
: Reading the text in an image (here, with `tesseract`), used on your Handbook and role-playing books.

**Record in use**
: The chosen record, which "Catalog" takes its data from.

**Index**
: Local database (SQLite) that allows offline, unlimited searching: of your collection, GCD, Universo Marvel or
Tebeosfera.

**Dump**
: A full downloadable copy of GCD's database, in SQLite, imported once to build the local index.

**Imprint**
: A specific editorial brand under a publisher (e.g. "Forum" is an imprint of Planeta DeAgostini).

**Normalize**
: Rename a file or folder following a configurable pattern based on the chosen record's data.

**BlackAndWhite**
: `ComicInfo.xml` field indicating whether the comic is black-and-white or color.

**Cloudflare (anti-bot check)**
: A protection system used by some websites (like comics.org) requiring proof that the visitor is a real browser;
Comic Identify satisfies it by browsing inside a real WebKit panel, never by automating requests to those pages.

See also: [Technical Specifications](en-01-3-technical-specifications).
