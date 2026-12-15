# User Interface

## Main panel (identification)

- **Open…**, paste (Ctrl+V) or drag a CBR/CBZ/CB7 or a loose image. The file's first image is used as the cover.
- **Pages**: under the cover, a discreet line to go to the previous or next page (e.g. the back cover).
- **Zoom**: double-clicking the visible page opens the comic reader (see "Comic reader" below). For a loose image
  with no pages, a simple window opens instead, navigable with the keyboard (← → Home End Esc) and with "Actual
  size".
- **ComicInfo.xml**: a table-like record, with summary and notes in their own tab. The trash icon ("Delete data")
  asks for confirmation.
- Title + issue number field; publisher and year unfold with **Filters**. **Clear** is in the top bar.
- **Catalog** gathers normalizing and writing metadata. **Search elsewhere** gathers other
  websites and stores, in the "Information" and "Buy" tabs. **Characters** opens the character search.
- Two-line candidate list, each with its source's color and icon (GCD in purple, Universo Marvel in red, Tebeosfera
  in orange, ComicVine in green) and, when the publisher is one of the known ones, its logo.

## Right panel (record)

Clicking a suggestion opens a panel on the right:

- **Universo Marvel**, **Tebeosfera** and **GCD**: a native panel. For a collection, its issues; for an issue, its
  record in tables, with cover and data (on GCD, a button shows the cover on comics.org). You can go back to the
  collection and move to the previous or next issue. On Universo Marvel, US originals are grouped by series.
- **ComicVine**: the app's own record view, with a large cover, title, publisher, date and, when identifying an issue, credits,
  characters, teams, locations and story arc. With no number, or if it does not match, the series index is offered:
  picking one previews it and **Use this record** confirms it.
- **"✓ Record in use"**: marks the record "Catalog" will use; **Complete metadata…** opens the metadata window from
  it, so you can fill it in by switching between sources. Nothing is written without confirmation.
- **Collection**: "Your series" (a grid with the issues you have, the missing and the repeated ones, as of the
  last indexing) and "This file" (format, pages, size, fields missing from `ComicInfo.xml`), with buttons to open the folder or that comic.

**Open in browser** is an icon in the header and shows the source's website. If reading a record fails, you can retry
or see the website in the panel (needs `gir1.2-webkit-6.0`). Browsing the website in the panel to another issue
shows **Use this record**; on GCD, if that number isn't in the local index, its public API is queried (no cover).
The panel adapts to screen width (420 px minimum) and the window never grows past the screen size nor resizes while
maximized. The dividers of the cover column and of the panel can be dragged to widen them at the expense of the
centre (which keeps a minimum width); the width you leave is remembered per kind of panel. A button in the header
makes the panel **take the centre too**, leaving the cover column: handy to work with a character or the assistant.

## Character pages

Character names in records are clickable. The page has an icon bar to go back and to switch between available
sources:

- **Universo Marvel** and **Wikipedia**: name, picture, data table and sections.
- **Official Handbook** (yours): the character plate, the data pages and, below, the record in tables; flags to
  switch between translation and original, and **Edit**.
- **Role-playing game** (your TSR books): the pages on top, then a star chart of the seven abilities, tables with
  rank names (colour-coded by rank), the Health and Karma check and the text sections. If the character has several
  forms, a picker switches between them and you can compare them. At the top, your picture and the thumbnail of the
  pages, which opens all of them in a large window (wheel to move, Shift + wheel to zoom); The picture can only be viewed and enlarged: it is changed,
  extracted, retouched or removed in the workshop, reached with **edit in the workshop**. A known record shows at once; only the first time does the
  PDF have to be read.
  A record always opens with only "Abilities" and the summary unfolded. The sums sentence is green when they match and in the warning colour when they do not. The ⓘ
  button at the chart's corner opens a window with how Health and Karma are calculated and the scale of values: the 18
  levels (from Null to Beyond), with their colour, code and English word.
- **ComicVine**: the ComicVine character, in sections, with its history, the biography pictures in place and **Comics**, a gallery of the covers of the issues they appear in (50 at a time); translated with Google (or your assistant, if you choose it in Settings) only when you
  ask, and the original is always one click away.

**Edit** (a round button beside the flags, next to the «文A» translate one) appears in the Handbook records, with the original (🇺🇸) and with the translation (🇪🇸):
with the original you correct what was read from the book, and only what changes
is stored; with the translation you correct the Spanish and set the **name in Spanish**, shown on top with the
book's name below. The automatic translation starts from the already corrected English and your Spanish
corrections are not lost. "Remove my corrections" acts separately on each language. Role-playing records no longer have an inline editor: the
round edit button opens that same entry in the workshop, which is the only place where it is corrected.

The source bar is centred: the web sources first (Universo Marvel, Wikipedia, ComicVine) and, after a line, your books
(Handbook and role-playing game).

**Layout and versions** (Handbook and role-playing): the record adapts to the panel's width. When wide, the picture and
selectors sit in one column and the data in two; in the Handbook each section always goes to the same column, with
"Powers and abilities" at the top right and the Bibliography folded. If the character appears in several books, the
"Version" row switches between them. Handbook levels are drawn as ladders, and when editing you pick them by clicking a
rung.

**Role-playing record**: below the abilities, the **power summary** (powers with level, damage and range; defenses by
type; equipment; vehicles) and then the sections: Powers (folded), personal data, Talents, Contacts, Roleplaying and
History. Clicking a name in the summary takes you to it. Each power or item is
**one Power with its aspects** (Attack, Defense and Alteration, several at once if needed, plus the equipment
mark) and carries a **level, material strength, damage and its type, range, ammunition, protections and resistances,
figures of its own, a picture and boosts**, and the form it belongs to. Vehicles have a nature of their own, with Body,
Control, Speed and Protection. Whatever has a name of its own is a **manifestation**: a child of the power, one level
deep, that folds and unfolds; a chip with their number folds and unfolds those of the power, and "Fold all" / "Unfold
all" acts on the whole section. A power can also carry an **Effect** on another character. Powers that change between
forms are marked. Clicking a ranked band unfolds the game's **three scales** (ordinary, divine and cosmic) below it,
showing where the value falls. Under the 🇺🇸 flag the
record is shown in English, labels included; controls and forms stay in the application's language.

**Forms, ranks and texts**: with "Compare with", the abilities and the summary show below each value the other form's
one and the column shifts (CS) it gains (green) or loses (red). In power descriptions every rank is bold and in its
colour (in Spanish, Shift and Class read "Divino" and "Cósmico"). The character picture always takes the same frame,
and item and power pictures the same square. When editing a Handbook or Manual record, **"Replace everywhere"**
swaps one word for another; the workshop has the same row per character, acting on everything written, in both
languages, and on what is already added. "When it applies", the names of your own figures and Handbook variants can have an English
version, shown under the 🇺🇸 flag.

**Long texts**: they are laid out by themselves when the text marks it (dashed lists, “;”-separated relations,
“Name (P):” headings). For unmarked prose, the **Lay out with the assistant** icon, next to the pencil, proposes a split
that you choose whether to keep. The words never change.

**Range, ammunition and boosts**: range and ammunition are chosen as an amount and a unit. Whatever has a name and a
rank inside an item is also listed among the powers. A boost can be **on by default**; its switches are also at the top
of the abilities.

**Marks on records**: a character missing from your books can be marked as having **no record**; in the Handbook, while
editing, a rank can be **only possible** and durability can **regenerate ↻**. ComicVine powers are grouped by family. In
the workshop, each book in the list folds and the list scrolls to the open record.

**Entry workshop** (Settings → "Entry workshop…", or "Edit in the workshop" on an entry): lists every TSR entry with
filters and status marks, with the pages beside it and one panel per character and form. Abilities and resources (with sliders and a
live chart), health and karma (calculated by themselves from the abilities unless you type an exception),
popularity (a number that goes up and down, negative for villains), data and texts are corrected by hand, English and Spanish side by side, and a picture is attached to each form. Every character has its **name in Spanish** (the same one set with «Edit» on
the record), the list shows it and the search finds it in either language, ignoring accents. The window can be
maximised. "Translate what is missing" uses Google (or your assistant); "Review all" goes through them in parallel. What you save is
inserted into the official `rpg.json` (no second file), and can be exported to a ZIP and imported (without the Spanish
names, which are stored with the translations).

In the workshop, each text block moves up or down within its section, and whatever you added to a power follows it.
A block's **"Details"** button opens its aspects, data, boosts, picture, form and equipment mark in a window that can be
maximised; "Same in all the character's Forms" switches between a single value and one per form. The added items can be
reordered there too. Blocks fold, are copied to another character with **Copy to**, and the form tabs can be reordered.

When the workshop opens with data from earlier versions you are offered **"Unify"**: it merges the powers that the book
spreads over several entries of one block and gives their aspects to the powers and items of your records, with a backup first
and a summary of what changes; afterwards it is worth reviewing the proposed aspects. Every power, item and named addition
also carries an internal identifier that is not shown and does not change when you rename, translate or move it.

**Extracting, cropping and retouching pictures**: drag a rectangle over the figure on the PDF pages, or open a
picture of your own. "Remove the background" erases the paper touching the edge and keeps the inside of the figure;
what was already transparent is respected. "Retouch by hand" opens the crop with zoom and a brush to erase or
restore, with a "White only" option and undo (Ctrl+Z). Your file is not touched: the result is saved as a new WebP
picture.

**Characters** opens a search that looks, offline, in the saved Universo Marvel character index, your Handbook and
your role-playing books, with icons showing where each one is. It works with no comic open.

## Assistant panel

The conversation with OpenCode, inside the window, which **greets you in character** before it starts searching: formatted reply as it arrives, tools it uses, permissions it asks
for, **Stop**, follow-up questions and a model picker. You can go back to the record without closing the
conversation.

## Collection tab

Add folders, index them (recursively) and it flags isolated files that seem to belong to a different series. A
switch ("List" / "Map" or "Shelf") toggles between two views of the same data:

- **List**: the series with the issues you have and the ones missing, as text rows.
- **Visual shelf**: browse the collection by covers, in levels — Type (American, European, Japanese…) → Franchise
  (American) or Country (European) → Category → Series → issues. Everything comes from whatever tags the metadata
  already has (the `ComicInfo.xml` `Tags`); a comic with no Type set goes straight to "Unplaced". The Type level
  first shows as a real OpenStreetMap map (needs `gir1.2-shumate-1.0`; without it, it just tells you to install it),
  with one zone per franchise or country; going down a level switches to a grid of covers ("Shelf"). Each card shows
  its logo (yours, or a symbolic fallback) and a missing issue is marked with a dashed border and its number where
  the cover would be.
- In series and issues: **zoom** buttons (four sizes, without re-reading anything: it only rescales the cover
  already cached; Shift + mouse wheel does the same) and an icon to show or hide the name/number under each cover
  (remembered separately per level). Inside a series, the **Catalog** switch adds round buttons under each cover to
  edit metadata, normalise the name and **read** that comic, plus, in the header, normalising or writing metadata
  for the whole series folder at once.
- Clicking a cover identifies it (same as in the main panel); double-clicking opens the reader.

## Comic reader

Opens from **Zoom** (double-clicking a page), from the shelf, or with **Read** in Catalog mode: a separate,
maximisable window with its own page carousel (← → or the toolbar arrows move forward or back; Home, End and Esc
also work). It remembers, per file, which page you were on.

- **Thumbnails**: a button unfolds them on the side to jump straight to a page.
- **Image fit**: four icon-only buttons — fit to page, to width, to height, or actual size; in the last three, if
  the page doesn't fit whole, scrollbars appear and the up/down arrow keys (or the wheel) move through it like any
  scrollable window.
- **Magnifier**: a button turns it on (hiding the normal cursor); while on, it follows the pointer over the page,
  showing that area magnified inside a circle, in any fit mode.
- **Double page** and **manga mode** (right-to-left reading, button labelled 漫画): change how pages are paired and
  the direction the forward/back buttons and keys move.
- **Fullscreen** (F11): hides the toolbar.
- A button switches to **continuous scroll** (every page stacked, like a webtoon site), keeping the chosen image
  fit.

## Settings tab

A sidebar with five sections: **General** (theme and language), **Data sources** (ComicVine, GCD, Universo
Marvel and Tebeosfera indexes, your Handbook, your role-playing books and Wikipedia), **Assistant** (name, icon,
personality, greeting, panel background and its opacity, **templates** you can save and import, message, models and the
**Test** button), **Backups** (undo, the clean-up of unused pictures and their conversion to WebP) and **Credits** (with
"About…"). The full explanation of each box is behind its ⓘ button.

## Light, dark and system themes

Three buttons: "Light", "Dark" and "System". "Light" and "Dark" switch to the sibling GTK theme of whichever the
system has, keeping the accent color. "System" (the third button, with a desktop-appearance icon) stops pinning a
theme of its own and follows whichever light/dark mode the desktop has at any moment, like before choosing
"Light" or "Dark" for the first time. The chosen setting is remembered on restart ("Current theme: light/dark
(chosen/the system's)"), and switching it restarts the application (keeping the open comic, the fields' contents
and the active tab).

See also: [Usage Guide](en-01-5-usage-guide).
