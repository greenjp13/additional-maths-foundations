# Additional Maths Foundations

Static revision-hub project for Additional Maths Foundations, following the same plain-HTML approach as the Year 11 Mock revision site.

**Status:** Initial scaffold — curriculum structure and page content still to be defined.

## Planned structure

- `index.html` — project dashboard and entry point
- Topic pages — revision notes, worked examples, and practice questions
- Practice papers — timed papers with mark schemes and browser-saved progress

## Development notes

- No build step: pages are plain HTML/CSS/JS.
- Keep student progress in browser `localStorage` with JSON export/import; do not send it to a server.
- Unpublished source material belongs in `_maintenance/`; GitHub Pages ignores folders beginning with `_`.
