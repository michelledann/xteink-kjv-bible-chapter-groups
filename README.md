# KJV Bible with grouped chapter navigation — for Xteink / CrossInk readers

Most Bible epubs list every chapter in one long flat line in the chapter
menu. This one groups chapters into jump-to ranges instead (Genesis 1-10,
Genesis 11-20, and so on), which also happens to be what fixes a crash on
CrossInk and Crosspoint firmware (the firmware used on devices like the
Xteink X3/X4) when opening the chapter menu on a large book.

**Download:** grab `KJV_Bible_grouped10.epub` from the
[Releases](../../releases) page of this repo.

## The problem this fixes

If you build a normal Bible epub with one navigation entry per chapter, you
end up with roughly 1,200 total entries in the table of contents. On
CrossInk/Crosspoint firmware, opening the in-reader "chapters" menu on a
file with that many entries causes an immediate crash and reboot — the text
itself reads fine, but the chapter-selection screen cannot handle the load.
This appears to be a firmware limitation, not specific to any one file
format or nav structure (flat, nested, EPUB2, EPUB3 — all crash the same
way at a high enough entry count).

Through testing, a working file (389 entries) and multiple crashing files
(968+ entries) narrowed this down to total navigation entry count in a
single file, somewhere between 389 and 968.

## How this file is structured

Instead of one entry per chapter, chapters are grouped into ranges of 10.
Tapping a book in the chapter menu shows a short list like:

```
Genesis
  Genesis 1-10
  Genesis 11-20
  Genesis 21-30
  ...
```

Tapping a range jumps you straight to the first chapter in it, and you page
forward normally from there. This keeps the file to 221 total navigation
entries — comfortably under the crash threshold — while still letting you
jump to roughly where you want instead of paging through the whole book.

## Installation

1. Download `KJV_Bible_grouped10.epub` from this repo's
   [Releases](../../releases) page.
2. Add it to your Calibre library (or copy it directly to your device's
   book folder).
3. The 1611 King James title-page engraving is embedded as the cover, so
   Calibre should pick it up automatically — no need to generate one.
4. If you use Calibre, send/sync the file to your device as usual.
5. On first open, let the file finish indexing before using the chapter
   menu.

## Copyright

- The King James Bible text is public domain.
- The cover image is the original title-page engraving from the 1611
  first printing of the King James Bible — also public domain.
- Source text: Project Gutenberg (ebook #10).

## If you're adapting this fix for another large book

The same approach works for any oversized epub on this firmware: reduce
total navigation entries below roughly 300–350 by grouping items instead
of listing every one individually. Splitting into multiple smaller files
is the other option if you need every single entry to stay individually
tappable.
