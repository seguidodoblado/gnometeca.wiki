# Usage Guide

## Identifying a comic

1. **Open, paste or drag** a CBR/CBZ/CB7 or a cover image.
2. Type the **title** (and, if you know them, the issue number, publisher/distributor and year) to narrow it
   down.
3. The candidate list appears as you type (your collection, Tebeosfera, Universo Marvel, GCD); press **Search on
   ComicVine** (or Enter) to add its results.
4. Click a suggestion to open its record in the right panel and confirm it's the right issue (by cover similarity
   when applicable).
5. If, while browsing inside the panel (GCD, Universo Marvel or Tebeosfera), you reach the actual record you were
   looking for, use **Use this record** to make it the chosen result.

## Writing metadata

- **File metadata…**: writes the `ComicInfo.xml` of the open comic, pre-filled from what the file already has,
  the GCD series, the chosen Universo Marvel/Tebeosfera record and the folder name. Whatever the file already has
  is never overwritten.
- **Folder metadata…**: the same, for every file in a folder (without per-issue data like the month or edition
  credits).
- **Delete data** (red button next to the ComicInfo.xml label): removes the entire `ComicInfo.xml` from the open
  file, only enabled if it already has one. It's just another metadata write: logged and undoable the same way
  from Settings.
- Every write is verified on a copy before replacing the original, and can be undone in batches from **Settings**.

## Normalizing names

- **Normalize name…**: renames the open comic following the configurable pattern (`{name}`, `{volume}`, `{flag}`,
  `{content}`, `{edition}`, `{imprint}`, `{publisher}`, `{number}`), with values proposed from the chosen
  suggestion.
- **Normalize folder…**: pick a GCD series first, press the button and choose the folder; it proposes the folder
  name and renames the files inside using the number they already carry (never inventing missing ones). Full
  preview before applying, all-or-nothing.
- Every rename is logged and can be undone from **Settings**.

## Organizing the collection

In the **My Collection** tab, add folders and index them (recursively; on later runs only new or modified files
are processed). Below it, the list of series with the issues you have and the ones missing (needs "Total issues"
in the metadata to know how many are missing at the end).

## Transferring to GCstar

**Transfer to GCstar…** adds the open comic to an existing `.gcs` collection without touching the rest of the
file: name, series, issue number, credits, publisher/imprint, date, synopsis, notes as a comment, "Color"/"B&W",
website, ISBN, page count and file path, plus cost and ISBN from the chosen Universo Marvel or Tebeosfera record.
It also copies the front and back cover if the comic is under a folder configured in My Collection. It refuses to
write if it detects GCstar is open, and can be undone in batches.

## Searching other sites and shopping

- **Search other sites**: grouped shortcuts (General, Marvel, DC); **All** opens every one at once, each in its
  own browser tab.
- **Buy**: searches for the issue across stores and second-hand sites; **All** does the same across every store.
  No affiliate links: it's your own browser loading the search.

## AI assistant

For comics no source recognizes, **Ask AI** opens an embedded terminal with your own AI CLI (Claude Code by
default, configurable) and a message asking it to identify the cover; it can search the web and query the local
index. Requires `gir1.2-vte-3.91`; the first time, you need to manually trust the working folder.

## Text commands

```bash
comic-identify --help
comic-identify --version
comic-identify buscar "title" [number]
```

See also: [User Interface](en-01-2-user-interface), [Troubleshooting](en-01-7-troubleshooting).
