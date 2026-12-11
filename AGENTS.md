# librarians-desk

## What this is

The librarian's desk for a Souvenance Box (`.mem`, or a crate `.zip`): an intake report, a catalogue record and a
reader's link (Souvenance `Design/Librarians.md`, piece 4). Plain JavaScript, no framework, no dependencies, no build
step, no `package.json`.

The files are copies of `../box_cli/box_cli/viewer/`: `index.html` is `desk.html` there, and `model.js`, `record.js`,
`desk.js` and `desk.css` are byte-identical. A change has to land in box_cli too, or the other way round:
`for f in model.js record.js desk.js desk.css; do cmp ../box_cli/box_cli/viewer/$f $f; done; cmp ../box_cli/box_cli/viewer/desk.html index.html`
shows drift. The website has a copy too (`../Website/souvenance/viewer/`).

## Commands

- Run: open `index.html` in a browser (works from `file://`) and drop a `.mem` on it. Boxes to try: `../box-fixtures/mem/`, `../box-examples/`.
- Tests: none here. `record.js` is tested in box_cli: `cd ../box_cli && node --test tests/viewer.test.js` holds it to
  `../box-fixtures/expected/<name>.datacite.xml`, `.oai_dc.xml`, `.lom.xml`, `.inveniordm.json` and to `record.py`.

## Architecture

Three scripts, loaded in order by plain `<script>` tags, each an IIFE:

- `model.js` → `window.SouvModel`: the zip reader and the Box model, shared with the viewer.
- `record.js` → `window.SouvRecord`: the record (`fields`, `datacite`, `dublinCore`, `lom`, `inveniordm`), pure, the
  port of box_cli's `record.py`. What the Box does not say is an empty field, never a guess.
- `desk.js`: all DOM. What the librarian fills in goes into a copy of `memory.json` for the record, never into the Box.

## Rules

- A Box is data: build the page from text nodes and attributes only, never `innerHTML` with Box text.
- Nothing leaves the page: the Content-Security-Policy has `connect-src 'none'`.
- Never invent a field of the Box format; `../box-fixtures/Format.md` is the spec.
