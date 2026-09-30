# File Structure

## User data

| Path | Content |
|---|---|
| `~/.config/comic-identify/config.json` | Settings and ComicVine key (permissions 600) |
| `~/.local/share/comic-identify/gcd_es.db` | Local GCD index (Spanish-language editions) |
| `~/.local/share/comic-identify/universomarvel.db` | Universo Marvel index and saved records |
| `~/.local/share/comic-identify/tebeosfera.db` | Tebeosfera index and saved records |
| `~/.local/share/comic-identify/library.db` | Your collection's index (My Collection) |
| `~/.local/share/comic-identify/renames.log` | Rename log (for undo) |
| `~/.local/share/comic-identify/metadata.log` | Metadata write log (for undo) |
| `~/.local/share/comic-identify/gcstar.log` | GCstar transfer log (for undo) |
| `~/.cache/comic-identify/logos` | Downloaded publisher logos |
| `~/.cache/comic-identify/icons` | Website icons (dropdown and credits) |
| `~/.cache/comic-identify/ai` | AI assistant working folder (only the cover) |
| `~/.cache/comic-identify/webkit` and `~/.local/share/comic-identify/webkit` | WebKit panel cache and cookies (no persistent cookies except GCD's `cf_clearance`, kept in memory) |
| `~/.local/share/comic-identify/logos` | User-supplied publisher logos |

## Custom publisher logos

For publishers without their own logo, you can save a `.png`, `.jpg` or `.svg` in
`~/.local/share/comic-identify/logos` with the name shown in the tag's tooltip (e.g. `ediciones-b.png`). For the 8
publishers with an automatic logo (Forum, Panini, Vértice, Planeta DeAgostini, ECC, Zinco, Norma, Bruguera), the
file is matched by its exact short name (`forum.png`, `ecc.png`…); for the rest, by word matching (since
Tebeosfera, before a record is fetched, only gives the publisher fragment from its URL).

## Backups

Each backup is a `.zip` with the indexes (collection, GCD, Universo Marvel, Tebeosfera), settings and undo logs,
plus a manifest with each file's SHA-256. The destination folder is chosen in **Settings**. GCstar's `.gcs` file
and the comics themselves are **not** part of the backup.

## Source code (repository)

```
src/comic_identify/
├── gui.py              # GTK4 interface, panels, dialogs
├── identify.py         # Identification logic and candidates
├── metadata.py         # ComicInfo.xml reading/writing
├── gcd.py               # Grand Comics Database index and access
├── universomarvel.py    # Universo Marvel client and index
├── umficha.py           # Universo Marvel record parser
├── tebeosfera.py         # Tebeosfera client and index
├── tbficha.py            # Tebeosfera record parser
├── sources.py            # Search websites and stores
├── logos.py              # Publisher logo resolution
├── webfilter.py           # WebKit panel content-blocking rules
├── backup.py              # Backups and restore
└── settings.py            # Persistent settings
```

See also: [Technical Specifications](en-01-3-technical-specifications).
