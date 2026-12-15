# Installation & Setup

## DEB package (recommended)

Download the `.deb` from the [latest release](https://github.com/seguidodoblado/gnometeca/releases) and
install it:

```bash
sudo apt install ./gnometeca_<version>-1_all.deb
```

If you had the application installed under its previous name, the new package replaces it: `apt` removes the old one (`Replaces`/`Conflicts`) and the first time you start Gnometeca your data moves on its own to the new folder.

`apt` installs by default:

- `unrar` or `p7zip-full` — reading RAR and 7-Zip.
- `gir1.2-webkit-6.0` — seeing the sources' websites in the panel.
- `tesseract-ocr` — reading your Official Handbook and role-playing books.
- `poppler-utils` — opening the role-playing books (PDF).
- `gir1.2-shumate-1.0` — seeing the Type map in the visual shelf (without it, it just tells you to install it).
- (suggested) `rar` — writing metadata into RAR archives (non-free software, not installed automatically).

The application is placed in `/usr/share/gnometeca`, with the `gnometeca` command and a manual page in
English and Spanish (`man gnometeca`); see [File Structure](en-01-6-file-structure) for the details. If you are
upgrading from an earlier version, **close the application first** (on other desktops too): an open instance keeps
running the old version, and new launches only signal it instead of opening another window.

## Development environment

System dependencies (Debian/Ubuntu/Mint):

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gir1.2-adw-1 python3-pil python3-numpy zbar-tools unrar p7zip-full gir1.2-webkit-6.0 python3-gi-cairo python3-cairo tesseract-ocr poppler-utils gir1.2-shumate-1.0
```

Virtual environment and install:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e '.[dev]'
gnometeca [cover.jpg | comic.cbz]
```

## Identification sources by title

At least one of these two is needed (or both) in the **Settings** tab; identifying by cover against your own
collection needs neither:

- **GCD** (recommended for Spanish-language editions): download the SQLite dump from
  <https://www.comics.org/download/> (free account, ~1.8 GB compressed, ~6.7 GB uncompressed) and import it with
  **Import GCD dump…**. Builds a ~40 MB index in `gcd_es.db`; the dump isn't needed afterward. If you're updating
  from an older version of Gnometeca, re-import it if the app warns that the index is outdated.
- **ComicVine**: free key at <https://comicvine.gamespot.com/api/>, stored in
  `~/.config/gnometeca/config.json` (permissions 600).

## Optional indexes (Universo Marvel and Tebeosfera)

In **Settings**:

- "Download the Universo Marvel index" — 31 spaced-out requests, nearly a minute.
- "Download the Tebeosfera index" — ~13 requests, ~20 seconds, ~13 MB.

Neither is required: identification still works with GCD, ComicVine and your own collection without them.

## AI assistant (optional)

It needs [OpenCode](https://opencode.ai) installed, with the `opencode` command available, and a model provider set
up in it. In **Settings → Assistant**, **Test** checks that it answers and how many models it offers, without sending
any message. The package doesn't install it.

The **model used to identify** is chosen there or in the assistant panel; it applies to both.

## Your character books (optional)

In **Settings → Data sources**, add your *Official Handbook* volumes and your TSR Marvel role-playing PDFs. The app
builds a local index of each one; the files are neither copied nor modified.

## Building the DEB package from source

```bash
./build-deb.sh
sudo apt install ../gnometeca_<version>-1_all.deb
```

## Checks (for contributing)

```bash
sh i18n-compile.sh   # compiles the translations (the language tests need them)
pytest
ruff check .
```

`pytest` includes the interface tests. They run in a separate, isolated process: no network, a virtual X server, a D-Bus
bus without service activation (no keyring or portals), an environment built from scratch and a temporary `HOME`, so they
don't open windows on your desktop or touch your data. They need PyGObject with GTK 4, `xvfb-run`, `dbus-run-session`
and `unshare` (packages `xvfb`, `xauth`, `dbus-daemon` and `util-linux`) and permission to create unprivileged user
namespaces; if anything is missing, they are skipped. On Ubuntu 24.04, AppArmor restricts it
(`sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`). To run only these, use `pytest tests/test_gui.py`;
with `GNOMETECA_REQUIRE_GUI=1`, a missing requirement is a failure instead of a skip. They take several minutes. They
cover, among other things, opening a comic, metadata, settings, backup, indexing and "About", but
not the appearance or mouse and keyboard input.

GitHub CI compiles the translations, runs `ruff` and `pytest`, runs the interface tests in a separate job (with the system
Python, which is the one that sees PyGObject) and builds the `.deb` and runs lintian on it, which fails on errors. To repeat it
locally: `./build-deb.sh && lintian ../gnometeca_<version>_all.deb`.

When a `vX.Y.Z` tag is pushed, the CD workflow runs CI on that same commit (tests, interface, ruff, `.deb` build and lintian). If it
passes, it checks that the tag matches `debian/changelog` and creates the release as a draft with that same `.deb`
(it doesn't build it again), the notes and its SHA-256, for you to review and publish from GitHub. If anything fails,
no draft is created.

See also: [Usage Guide](en-01-5-usage-guide), [File Structure](en-01-6-file-structure).
