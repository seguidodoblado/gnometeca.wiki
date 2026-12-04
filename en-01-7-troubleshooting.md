# Troubleshooting

## After installing a new version, a published fix "doesn't work"

Gnometeca is a **single-instance** application and doesn't restart itself when a new `.deb` is installed. If
the app was already open before installing, it keeps running the old code in memory until it's fully closed and
reopened. Before assuming there's a bug: **close the application completely and reopen it** after installing.

## The accent stays floating while typing (IBus)

With IBus 1.5.29 and GTK 4 the dead key was not committed and the accent stayed as pre-edit text in the text fields. Since 0.44.3, if the session uses `GTK_IM_MODULE=ibus`, the application uses GTK's built-in input method (`simple`), which composes dead keys correctly. Inside the application, IBus engines that compose characters (Japanese, Chinese, Korean…) do not work.

## GCD gets stuck on "One moment…" or won't pass the Cloudflare check

The panel needs the `cf_clearance` cookie to pass comics.org's Cloudflare anti-bot check. If the panel doesn't get
it (e.g. system-level third-party cookie blocking), the record won't load. This cookie only lives in memory while
the app is open.

## Universo Marvel shows the cookie consent notice on every record

This can happen to EU users; the site needs its own session cookie to remember that consent was already given.
It's a known, non-critical issue on the website's side (it can occasionally show more than once per session); it
doesn't affect identification or metadata.

## A publisher's logo doesn't show up, or the wrong one shows up

- Check the file is in `~/.local/share/gnometeca/logos` with the exact name shown in the tag's tooltip (for
  the 8 publishers with an automatic logo: Forum, Panini, Vértice, Planeta DeAgostini, ECC, Zinco, Norma,
  Bruguera).
- For other publishers, the filename must share every word with the publisher's name (in either direction); if
  the file doesn't show up, check for typos in the name (e.g. an extra dot before the extension).
- If you've just installed a new version and the change isn't reflected, check the first section above first.

## "Use this record" doesn't compare covers on GCD

This is a known, permanent limitation: comics.org's image CDN (`files1.comics.org`) sits behind Cloudflare and
blocks both `fetch()` and reading an already-loaded image via `<canvas>` (CORS). Universo Marvel and Tebeosfera do
compare covers because they don't have that protection.

## "Use this record" on GCD says "Could not query GCD's public API"

This happens when the record's number isn't in your local index and the fallback query to comics.org's public API
fails (no connection, service down, or a number the API doesn't have). Try again later; if the number is Spanish,
re-import the GCD dump in Settings to get it into the local index.

## GCD candidates don't compare covers

GCD's downloadable dump doesn't include images, only text and barcode data: this is a limitation of the dump
itself, not of the app. Only your collection's index, Universo Marvel, Tebeosfera and ComicVine compare images.

## The GCD index looks outdated after updating

If the app warns that the GCD index is outdated after an update, re-import the dump with **Import GCD dump…**.

## Writing metadata into RAR doesn't work

It requires the `rar` program (non-free software, not installed automatically). Without it, RAR can still be read
(with `unrar` or `7z`) but not written to.

## The assistant doesn't answer or can't find OpenCode

Press **Test** in Settings → Assistant. Check that the `opencode` command is installed and reachable by the app and
has a provider set up. Provider errors (for instance, from its web search) come from OpenCode and are solved in its
configuration.

## The assistant says there is no quota left

OpenCode's free models have a limit. Pick another model in Settings → Assistant or wait for it to reset.

## A Handbook character with two costumes shows as a single record

Books added before 1.4.0 keep the old index: remove the volume and add it again. Corrections made on the joint record
are not moved to the two new ones automatically.

## The "Role-playing game" tab doesn't show up, or adding a book fails

`poppler-utils` and `tesseract-ocr` are required. If a character doesn't open by itself, its name may have been read
with a typo: pick it from the list and it will be remembered. If you added a book with an earlier development
version, remove it and add it again to rebuild its index.

## A character page shows "?", asks for review or has wrong data

Reading is done by OCR. "?" is a value that couldn't be read, and a review warning means a sum doesn't add up.
Compare with the pages and use **Edit**.

## Other known limitations

- GCD credits and genres depend on what its contributors have annotated (not every issue has them). GCD synopses
  are almost always in English (only ~7% of stories have one).
- The cover-matching threshold is calibrated using synthetic covers; it may need adjusting with real ones.
- Barcode reading depends on `zbarimg` and on the barcode being legible in the image.
- ComicVine rate-limits requests per key; each identification uses a few.
- The My Collection series list assumes one folder equals one series: folders with several series mixed together
  won't compute gaps correctly.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
