# Product Description

## What it is

Comic Identify is a Linux desktop application (GTK 4 + PyGObject) that identifies and catalogs digital comics
(CBR, CBZ, CB7). It's meant for personal use: no server, no accounts, and all data lives on the user's own
machine.

## Target audience

Anyone with a collection of digitized comics (scanned or legally downloaded) who wants to:

- Know what each file actually is when the filename doesn't make it clear.
- Write correct `ComicInfo.xml` metadata for readers like Kavita, Komga or ComicTagger.
- Keep a [GCstar](https://www.gcstar.org/) collection organized.
- Find gaps in their collections (missing issues).
- Look up who the characters in a comic are, in their own handbooks too.

## Problem it solves

Identifying a comic by hand is slow: it means searching several websites, comparing covers and filling in fields
manually. Comic Identify automates that by combining:

- **Local indexes** (your own collection, Grand Comics Database, Universo Marvel, Tebeosfera) for instant
  searches, offline and with no limits.
- **Visual cover comparison** (perceptual hashing) to pin down the exact issue, even without knowing its number.
- **ComicVine**, for American editions and as a fallback.

From there, it writes the metadata, normalizes file and folder names, and transfers the result to GCstar, all with
undo support.

## What it does NOT do

- It includes no book or any of its content: the *Official Handbook* and role-playing manuals are the user's own.
- It doesn't read the comic or replace a reader app (Komga, Kavita, etc.).
- It doesn't use OCR on the cover: that was dropped because it doesn't read comic logos well.
- It doesn't mass-scrape third-party websites: Universo Marvel and Tebeosfera are fetched page by page, only when
  the user picks a result, with pauses between requests.
- It doesn't handle payments or affiliate links on the shopping websites it opens.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
