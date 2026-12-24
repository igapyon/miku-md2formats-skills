# Upstream Runtime Artifacts

These are the self-contained Node.js and Java CLI artifacts bundled by this
skill.
`miku-md2html` is the upstream HTML tool and its repository is the source for
the HTML behavior. The DOCX, XLSX, and PPTX CLIs are separate upstream
products; this Agent Skill routes to them and does not merge their converter
implementations into a new `miku-md2formats` CLI. The four updated CLI hashes were checked against GitHub Releases metadata and the bundled files on 2026-12-25. Other runtime pins retain their previous verification dates.

| Tool | Repository | Release / source commit | Artifact source | SHA-256 |
| --- | --- | --- | --- | --- |
| `miku-md2html` | <https://github.com/igapyon/miku-md2html> | `v0.7.4` / `17564b3277a744210f5e9496b7eb36bf629feef8` | [miku-md2html-0.7.4.mjs](https://github.com/igapyon/miku-md2html/releases/download/v0.7.4/miku-md2html-0.7.4.mjs) | `e7eb14353521bbcb5396c37893ea6d167e0572535ee0aaeb169de67206ebf5bf` |
| `miku-md2html-java` | <https://github.com/igapyon/miku-md2html-java> | `v0.7.4` / `37cbe0049590821d04a886b2f8474ea54970700c` | [miku-md2html-java-0.7.4.jar](https://github.com/igapyon/miku-md2html-java/releases/download/v0.7.4/miku-md2html-java-0.7.4.jar) | `496e236b9be7d79166576b8151f4903869d518fbb32400b9df307a99a74b66b1` |
| `miku-md2docx` | <https://github.com/igapyon/miku-md2docx> | `v1.1.0` / `a25d302c742e6950183d60e0cda88f97bc65a265` | [miku-md2docx-1.1.0.mjs](https://github.com/igapyon/miku-md2docx/releases/download/v1.1.0/miku-md2docx-1.1.0.mjs) | `fc9557b737f8d156b08d28d989ce0c9608965fb7e8c7ae92d6c44205890b5fee` |
| `miku-md2docx-java` | <https://github.com/igapyon/miku-md2docx-java> | `v1.1.0` / `321e180979663e9e88d9d15975129bfdf39042ac` | [miku-md2docx-java-1.1.0.jar](https://github.com/igapyon/miku-md2docx-java/releases/download/v1.1.0/miku-md2docx-java-1.1.0.jar) | `9dfe021ea83af244046fe35545441157df9641db69ae4e4a9de33341a90a7f54` |
| `miku-md2xlsx` | <https://github.com/igapyon/miku-md2xlsx> | `v1.0.1` / `440a4b5c6a61188dbc0bbda2159f754d3c563449` | [miku-md2xlsx-1.0.1.mjs](https://github.com/igapyon/miku-md2xlsx/releases/download/v1.0.1/miku-md2xlsx-1.0.1.mjs) | `acadfa02ca37b6b8435ff0a58158a162ff6332b4f1428241170205d1fe1783e9` |
| `miku-md2xlsx-java` | <https://github.com/igapyon/miku-md2xlsx-java> | `v0.10.0` / `7dd2842648baf77f538bf7c4774adaa0b5d17479` | [miku-md2xlsx-java-0.10.0.jar](https://github.com/igapyon/miku-md2xlsx-java/releases/download/v0.10.0/miku-md2xlsx-java-0.10.0.jar) | `e7dc5238808a73abe6c38fdb835ed008d355e119e86f5d4345c659924c9b4cb7` |
| `miku-md2pptx` | <https://github.com/igapyon/miku-md2pptx> | `v0.8.1` / `3d133988851a94be3e2d66454b8ce364ccc19490` | [miku-md2pptx-0.8.1.mjs](https://github.com/igapyon/miku-md2pptx/releases/download/v0.8.1/miku-md2pptx-0.8.1.mjs) | `95302cc68e4fd2814dafc9135934aad7b2c639b3efcbd42ad94b469272b1c3c4` |
| `miku-md2pptx-java` | <https://github.com/igapyon/miku-md2pptx-java> | `v0.7.0` / `f42d55354a50544343d0fde61ae2c7273a48e6c7` | [miku-md2pptx-java-0.7.0.jar](https://github.com/igapyon/miku-md2pptx-java/releases/download/v0.7.0/miku-md2pptx-java-0.7.0.jar) | `1a00f9bf484a12dd9920e935dd0a41957c770bb37b29690a81fe3870ee2e1b81` |

The release asset is the source of each bundled executable. The source commit
records the upstream checkout used for compatibility. The Java implementation targets Node v0.7.4 compatibility, with documented
behavioral differences including browser-side syntax highlighting.
Read each
selected CLI's
`--help`, verify its release digest, and run the bundle/conversion smoke checks
when refreshing a pin.

The Java converter repositories declare Java 8 source/target compatibility.
Both HTML backends reference local raster images by default and support
`--image-mode embed` for embedding them in the generated HTML. Their CLI
details and implementation behavior may differ; check the selected backend's
`--help` output.

## Relevant upstream limits

- HTML: an opening H1 is followed by the table of contents when the article
  begins with one; otherwise, the table of contents precedes the article.
  Repeated structural blank lines are collapsed. Output embeds CSS, viewer
  JavaScript, and SVG. Local raster images are
  referenced by default; use `--image-mode embed` for a portable HTML file
  containing them. Remote image URLs are rejected. Existing output is
  protected unless `--force` is supplied.
- DOCX: output is editable and structural rather than pixel-perfect. Remote
  images are not downloaded; SVG, table alignment, and merged cells are not
  converted. Existing `--out` files are overwritten. Pass `--summary` to
  report missing images and other conversion diagnostics on stdout; the summary
  is human-readable rather than a stable machine-readable API.
- XLSX: output focuses on practical structure. Cell values remain strings;
  table cell values remain text. The Node.js backend supports best-effort local raster images and template-assisted generation.
  Existing `--out` files are overwritten and success writes no stdout.
- PPTX: headings level 1 and 2 start slides; text blocks, simple tables, links,
  notes, and supported local images are supported. Remote/absolute/outside
  image paths are skipped with warnings. Layout is structural, not
  pixel-perfect. Existing `--out` files are overwritten.
- Java DOCX/XLSX/PPTX converters are separate implementations. Their supported
  Markdown syntax and generated package details may differ from the matching
  Node.js versions; consult the selected Java upstream's README when those
  details matter.
- Java XLSX `0.10.0` currently treats a lone `_` as an italic delimiter even
  when it appears in plain text. A value such as `REVIEW_MARKER` is emitted as
  `REVIEWMARKER`. If literal underscores must be preserved, use the Node.js
  `miku-md2xlsx` runtime. No newer Java release was published as of
  2026-10-23 to replace this behavior.
