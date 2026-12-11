# Technical Specifications

## Identification sources

| Source | Coverage | Network | Cover comparison |
|---|---|---|---|
| **Your collection** | Comics you've already indexed | No, local | Yes (perceptual hash) |
| **Grand Comics Database (GCD)** | Spanish-language editions (imported dump) | No, local after import | No (the dump doesn't include covers) |
| **Universo Marvel** | 31 publishers of Spanish Marvel editions | Yes, one page per record fetched | Yes |
| **Tebeosfera** | All comics published in Spain, any publisher | Yes, one page per record fetched | Yes |
| **ComicVine** | Any edition, better for American ones | Yes, official API | Yes |
| **Barcode** (`zbarimg`) | Exact match in GCD | No, local | Not applicable |

### Result ordering

While typing the title: your collection first, then Tebeosfera, Universo Marvel and GCD. With a cover open: your
collection and an exact barcode match first, then the rest ranked by cover similarity.

### Cover comparison

256-bit perceptual hash (dHash), tolerant to scale, compression and margins. GCD can't be compared visually
because its downloadable dump doesn't include images (only text and barcode data).

## Universo Marvel

[fichas.universomarvel.com](https://fichas.universomarvel.com/) has no API or public dump. The app downloads one
index page per publisher (31 spaced-out requests) to build `universomarvel.db`, then one record per issue only
when chosen, with a pause between requests and identifying itself as `gnometeca`. The database stores the
original compressed HTML, so improving the parser doesn't require re-fetching anything from the site.

## Tebeosfera

[Tebeosfera](https://www.tebeosfera.com/) also has no API or dump; its `robots.txt` allows its public sitemaps,
which is where the index comes from (~44,000 collections, ~490,000 issues, `tebeosfera.db`). Each record is
fetched only when an issue is chosen, with a 1.5 s pause, a compressed page and the `gnometeca`
identification.

## Grand Comics Database (GCD)

An official SQLite dump is imported (manual download from comics.org, free account) to build a local index of
Spanish-language editions (`gcd_es.db`, ~40 MB) with stories and credits. comics.org's own website sits behind
Cloudflare: automated requests can't reach its pages or its image CDN, which is why GCD record browsing happens
inside a real WebKit panel (like a browser), never by scraping.

As a last resort, if the opened record's number isn't in the local index when using "Use this record" (it's new, or
from a country that isn't imported), comics.org's **public API** (`/api/`, not behind Cloudflare) is queried: record,
series and publisher, three requests with a 2 s pause and the `gnometeca` identification. It gives the same
metadata as the local index but not the cover (its CDN is still blocked), and it doesn't replace text search: the API
can't search, only look up an issue or series by its id.

## ComicVine

Free public API, rate-limited per key. Used on demand ("Search on ComicVine" button or Enter), never
automatically.

## Wikipedia

Only when you click a character: a query to Spanish Wikipedia's official API. For each article the panel shows the
infobox data and picture, the introduction and the sections, with the link and its license (CC BY-SA 4.0). It opens
directly only if the article is clearly about that name; otherwise you pick one.

## Your Official Handbook and role-playing books

The app ships nothing from them and doesn't modify your files. Everything is read on your computer:

- **Handbook** (CBZ/CBR files you add): the index is built by reading with `tesseract` the name heading each data
  page. The table record is read from the page, which stays below so you can check it. In Spanish, sections, labels
  and common values come from a built-in glossary, with height and weight in metric units.
- **TSR's Gamer's Handbook of the Marvel Universe** (PDF): the index comes from each book's "Contents" pages (a few
  seconds per book; needs `poppler-utils` and `tesseract`). For each entry the seven abilities, Health, Karma, data
  and texts are read. Health and Karma sums are checked, with a warning when they don't add up; a misread digit is
  only fixed when the sum asks for the one matching the rank that was read, and it is marked. Unread values show as
  "?". Group entries that can't be split reliably show only their pages.

Reading is done by OCR and can be wrong: the pages are the reference and **Edit** lets you correct it. Corrections
are stored separately and override both what was read and what was translated. "Translate" sends, only when pressed, that
character's pending data and texts (not the pages) to Google or, if you choose it, to your model in a separate session.

What you add to a power is stored in `rpg.json` as structured data, apart from what was read from the book: levels,
damage with a **fixed English key** for its type (`Shooting`, `Energy`…), defenses by type with keys of their own, free
figures, picture, boosts and forms (with different data per form), with a **type** (Attack, Defense, Alteration or
Equipment) and **manifestations** with a name of their own as children, one level deep; every power, item and
manifestation carries a stable internal identifier and can carry an effect on another character. A vehicle is the
Equipment-type item that has at least two of Body, Control and Speed as children (or, in older data, as loose figures);
which power an item grants is no longer deduced, it only counts if you mark it. Data saved earlier is migrated with a
backup first, limited to `rpg.json` and `rpg-es.json`.  "Fill
from the text" runs on your computer, with no network or model, and so does rank highlighting in descriptions: in
Spanish, everyday words ("bueno", "normal") only count if the book's English names that rank or they sit next to
"rango", "intensidad" or "nivel".

**Google Images** is a WebKit window with an ephemeral session that you browse; the application neither reads nor
crawls its results and only downloads the picture you pick.

## AI assistant (Agent Client Protocol)

The app starts `opencode acp` and talks to it over JSON-RPC; there is no terminal and no other agent. Permissions,
tools and provider are decided by OpenCode's configuration: the app approves, rejects and filters nothing. The cover
isn't sent until the intended model is set. Before the task there is a greeting turn, with no image and with
permissions denied.

**Text layout** sends the numbered sentences and only numbers are accepted as an answer. To know whether you have run
**out of quota**, only the new lines of the OpenCode log written by the application's own processes are read.

## Embedded web panel (WebKitGTK)

The sources' websites can be seen in a real `WebKit.WebView` (records are shown in the native panel by default).
Relevant details:

- **User-Agent**: WebKit's default one (a non-existent "Safari Version/60.5", a known old bug in that library).
  Spoofing it as Chrome was tried, but that made Cloudflare block GCD's "I'm not a robot" check (a real WebKit
  claiming to be Chrome is more suspicious). It was reverted.
- **Cookies**: not persisted to disk. GCD needs `cf_clearance` (its Cloudflare anti-bot cookie) to avoid getting
  stuck on "One moment…"; Tebeosfera and Universo Marvel are browsed without cookies.
- **Content filtering**: on Tebeosfera and Universo Marvel, measurement and advertising are blocked (on Universo
  Marvel, Google AdSense and its consent notice); on GCD only Cloudflare Insights traffic measurement. Rules live in
  `ui/webfilter.py`.
- **Known limitation**: this WebKitGTK version doesn't support awaiting JavaScript Promises, and GCD's images
  can't be read via `fetch()` or `<canvas>` (blocked by Cloudflare/CORS), so "Use this record" on GCD doesn't
  compare covers (Universo Marvel and Tebeosfera do).

## Metadata format

`ComicInfo.xml`, compatible with Kavita, Komga and ComicTagger. Supports CBZ, RAR (v4 and v5, requiring the `rar`
program to write) and 7-Zip.

## Interface language

The interface is available in Spanish and English through `gettext`: Spanish is the source language of the texts and
English is read from the `po/en.po` catalog (compiled to `.mo` when building the package and in CI, and not
versioned). The language is chosen in **Settings** (System, Español or English; the choice is saved and the application restarts
keeping the open comic). With "System" it comes from the desktop or the `$LANGUAGE` variable; any other language
falls back to Spanish.

Data and keys are not translated: `ComicInfo.xml` fields, naming-pattern variables, source and store names, and
anything written into the user's files (so a comic ends up the same whatever the language). To add or fix a
translation, see the repository's `po/README.md`.

See also: [Troubleshooting](en-01-7-troubleshooting), [Glossary](en-01-8-glossary).
