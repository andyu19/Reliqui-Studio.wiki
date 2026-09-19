# Translating Your Game

Two different things share the word "language" here, and it helps to keep them apart:

- **The tool's interface** — the Studio itself, available in English, Spanish, German, French,
  Portuguese and Italian. Changed from the sidebar selector.
- **Your game's content** — every dialogue box, sign and event text in the project. That is what the
  **🌐 Translate** tab is for.

## How it works

1. Open **Search → 🌐 Translate** and press **Scan the whole project**. The tool reads the message
   boxes of every event on every map — well over a thousand lines in a mid-sized project — and lists
   each one with the event it came from.
2. The table shows the original text and an editable translation next to it. You type; there is no
   separate export/import round trip.
3. Use the search box to jump to a phrase, and work through the list at your own pace.

## Notes

- **Scope:** map dialogue only, for now. Common events and strings inside scripts (`_INTL` in Ruby)
  are not scanned yet — those are still edited in their own tabs.
- The BES base engine ships its own content (moves, items, system messages) in Spanish. The
  translator is for **your** project's content; base-engine strings live in the engine's own message
  files.
- Texts are matched to the event they came from, so a translated line lands back in the right map
  and the right command.
- As always, files are backed up before being written.

## A practical order

1. Finish the script of an area first. Translating dialogue that is still being rewritten wastes
   your time twice.
2. Then run the translator over that area's maps.
3. Re-run the scan after adding new events — the list picks up whatever is new.
