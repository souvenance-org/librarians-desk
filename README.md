# Librarian's desk

Drop a [Souvenance](https://sunshine-it.eu/souvenance/) Box (`.mem`, or the `.zip` of its RO-Crate) on the page and in
a minute you have:

- **a report**: whether it opens, who made it (ORCID iD and institution as links to check), its license, how many
  things cite a source, pictures without a maker, whether it holds people, and the web addresses it points to;
- **a catalogue record** in DataCite XML, the draft InvenioRDM (Zenodo) takes, IEEE LOM or Dublin Core, each field
  saying which part of the Box it came from, with what the Box does not say to fill in on the page;
- **a link for your readers** that opens the Box in the [viewer](https://github.com/souvenance-org/box-viewer), and a
  citation once the DOI is known.
Cite as: Bas Meijer, *librarians-desk*, Zenodo, [doi:10.5281/zenodo.25503488](https://doi.org/10.5281/zenodo.25503488) (all versions).

The Box is read in the page and sent nowhere. Plain JavaScript: no framework, no dependencies, no build step. Open
`index.html` from a folder (`file://` works) or from any web server; it runs at
<https://sunshine-it.eu/souvenance/viewer/desk.html>. Guides per repository: <https://sunshine-it.eu/souvenance/librarians.html>.
Boxes to try: [box-examples](https://github.com/souvenance-org/box-examples).

The same record comes from the command line: `box-cli record box.mem --as datacite` (or `dc`, `lom`, `inveniordm`),
from [box_cli](https://github.com/souvenance-org/box_cli). `record.js` is a port of its `record.py` and gives the same
bytes; the files here are copies of `box_cli/viewer/` (`index.html` is its `desk.html`), and a change has to land
there too.

MIT License.
