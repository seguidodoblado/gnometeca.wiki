# Version History

This is a summary of the main milestones. Full, version-by-version detail is in
[`CHANGELOG.md`](https://github.com/seguidodoblado/gnometeca/blob/main/CHANGELOG.md) in the repository.

## Current version: 2.1.0 (2026-12-24)

## Main milestones

- **0.20.x–0.21.0** — Verified backups with restore.
- **0.22.0–0.24.0** — Full Universo Marvel integration (first publishers).
- **0.26.0** — Light/dark theme and publisher logos.
- **0.26.1–0.26.3** — Right-panel refinements.
- **0.27.0** — GCD credits, genre and characters flowing into metadata.
- **0.28.0** — "Use this record" in the panel, alternative candidates for numberless series, "Buy → All",
  `BlackAndWhite` field.
- **0.29.0** — Translation/Edition credits into the GCstar comment; `BlackAndWhite` → "Color"/"B&W" tags in
  GCstar.
- **0.30.0** — **Tebeosfera** as a source for every publisher (index built from its public sitemaps); new result
  ordering (Collection, Tebeosfera, Universo Marvel, GCD).
- **0.31.0** — Universo Marvel expanded to its full 31 publishers (previously only Forum/Planeta, Panini and
  Vértice).
- **0.32.0** — Universo Marvel and Tebeosfera credits in Settings/About.
- **0.33.0** — Lighter Tebeosfera records (third-party and ad blocking).
- **0.34.0** — Reverted 0.33.0's on-disk cookie persistence (it kept tracking cookies); no persistent cookies
  except GCD's `cf_clearance`.
- **0.35.0** — Fixed publisher logo matching for Tebeosfera's partial publisher names.
- **0.36.0** — "Use this record" also on GCD (instant resolution, local index).
- **0.37.0** — "Delete data" button on ComicInfo.xml; Editorial Ivrea added to shopping sites; Zona Negativa
  removed from search sources.
- **0.38.0** — Fixed a visual bug in the "Delete data" button (it widened the window).
- **0.39.0** — Changed (later reverted) the panel's User-Agent to avoid Universo Marvel consent notices.
- **0.40.0** — Another attempt to avoid the Universo Marvel consent notice: stopped blocking its cookies (the notice can still appear; it is a known issue).
- **0.41.0** — Full revert of the User-Agent change (it broke GCD's Cloudflare check); fixed a logo cross-match
  between publishers sharing a word ("Planeta").
- **0.41.1** — Simplified README, now with an English version; the `.deb` takes its version from `debian/changelog`.
- **0.41.2** — The first request to Universo Marvel and Tebeosfera no longer waits needlessly on a freshly booted
  machine. Packaging: the `.deb` passes lintian with no tags, installs in `/usr/share/comic-identify` (it used to be
  `/opt/comic-identify`) and ships a manual page; the repository now has continuous integration.
- **0.41.3** — Automatic release deployment: when a tag is pushed, a workflow builds the `.deb`, runs lintian on it and
  leaves the release as a draft to review and publish.
- **0.42.0** — Third "System" button in Settings, next to Light and Dark, that follows the desktop's light/dark
  theme instead of pinning a chosen one.
- **0.43.0** — "Use this record" on GCD queries comics.org's public API as a last resort when the number isn't in
  the imported local index (it doesn't bring the cover).
- **0.44.0** — Interface in Spanish and English, with a language selector in Settings (System, Español, English).
  The release deployment only happens if CI passes on the tagged commit.
- **0.44.1** — "About" with GTK's standard GPL-3.0-or-later license and translator credits, the package declares
  GPL-3+ and system icons on the tabs.
- **0.44.2** — Real application ID (`io.github.seguidodoblado.ComicIdentify`, instead of the example one) and a
  release deployment that publishes the same `.deb` that CI built and checked.
- **0.44.3** — Fixes floating dead keys (accents) with IBus 1.5.29 and GTK 4 (#24): with `GTK_IM_MODULE=ibus`, GTK's
  built-in input method is used.
- **0.45.0** — The interface (`gui.py`, 3,495 lines) is split into one module per screen inside `ui/` (#20), with no
  behaviour change. Fixes the GCstar transfer, which got stuck without a message when the cover already existed, and the
  Universo Marvel price with two currencies (`395 ptas. - 2,37 €`), which ended up in Format.
- **1.0.0** — The application is renamed **Gnometeca**, with automatic migration of your data and
  of old backups. Native panels for Universo Marvel, Tebeosfera, GCD and your files; character pages (Universo Marvel,
  Wikipedia, ComicVine, your Official Handbook and your TSR role-playing books) with search; an entry workshop for the
  role-playing game (manual corrections, forms, pictures, translation, read cache); the character's name in Spanish and
  English corrections from the record itself; panels that widen by dragging; the assistant in its own panel, OpenCode only;
  and a reorganized Settings and "Identify" tab.
- **1.1.0** — Extract a character picture from your book's PDF or from your own image, with manual retouching; pictures are
  stored as WebP and unused ones can be moved to the trash; Spanish names in the workshop and search in both languages; the
  right panel can take the whole centre and the workshop can be maximized; known records appear at once; fast close and
  backups holding only the pictures in use (5 automatic copies).
- **1.2.0** — Role-playing records you can complete (figures, defenses, pictures and boosts per power; summary of powers,
  equipment and vehicles; the whole record in English); records that adapt to the width, a "Version" row and Handbook
  levels as ladders; Google translation by default; assistant templates with a greeting; pictures from Google.
- **1.3.0** — Form comparison with the column shifts gained or lost, ranks highlighted in descriptions, word
  replacement in the editors, English versions of your own texts and fixed-size pictures.
- **1.4.0** — Laid-out long texts (automatic or with the assistant), out-of-quota notice, range and ammunition units,
  items that grant powers, “no record” marks, ComicVine powers by family, two Handbook versions for characters with two
  records, and zoom in the image extractor.
- **1.5.0** — Reordering of workshop blocks and of the items in "Details", content years from a Universo Marvel series,
  and the identification model also in Settings.
- **1.6.0** — Unified Power with a type (Attack, Defense, Alteration, Equipment) and foldable manifestations, with migration of
  what you saved (preview and backup); stable internal identifier; effect on another character; data that differs per form;
  the workshop as the only place where a role-playing record is corrected, with "Replace everywhere" per character; and
  GTK warnings fixed.
- **1.7.0** — Powers with several aspects, vehicles of their own nature, data per form, redesigned edit form, the three
  scales of each rank and the Null and Beyond ranks; image search and fill-from-text are removed.
- **1.8.0** — ComicVine with full credits, series index, pictures in biographies and a comics gallery for each
  character; the GCstar transfer and "Extract cover" are removed.
- **2.0.0** — Visual shelf to browse the collection by covers (with a map), own comic reader replacing Comix, and
  improvements to ComicVine and the Metadata window.
- **2.0.1** — The reader's magnifier also works in vertical scroll mode.
- **2.1.0** — "Collection metadata" to tag a whole series at once, "Delete folder metadata", write progress, maximisable
  Catalog windows and file names without content years.

See also: [Troubleshooting](en-01-7-troubleshooting).
