# User Interface

## Main panel (identification)

- **Open…**, paste (Ctrl+V) or drag a CBR/CBZ/CB7 or a loose image. The file's first image is used as the cover.
- **Pages**: arrows under the cover (first, previous, next, last) to look at other pages, e.g. the back cover.
- **Zoom**: double-clicking the visible page opens a large window, navigable with the keyboard (← → Home End Esc)
  and with "Actual size".
- **ComicInfo.xml**: below the arrows, the metadata of the open file, updated live as you write or undo metadata.
- **Extract cover…**: saves the first page as an image next to the file.
- Title + issue number field, publisher/distributor and year to narrow the search.
- Candidate list, each with its source's color and icon (GCD in purple, Universo Marvel in red, Tebeosfera in
  orange, ComicVine in green) and, when the publisher is one of the known ones, its logo.

## Right panel (record)

Clicking a suggestion opens a panel on the right:

- **GCD**: the actual comics.org page inside a WebKit `WebView` (if `gir1.2-webkit-6.0` is installed; otherwise it
  opens in the browser). With an issue number it opens the issue; without one, the series' cover gallery.
- **Universo Marvel** and **Tebeosfera**: their series or issue page, also embedded.
- **ComicVine**: the app's own record view (no WebKit), with a large cover, title, publisher and date.

Navigating inside the GCD, Universo Marvel or Tebeosfera panel to another issue's page shows a **Use this record**
button, which makes it the chosen result; on GCD, if that number isn't in the local index, its public API is
queried (no cover). "Open in browser" is in the panel header. The panel adapts to screen
width (420 px minimum) and the window never grows past the screen size nor resizes while maximized.

## My Collection tab

Add folders, index them (recursively) and list series with the issues you have and the ones missing. Flags
isolated files that seem to belong to a different series.

## Settings tab

Light/dark/system theme, ComicVine key, GCD dump, Universo Marvel and Tebeosfera indexes, AI assistant command and
message, undo for renames/metadata/GCstar transfers, `.gcs` path, backups and restore, and the **About…** button
with each source's credits.

## Light, dark and system themes

Three buttons: "Light", "Dark" and "System". "Light" and "Dark" switch to the sibling GTK theme of whichever the
system has, keeping the accent color. "System" (the third button, with a desktop-appearance icon) stops pinning a
theme of its own and follows whichever light/dark mode the desktop has at any moment, like before choosing
"Light" or "Dark" for the first time. The chosen setting is remembered on restart ("Current theme: light/dark
(chosen/the system's)"), and switching it restarts the application (keeping the open comic, the fields' contents
and the active tab).

See also: [Usage Guide](en-01-5-usage-guide).
