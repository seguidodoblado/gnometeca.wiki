# Usage Guide

## Identifying a comic

1. **Open, paste or drag** a CBR/CBZ/CB7 or a cover image.
2. Type the **title** (and, if you know them, the issue number, publisher/distributor and year) to narrow it
   down.
3. The candidate list appears as you type (your collection, Tebeosfera, Universo Marvel, GCD); press **Search on
   ComicVine** (or Enter) to add its results.
4. Click a suggestion to open its record in the right panel and compare it with your comic.
5. In a collection, pick the issue and press **Use this record**: it is marked as "✓ Record in use".

## Writing metadata

The commands in this section and the next two are in the **Catalog** menu.

- **File metadata…**: writes the `ComicInfo.xml` of the open comic, pre-filled from what the file already has,
  the GCD series, the chosen Universo Marvel/Tebeosfera record and the folder name. Whatever the file already has
  is never overwritten.
- **Folder metadata…**: the same, for every file in a folder (without per-issue data like the month or edition
  credits).
- The window is organized in tabs; fields about to be written are marked as new or changed.
- **Delete data** (trash icon next to the ComicInfo.xml label, only if the file has one): removes it entirely, after
  confirmation. It's just another metadata write: logged and undoable the same way
  from Settings.
- Every write is verified on a copy before replacing the original, and can be undone in batches from **Settings**.

## Normalizing names

- **Normalize name…**: renames the open comic following the configurable pattern (`{name}`, `{volume}`, `{flag}`,
  `{edition}`, `{imprint}`, `{publisher}`, `{number}`), with values proposed from the chosen
  suggestion.
- **Normalize folder…**: pick a GCD series first, press the button and choose the folder; it proposes the folder
  name and renames the files inside using the number they already carry (never inventing missing ones). Full
  preview before applying, all-or-nothing.
- **Collection metadata…**: from an already chosen record (Universo Marvel, Tebeosfera or ComicVine), finds the other
  numbers of the series and matches the rest of the files in the folder to them by the number in their name,
  comparing covers. You review the pairs in a grid, untick any that are wrong and write the metadata of the whole
  batch at once; those that cannot be matched on their own are resolved by hand in a separate assistant, with
  **Skip** to leave them out.
- **Delete folder metadata**: removes the whole `ComicInfo.xml` from every comic in a folder, to start from scratch.
  It is a single batch that **Undo** in Settings reverts.
- File names no longer carry the content years: the pattern uses only the edition year (`{edition}`).
- Every rename is logged and can be undone from **Settings**.

## Organizing the collection

In the **Collection** tab, add folders and index them (recursively; on later runs only new or modified files
are processed). The **List** / **Map** or **Shelf** switch changes the view: the list of series with the issues
you have and the ones missing (needs "Total issues" in the metadata to know how many are missing at the end), or
the visual shelf.

## Browsing the visual shelf

1. In **Collection**, click **Map** (or **Shelf**, if you already went down a level before).
2. On the map, pick a zone (Type and, if it applies, Franchise or Country); without the map package, a notice
   tells you what to install. Drill down through Category to a series.
3. Clicking a cover identifies it; double-clicking opens it in the reader.
4. The zoom buttons resize the covers without re-reading anything; the tag icon shows or hides the name or number
   under each one.
5. Inside a series, turn on **Catalog** to get metadata, rename and **read** buttons under each cover, and the
   same commands for the whole folder in the header.

## Reading a comic

1. Open it with **Zoom** (double-click the page), from the shelf (double-click a cover, or the **Read** button in
   Catalog mode), or from "Enlarge the page" on a character record.
2. Navigate with ← →, the toolbar buttons, or Home/End; Esc or F11 close it or toggle fullscreen.
3. Pick an **image fit** (page, width, height or actual size) and, to compare a detail, turn on the **magnifier**.
4. For a manga comic, turn on **double page** and 漫画 mode (right to left); to read it all in one go, switch to
   **continuous scroll**.
5. The thumbnails (toolbar button) jump straight to any page.

## Search elsewhere

The button has two tabs and a shared checkbox to add publisher and year:

- **Information**: grouped shortcuts (General, Marvel, DC); **All** opens every one at once, each in its own browser
  tab.
- **Buy**: searches for the issue across stores and second-hand sites; **All** does the same across every store. No
  affiliate links: it's your own browser loading the search.

## Looking up characters

1. Click a name in a record, or **Characters** to search by typing.
2. Switch sources with the bar icons. Handbook and Role-playing game only open by themselves when the name matches;
   otherwise you pick the entry and it is remembered.
3. With the app in Spanish you can press **Translate** ("文A", with Google or your assistant) and switch back with the
   flags.
4. Compare with the pages and fix what's needed with **Edit**: in the Handbook, both on the original (🇺🇸) and on the
   translation (🇪🇸), where you can also set the **name in Spanish**; in role-playing records the button opens the entry
   in the workshop. **Reset** leaves it as it was read.
5. In the workshop, press **+** under a power to add figures, defenses, a picture, a boost or a
   **manifestation** (whatever has a name of its own), and tick the aspects it has. For a vehicle, **+ Vehicle**.
6. To see what changes between two forms, pick **Form** and **Compare with**.
7. If the translation leaves the name in English, use **Replace everywhere** in the Handbook editor or in the workshop row.
8. When you open **Characters**, what you typed in "Identify" shows as a suggestion.

## AI assistant

For comics no source recognizes, **Ask Uatu** opens the conversation panel with your OpenCode and sends it the
message (editable in Settings) and the cover; it can search the web if your configuration allows it. In Settings you
can give it another name, an image as icon, a personality, a greeting and a panel background, and save it all as a
**template**. "Import" takes a "…_personalidad.txt", its "…_avatar" or both.

The arrow next to it offers **asking in Claude** or **in ChatGPT** if you have their desktop apps: a chat opens with
the message written and the cover is copied for you to paste. The app doesn't paste, send or read anything.

## Text commands

```bash
gnometeca --help
gnometeca --version
gnometeca buscar "title" [number]
```

See also: [User Interface](en-01-2-user-interface), [Troubleshooting](en-01-7-troubleshooting).
