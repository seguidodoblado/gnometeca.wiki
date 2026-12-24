# File Structure

## User data

The first time it starts after the application's previous name, it moves the `~/.config/comic-identify`, `~/.local/share/comic-identify` and `~/.cache/comic-identify` folders to `gnometeca` (nothing is copied). If the new folder already exists, nothing is mixed and the old one is left as it was. Backups named `comic-identify-*.zip` are still listed and restored.

| Path | Content |
|---|---|
| `~/.config/gnometeca/config.json` | Settings, ComicVine key and the width you gave the panels (permissions 600) |
| `~/.local/share/gnometeca/gcd_es.db` | Local GCD index (Spanish-language editions) |
| `~/.local/share/gnometeca/universomarvel.db` | Universo Marvel index and saved records |
| `~/.local/share/gnometeca/tebeosfera.db` | Tebeosfera index and saved records |
| `~/.local/share/gnometeca/library.db` | Your collection's index (Collection) |
| `~/.local/share/gnometeca/handbook.json` | Index of your Official Handbook and chosen entries |
| `~/.local/share/gnometeca/handbook-es.json` | Translations, corrections, English corrections and Spanish names of those entries |
| `~/.local/share/gnometeca/rpg.json` | Index of your role-playing books, with the entries corrected in the workshop |
| `~/.local/share/gnometeca/rpg-es.json` | Translations, corrections, English corrections and Spanish names of those entries |
| `~/.local/share/gnometeca/rpg-images/` | Your pictures for the role-playing entries (WebP) |
| `~/.local/share/gnometeca/records.db` | What was already read from your books' entries (can be deleted: it is read again) |
| `~/.local/share/gnometeca/assistants.json` and `asistentes/` | Your assistant templates, with background and icon |
| `~/.local/share/gnometeca/comicvine.db`, `comicvine.json` and `comicvine-es.json` | ComicVine characters looked up (one-month cache), the one you chose and its translations |
| `~/.local/share/gnometeca/renames.log` | Rename log (for undo) |
| `~/.local/share/gnometeca/metadata.log` | Metadata write log (for undo) |
| `~/.cache/gnometeca/logos` | Downloaded publisher logos |
| `~/.cache/gnometeca/icons` | Website icons (dropdown and credits) |
| `~/.cache/gnometeca/miniaturas` | Thumbnails of the entries' pages (rebuilt when needed) |
| `~/.cache/gnometeca/ai` | AI assistant working folder (only the cover) |
| `~/.cache/gnometeca/webkit` and `~/.local/share/gnometeca/webkit` | WebKit panel cache and cookies (no persistent cookies except GCD's `cf_clearance`, kept in memory) |
| `~/.local/share/gnometeca/logos` | User-supplied publisher logos |

## Custom publisher logos

For publishers without their own logo, you can save a `.png`, `.jpg` or `.svg` in
`~/.local/share/gnometeca/logos` with the name shown in the tag's tooltip (e.g. `ediciones-b.png`). For the 8
publishers with an automatic logo (Forum, Panini, Vértice, Planeta DeAgostini, ECC, Zinco, Norma, Bruguera), the
file is matched by its exact short name (`forum.png`, `ecc.png`…); for the rest, by word matching (since
Tebeosfera, before a record is fetched, only gives the publisher fragment from its URL).

## Backups

Each backup is a `.zip` with the indexes (collection, GCD, Universo Marvel, Tebeosfera, Handbook and role-playing, with their translations and corrections; not the books), settings and undo logs,
plus a manifest with each file's SHA-256. Of your pictures, those used by an entry are included. The destination
folder is chosen in **Settings**. On closing, an automatic one is made only if something changed (the window
disappears and the backup finishes behind) and the latest 5 are kept by default; manual ones are never deleted. Your comics are **not** part of the backup.

## Files installed by the package

| Path | Content |
|---|---|
| `/usr/bin/gnometeca` | Launcher: sets `PYTHONPATH` and runs `python3 -m gnometeca` |
| `/usr/share/gnometeca/` | Application code (`gnometeca/`, with the compiled translations) and its icon |
| `/usr/share/applications/gnometeca.desktop` | Application menu entry |
| `/usr/share/icons/hicolor/scalable/apps/gnometeca.svg` | Icon |
| `/usr/share/man/man1/gnometeca.1.gz` and `/usr/share/man/es/man1/gnometeca.1.gz` | Manual page, in English and Spanish |
| `/usr/share/doc/gnometeca/` | `copyright` and `changelog.Debian.gz` |

Up to 0.41.1 the application was installed in `/opt/comic-identify`.

## Source code (repository)

```
src/gnometeca/
│
│   # ── Entry points and version
├── __init__.py        # Package version and GTK input method (IBus → "simple")
├── __main__.py        # Entry point (python -m gnometeca)
├── cli.py             # Command-line commands (search the local index)
│
│   # ── Identification
├── identify.py        # Identification logic and candidates
├── barcode.py         # Cover barcode reading (zbarimg)
├── covers.py          # Cover extraction from CBZ/CBR
├── hashing.py         # Perceptual cover hashing and comparison
├── library.py         # Local index of the collection's covers
├── collection.py      # Collection series and their gaps
├── collectionfill.py  # "Collection metadata": finds the other numbers of a series and matches the files
├── shelf.py           # The visual shelf: Type → Franchise/Country → Category → Series → issues
│
│   # ── Data sources
├── gcd.py             # Grand Comics Database index and access
├── gcd_api.py         # comics.org public API: last resort for "Use this record"
├── universomarvel.py  # Universo Marvel client and index
├── umficha.py         # Universo Marvel record parser
├── tebeosfera.py      # Tebeosfera client and index
├── tbficha.py         # Tebeosfera record parser
├── comicvine.py       # Minimal ComicVine API client
├── wikipedia.py       # Characters on Spanish Wikipedia (its official API)
├── wikiarticle.py     # Parts of a Wikipedia article shown in the panel
├── personajes.py      # Universo Marvel character pages: index and links
├── charsearch.py      # Character search over what you already have, offline
├── catalogview.py     # What the catalog panel shows (no UI)
├── handbook.py        # Your Official Handbook as a character source
├── glossary.py        # Handbook sections and values already in Spanish
├── rpg.py             # Your TSR Gamer's Handbooks as a character source
├── rpgindex.py        # Reads the "Contents" page of a Gamer's Handbook
├── rpgtables.py       # Multi-column ability tables (Thor), from the words of the whole page
├── rpgfixes.py        # Role-playing entries corrected by hand, stored inside rpg.json
├── rpgimages.py       # Your pictures for those entries (rpg-images/ folder)
├── rpgworkshop.py     # Entry workshop logic: state of each entry, moving between characters
├── readcache.py       # What was already read from the entries (records.db): no repeated OCR
├── thumbs.py          # Page thumbnails, kept in the cache
├── imagecut.py        # Cropping a picture and removing its background (no UI)
├── retouch.py         # Retouching a crop by hand: brush and undo (no UI)
├── cvcharacters.py    # ComicVine characters: search, record in sections and chunks to translate
├── cvpowers.py        # ComicVine powers grouped into families
├── pagelayout.py      # Page window maths: stacking, centring and zoom
├── rpgrecord.py       # Text of a TSR entry: abilities, data and texts
├── gtranslate.py      # Translating with Google, with no key
├── levels.py          # Handbook levels in words: their rung on each scale
├── reflist.py         # Appearance lists, one per entry
├── versions.py        # A character's versions (books) and their label
├── boosts.py          # What you add to a role-playing record and the boosts it gives
├── rpgsummary.py      # Summary of powers, equipment, vehicles and defenses
├── rankwords.py       # Where a power description names a rank
├── units.py           # Range and ammunition units
├── textsub.py         # Replace a word or a name with another in a text
├── textlayout.py      # Splits a long text into paragraphs and lists without touching its words
├── layouts.py         # Asks the assistant for that split and stores the one you accept
├── rpgforms.py        # Personal data of each form
├── personas.py        # Assistant templates
├── sources.py         # Search websites and stores
│
│   # ── Metadata, names and export
├── comicinfo.py       # ComicInfo.xml reading/writing in CBZ/CBR/CB7
├── metadata.py        # Batch metadata writing, with an undo log
├── metaform.py        # Metadata form logic (no UI)
├── naming.py          # Normalized file names from a pattern
├── renamer.py         # Safe file and folder renaming, with undo
├── tools.py           # External programs (unrar, rar, 7z) that cannot prompt
│
│   # ── Application
├── backup.py          # Backups and restore
├── settings.py        # Persistent settings (ComicVine key, folders, panel widths)
├── legacy.py          # Migration from the previous name: moves settings, data and cache to the new folder
├── assistant.py       # AI assistant: your OpenCode, in the application panel
├── acp.py             # Agent Client Protocol client (JSON-RPC)
├── quota.py           # Detects in the OpenCode log that the assistant has run out of quota
├── translate.py       # Translating a record with the assistant, separate session
├── chatmarkup.py      # Reply Markdown as Pango markup
├── chatapps.py        # Asking in the Claude and ChatGPT desktop apps
│
│   # ── Resources
├── assets/
│   ├── gnometeca.svg   # Application icon
│   └── icons/               # Own symbolic icons (Handbook, role-playing, Uatu, translate, shelf categories,
│                             #   reader fit-width/height)
│
│   # ── Language (i18n/ package)
├── i18n/
│   ├── __init__.py    # gettext translations: _(), ngettext() and install()
│   └── en/LC_MESSAGES/gnometeca.mo   # Compiled English catalog (not versioned)
│
│   # ── Graphical interface (ui/ package)
└── ui/
    ├── __init__.py    # Interface package
    ├── gui.py         # Interface entry point (run_gui)
    ├── window.py      # Main window (Window, assembled from the mixins) and the GTK application
    ├── constants.py   # Interface constants and CSS
    ├── widgets.py     # GTK loading, icons, buttons and the notes box
    ├── identify.py    # "Identify" tab: cover, search and candidates
    ├── results.py     # Result rows and publisher logos
    ├── preview.py     # Right panel: web or native record of the chosen source
    ├── viewer.py      # Opens the reader when enlarging a page or from the shelf
    ├── comic_reader.py # Comic reader: carousel, thumbnails, image fit, magnifier and manga mode
    ├── metadata.py    # Metadata (ComicInfo.xml) dialog for files and folders
    ├── fillcollection.py # "Collection metadata" window: pairs by number and cover, and a pending-items assistant
    ├── normalizers.py # Normalise file and folder names
    ├── assistant.py   # AI assistant (conversation with OpenCode)
    ├── catalog.py     # Native panel for Universo Marvel, Tebeosfera and GCD
    ├── localpanel.py  # "Collection" panel: your series and that file
    ├── charpanel.py   # Character search
    ├── handbook.py    # Your Official Handbook: Settings and its tab
    ├── rpgpanel.py    # TSR books: Settings and "Role-playing game" tab
    ├── rpgrecordview.py # Role-playing record: tables, translation and corrections
    ├── rpgmedia.py    # Character picture and page thumbnail, at the top of the record
    ├── extractor.py   # Extracting, cropping and retouching an entry's picture
    ├── retouchview.py # The retouch canvas, with zoom and brush
    ├── pageviewer.py  # Large pages window: wheel to move, Shift + wheel to zoom
    ├── taller.py      # Entry workshop: list, per-character panels, sliders, pictures and translation
    ├── workshop.py    # How the workshop opens from the main window
    ├── cvpanel.py     # ComicVine characters: tab, list to choose from and translation
    ├── powerchips.py  # Power chips in rows that wrap
    ├── rpgchart.py    # Star chart of the abilities
    ├── rpgscale.py    # The three scales of a rank, unfolded below its band
    ├── arranged.py    # A box that lays out its children itself
    ├── replacebar.py  # The "Replace everywhere" row of the record editors
    ├── layoutbar.py   # Laid-out long texts and “Lay out with the assistant”
    ├── confirm.py     # Resetting a record: button and confirmation
    ├── recordlayout.py# A record's layout according to the panel width
    ├── versionrow.py  # The "Version" row of the records
    ├── unitinput.py   # Range and ammunition inputs: amount and unit
    ├── wrapline.py    # A two-group line that wraps when they do not fit
    ├── uatu.py        # Conversation panel with the assistant
    ├── chatapps.py    # "Ask in chat" menu and copy bar
    ├── library.py     # "Collection" tab: series list and visual shelf
    ├── shelfview.py   # Visual shelf: cover grid by levels, zoom and "Catalog"
    ├── shelfmap.py    # Type map of the shelf (OpenStreetMap via libshumate)
    ├── settings.py    # "Settings" tab: keys, sources, theme, language, "About"
    ├── backup.py      # Backups and restore (dialogs)
    ├── theming.py     # Light/dark theme and per-mode icons
    ├── icons.py       # Website icons (favicons)
    ├── logos.py       # Publisher logo resolution
    └── webfilter.py   # WebKit panel content-blocking rules
```

At the repository root, besides the code:

```
po/
├── gnometeca.pot # Template with every translatable text
├── en.po              # English translation
└── README.md          # How to extract, translate and compile
i18n-extract.sh        # Regenerates the template and updates the .po files
i18n-compile.sh        # Compiles the .po files into the .mo files in src/gnometeca/i18n/
tests/test_i18n.py     # Tests for the language and catalog consistency
tests/test_gui.py      # Launches the interface tests in an isolated environment
tests/gui/             # Flows on the real window (test_flows.py), their scaffolding (conftest.py) and doubles (fakes.py)
tests/covers.py        # Synthetic covers for the tests
tests/test_packaging.py # Checks that debian/control matches the built package
build-deb.sh           # Builds the .deb
debian/                # Package files (changelog, control, rules, copyright, launcher, man pages…)
```

See also: [Technical Specifications](en-01-3-technical-specifications).
