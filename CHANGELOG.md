# Changelog

All notable changes to this project will be documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and Semantic Versioning.

## [Unreleased]

## [1.1.1] - 2026-12-02

### Fixed

- The container image is rebuilt on the current Debian base, so LibreOffice is one consistent
  set at 26.8.3.1. The `1.0.0` and `1.1.0` images carry LibreOffice 25.2.3, and an image built
  on top of them with `apt-get upgrade` could end up with the UNO libraries at 26.8 and the
  Writer packages at 25.2. `soffice` then aborted on start and every conversion failed.

### Changed

- The "no capable conversion engine is available" error now lists why each engine was
  rejected, for example `libreoffice: LibreOffice version probe exited with code 134`, so a
  broken LibreOffice no longer looks like a missing one. The `code` and the other fields are
  unchanged.
- The container build now runs `soffice --headless --version`, so an image whose LibreOffice
  cannot start fails to build instead of failing on the first conversion.

## [1.1.0] - 2026-11-25

### Added

- Legacy `.doc` input. LibreOffice upgrades it to a temporary DOCX, which then follows the DOCX
  route, so PDF, DOCX, ODT, Markdown, and the other artifacts are available. The HTTP API still
  accepts DOCX only.
- The documentation site is also available in Australian English (`/en-AU/`), matching
  gordonkit.com. It is the English text with a few Australian spellings, derived when the site
  is built, so there is no second copy of the content to keep in step.

### Changed

- The Japanese documentation pages now link to the Japanese edition of gordonkit.com.

## [1.0.0] - 2026-11-12

The first stable release. The library, CLI, HTTP API and container image are the same as in
`1.0.0rc2`; the sections for `1.0.0rc1` and `1.0.0rc2` below list everything that changed
since `0.12.0`.

### Changed

- `COMPATIBILITY.md` is in effect: from this release on, a change that breaks a public
  contract increments the major version.
- The package classifier and the README badges move from Beta to Production/Stable.
- The container tags `1.0` and `latest` now point at this release.

### Security

- `SECURITY.md` lists the latest `1.x` minor release as the supported version. `0.x` releases
  and the release candidates no longer receive security fixes.

## [1.0.0rc2] - 2026-11-07

### Added

- HTML to DOCX through Pandoc: `<meta name="gordon-header" content="...">` and
  `<meta name="gordon-footer" content="...">` add a page header and footer. In either, `{page}`
  and `{pages}` become live PAGE and NUMPAGES fields, for example `Page {page} of {pages}`.
- HTML to DOCX through Pandoc: `<div class="toc" data-depth="3" data-title="Contents"></div>`
  inserts a table-of-contents field. Word fills it when the file is opened or exported;
  LibreOffice shows placeholder text until the field is updated.

### Fixed

- HTML to DOCX through Pandoc: `<meta name="author">` and date meta tags no longer print an
  Author or Date paragraph at the top of the document; they remain document properties.
- HTML to DOCX through Pandoc: the document `<title>` is no longer echoed as a Title
  paragraph above a body that already starts with its own Heading 1.
- HTML to DOCX through Pandoc: `break-before: page` (and `break-before: always` or
  `page-break-before: always`) on a heading or `div` now produces a real Word page break.
- HTML to DOCX through Pandoc: code and inline code use a monospace font (they were forced
  to the body font), and code blocks get a light background.
- HTML to DOCX through Pandoc: tables get grid borders, cell padding, and a bold shaded
  header row instead of rendering borderless.

## [1.0.0rc1] - 2026-10-30

The first release candidate for `1.0.0`. It ships the public contracts that
`COMPATIBILITY.md` defines; a later candidate changes them only to fix a problem found while
testing this one.

### Added

- Release candidate tags such as `v1.0.0rc1` trigger the release workflow. A candidate is
  published to PyPI as a pre-release, which `pip` installs only with `--pre` or an exact
  version, and as a GitHub pre-release. Its container image receives only the exact tag
  `1.0.0rc1`; `X.Y` and `latest` keep pointing at the last final release.

### Changed

- The package classifier and the README badges move from Pre-Alpha to Beta.
- The container tags are generated with `type=pep440` in place of `type=semver`, which cannot
  read a PEP 440 pre-release. Final releases receive the same `X.Y.Z`, `X.Y`, and `latest`
  tags as before.
- `COMPATIBILITY.md` is no longer a draft. It takes effect with `1.0.0`, and the release
  candidates already follow it.

### Removed

- The unprefixed `/conversions`, `/engines`, and `/version` routes, deprecated in `0.12.0`.
  They now answer `404`. Use `POST /v1/conversions`, `GET /v1/engines`, and
  `GET /v1/version`. The `/live` and `/ready` probes are unchanged.

### Security

- `SECURITY.md` states that release candidates receive no security fixes of their own; a fix
  ships in the next candidate or in `1.0.0`.
- `SECURITY.md` sets response targets for vulnerability reports: acknowledgement within 7
  days, an initial assessment within 14 days, and a fix with a published advisory within 90
  days. They are targets, not guarantees.
- After a new major version is released, the latest minor version of the previous major
  version receives security fixes for six more months.

## [0.12.0] - 2026-10-29

### Added

- Release tags also push the container image to GitHub Container Registry as
  `ghcr.io/gordonkit/gordon-doc-converter`, with the same tags as Docker Hub. The release
  rehearsal signs in to it as well, without pushing.
- A draft `COMPATIBILITY.md` defining which library, CLI, schema, API, and container surfaces
  become public contracts at `1.0.0`, and the deprecation process for changing them, with
  Traditional Chinese, Simplified Chinese, and Japanese translations.
- The container image installs the `images` extra, so page images are available inside it
  for every source format, rendered through an intermediate PDF where the source is not one.
  CI renders a page image in the built image to keep it that way.
- The container image is published for `linux/arm64` as well as `linux/amd64`, as one
  multi-platform image under the same tags. The release builds the arm64 half under QEMU,
  and the release rehearsal builds both platforms.

### Changed

- CI runs the quality job on Linux, Windows, and macOS against Python 3.12, 3.13, and 3.14,
  and the package classifiers list 3.13 and 3.14. It previously tested Python 3.12 on Linux
  and Windows alone. The byte-exact CJK fixture check is skipped on interpreters that bundle
  zlib-ng, as the Windows and macOS builds of 3.14 do, since it compresses to different bytes
  than the reference zlib the committed fixtures came from.
- The HTTP API serves its routes under `/v1/`: `POST /v1/conversions`, `GET /v1/engines`, and
  `GET /v1/version`. A later breaking change can then ship under a new prefix alongside the
  old one. The `/live` and `/ready` probes stay unversioned, so container health checks are
  unaffected. The smoke client, the READMEs, and the documentation site use the new paths.
- The package description and the CLI help describe document conversion in general, no longer
  DOCX-to-PDF alone. Container and documentation examples use `X.Y.Z` in place of the stale
  `0.6.0` version.
- `tool.uv.required-version` accepts uv 0.13 as well as 0.12, and CI uses uv 0.13. Dependabot
  runs uv 0.13 and could not update `uv.lock` while 0.13 was rejected.

- The `dev` dependency group adds `httpx2`, which Starlette 1.4's test client prefers over
  `httpx`. The API tests no longer raise a `StarletteDeprecationWarning`. Runtime installs are
  unaffected: the `gotenberg` extra still uses `httpx`.

### Deprecated

- The unprefixed `/conversions`, `/engines`, and `/version` routes. They still answer as
  before and are marked `deprecated` in the OpenAPI contract, and will be removed in `1.0.0`.
  Move clients to the `/v1/` paths.

### Security

- `SECURITY.md` states which versions receive security fixes before and after `1.0.0`, and
  that vulnerabilities in the engines the project drives belong upstream.
- The `images` extra requires Pillow 13 (`pillow>=13,<14`), which fixes the advisories open
  against Pillow 12.3. Upgrade `pypdf` to 6.21.4 and `certifi` to 2026.10.23 in `uv.lock`.
- Upgrade the documentation site's `vite` to 8.3.5, which fixes three development-server
  advisories, and rebuild the committed `docs/`.

## [0.11.0] - 2026-10-20

### Added

- `--font` on `gordon-doc convert` and `ConversionOptions.font_family` to set the default
  font of Markdown and HTML to DOCX output. The font applies to Latin, East Asian, and
  complex-script text, and the theme font attributes that Word would otherwise prefer are removed.

### Fixed

- A Markdown source with no `title` in its front matter no longer produces a DOCX that opens
  with a placeholder "Document" title paragraph. PDF and HTML output now take their title from
  the first level-one heading, and fall back to "Document" only when there is none.

### Security

- Upgrade `pypdf` to 6.21.1, which fixes eight advisories.
- Upgrade `source-map-js` to 1.2.2 and move the documentation site to Tailwind CSS 4, which
  removes the vulnerable `braces`, `micromatch`, `fast-glob`, `chokidar`, and
  `postcss-selector-parser` dependencies from the build toolchain.

## [0.10.0] - 2026-09-11

### Added

- Single-step PDF-to-DOCX and PDF-to-ODT conversion. A PDF carries no editable document
  model, so LibreOffice cannot convert the file itself; the route instead runs the same
  semantic extraction the other PDF artifacts use, writes the print-ready A4 intermediate
  Markdown already renders through, and hands that to Pandoc for DOCX or LibreOffice for
  ODT within one `convert` call. Page orientation follows `--orientation`, and office and
  semantic artifacts can be requested together as they can for any other source.
- A `LAYOUT_NOT_PRESERVED` warning on every artifact rebuilt from extracted content, so a
  caller expecting a layout-faithful conversion learns that headings, paragraphs, and lists
  survived while pagination, columns, fonts, tables, and inline styles did not.
- Ordered-list facts in the normalized content model. Blocks carry `ordered` and `list_start`,
  which DOCX, ODT, HTML, and Markdown sources fill from the list type each already resolved
  while numbering its items. A source claims a list is ordered only for a marker a writer can
  regenerate from a counter alone — a single-level decimal counter, optionally suffixed with
  `.` or `)`. Compound markers such as `%1.%2.`, prefixed ones such as `第%1章` and `(1)`, and
  lettered, roman, or ideographic formats leave the fields unset and keep their literal text,
  as does inferred PDF structure.

### Changed

- The CLI reports conversion warnings in text mode, one line per warning code with a count
  for a code raised more than once. They previously reached `--json` alone, which hid the
  engine substitutions and fidelity limits a plain `convert` run still carries.
- The README and documentation format matrix is split into two tables, one for a local
  install with every engine present and one for the container image, which carries
  LibreOffice alone. One combined table could not state both what a route prefers and what
  a LibreOffice-only deployment actually does with it.
- The structured JSON and YAML schema is now version `1.5`, adding the optional `ordered` and
  `list_start` block fields. Both are written only when a source stated them, so any document
  that carried no such fact serializes exactly as it did under `1.4`. The rendered marker
  stays in `text`: this payload generates no counter of its own, and its
  `source_anchor.content_sha256` fingerprints the text the source actually held.

### Fixed

- A numbered list no longer fuses into the bullet list before it. The HTML writer wrapped
  every contiguous run of list items in one `<ul>`, so a bullet list followed by a numbered
  list became a single list whose numbers survived only as literal text. Numbered runs now
  render as `<ol>`, carrying `start` when they begin anywhere but 1, and their items drop the
  counter the source rendered into text rather than printing it beside the generated one.
- A bullet item whose text merely begins with a counter is no longer rewritten as an ordered
  item. The Markdown writer decided a list's type by matching a counter against the item's
  text, so a bullet reading `3. 看似編號` was written back as `3. 看似編號` and changed the
  list. The type now comes from the list itself, and only an item whose source stated no type
  falls back to reading the text, which is what inferred PDF structure relies on.

## [0.9.0] - 2026-09-03

### Added

- Character formatting in the normalized content model. Inline spans now carry an orthogonal
  `styles` set (`strong`, `emphasis`, `code`), so bold, italic, and monospace runs survive
  extraction instead of being flattened to plain text. Styles combine with the existing span
  kinds, letting a link or a tracked revision stay itself while also carrying emphasis.
- Code blocks, block quotes, and thematic breaks in the normalized content model, as the
  `code-block` and `thematic-break` block kinds plus `quote_level` and `language` block
  fields. DOCX reads them from the `Quote` and `HTML Preformatted` paragraph styles, ODT from
  `Quotations` and `Preformatted Text`, and HTML from `<blockquote>`, `<pre>`, and `<hr>`.
- Markdown and HTML writers render the new facts: `**strong**`, `*emphasis*`, backtick code
  spans whose fence clears any backticks they contain, fenced code blocks with their info
  string, `>` quote prefixes, and `---` rules; HTML emits `<strong>`, `<em>`, `<code>`,
  `<pre><code class="language-...">`, nested `<blockquote>`, and `<hr>`.
- Markdown-to-HTML, Markdown-to-YAML, and Markdown-to-JSON conversion through the same
  semantic extraction used for DOCX, ODT, PDF, and HTML sources, with no external engine
  required. CommonMark is parsed with the GFM table and strikethrough extensions: headings,
  paragraphs, nested and ordered lists, tables, links, emphasis, code spans, fenced and
  indented code blocks, block quotes, and thematic breaks are normalized into the existing
  schema. A leading YAML front-matter block becomes document metadata, inline `data:` images
  become shared assets, images referenced by path or URL stay linked, and raw HTML blocks are
  omitted apart from the `<ins>`, `<del>`, and `<br>` tags the writers emit. Blocks carry a
  `markdown-line` source anchor.
- Markdown source validation covering extension, declared MIME type, and file size.
- Markdown-to-ODT and Markdown-to-page-image conversion, plus the same two artifacts from
  HTML sources. ODT is produced by LibreOffice from the print-ready HTML intermediate, which
  carries the A4 page setup and CJK fonts into the ODF page layout; page images rasterize the
  rendered PDF through the existing raster route and reuse a PDF artifact when one was
  requested in the same run, instead of rendering it twice.
- `gordon-doc template notes.md` writes a Markdown starter whose YAML front matter carries
  document metadata. The command now picks the starter from the output extension, so
  `.html`/`.htm` still writes the A4 print-ready document; `--orientation` applies to HTML
  templates only, since Markdown holds no page setup of its own, and the JSON payload reports
  the `format` written.
- GFM task-list checkboxes in Markdown sources. `- [ ]` and `- [x]` items now carry the
  □ and ☑ symbols instead of literal brackets, so every output renders what the author
  wrote.
- Markup PDF and DOCX fall back to LibreOffice when wkhtmltopdf or Pandoc is unavailable,
  reporting an `ENGINE_FALLBACK` warning that names the substituted engine. The container
  image carries LibreOffice alone, so Markdown and HTML sources could previously produce
  neither artifact inside it; wkhtmltopdf cannot be added, having been dropped from Debian
  after upstream archived it. LibreOffice reads the same print-ready intermediate and keeps
  the A4 page setup, table grid, and CJK fonts, but renders headings in a different face and
  leaves table headers unshaded, so an installation carrying wkhtmltopdf or Pandoc still
  renders through them.

### Changed

- Rendered Markdown output now goes through the normalized content model. Markdown is
  extracted, serialized to a print-ready A4 HTML intermediate carrying the same CSS as
  `gordon-doc template`, and only then handed to Pandoc. PDF and DOCX from Markdown therefore
  get the CJK font stack, `@page` A4 margins, and one consistent look shared with HTML
  sources, and raw HTML in the source never reaches the PDF engine.
- `write_blank_html_template` became `write_blank_template`, which returns the `SourceFormat`
  it wrote. The compatibility tables in all four README locales and on the documentation site
  now show ODT and page images for HTML and Markdown sources.
- The LibreOffice file adapter accepts HTML sources, loading them with the
  `HTML (StarWriter)` import filter and saving through an explicit output filter, so an HTML
  source becomes a Writer text document rather than a Writer/Web document without page setup.
- Pandoc reads Markdown as `gfm` rather than Pandoc's own dialect, and receives a
  `--resource-path` pointing at the source directory, so images referenced by relative path
  resolve against the document instead of the working directory.
- Markup PDF output is rendered by wkhtmltopdf directly instead of through Pandoc. Pandoc's
  HTML reader keeps only the body and the document metadata, so it replaced the print
  stylesheet with its own defaults and added a second title block: rendered pages came out
  36em wide on a tinted background with the title printed twice. The engine now reads the
  document as written, with A4, the requested orientation, and the stylesheet's 20mm margins
  passed as arguments, since wkhtmltopdf ignores `@page`. The earlier `--variable geometry:`
  settings only ever applied to LaTeX templates and were silently ignored.
- The DOCX intermediate leaves the visible title block out, because Pandoc's DOCX writer
  renders its own from the head metadata. Title and author appeared twice before.
- DOCX output from markup sources is rendered against a generated `--reference-doc` whose
  default and named styles use CJK-capable fonts at the same 10.5pt body size as the HTML
  print stylesheet, instead of leaving Pandoc's default fonts in place.
- The structured JSON and YAML schema is now version `1.4`. Inline payloads gain an optional
  `styles` array, and block payloads gain optional `quote_level` and `language` fields. Every
  1.3 field keeps its meaning, so existing readers continue to work.
- `markdown-it-py` is now a direct dependency, used only by the Markdown content reader. It
  was already installed transitively, so no new package enters the environment.

### Fixed

- Markup and semantic artifacts are published across a filesystem boundary. They were moved
  onto the output path with `Path.rename`, which raises `EXDEV` when the temporary staging
  directory and the destination are different devices — routinely the case for a mounted
  output directory in a container, where every markup and semantic conversion failed at the
  final move regardless of engine.
- Tables rendered by LibreOffice carry their grid. Its HTML importer ignores the border
  declarations on `th` and `td`, so imported tables arrived with no borders at all; the print
  intermediate now also carries the presentational `border` attribute, which is the only
  instruction it honours. wkhtmltopdf continues to use the stylesheet, which outranks the
  attribute in the cascade.
- Thematic breaks appear in wkhtmltopdf output. Its WebKit discards a sub-pixel top border,
  so every `---` in a Markdown or HTML source rendered as nothing; the rule is drawn as a
  filled block instead.

## [0.8.0] - 2026-08-28

### Added

- Native ODT semantic extraction, so ODT sources convert to Markdown, HTML, YAML, JSON, and
  page images in addition to DOCX and PDF. Content is read directly from the ODF package
  without modifying the source: headings with `text:outline-style` chapter numbering, nested
  lists with `text:list-style` markers and `text:display-levels`, tables with repeated and
  covered cells, links, embedded images, `office:annotation` comments, `text:tracked-changes`
  revisions, drawing text boxes, sections, and `meta.xml` document properties. Markdown, HTML,
  YAML, and JSON need no external engine; ODT page images render through LibreOffice first.
- Requests mixing office-file artifacts with semantic or page-image artifacts, such as
  `--to docx --to markdown` from an ODT source, now produce every artifact under one shared
  output stem with independent per-artifact status.
- HTML-to-Markdown, HTML-to-YAML, and HTML-to-JSON conversion through the same semantic
  extraction used for DOCX and PDF sources, with no external engine required. Headings,
  paragraphs, nested and ordered lists, tables, links, `<ins>`/`<del>` revisions, and
  `<title>`/`<meta>` metadata are normalized into the existing schema; inline `data:` images
  become shared assets, and omitted or lossy content is reported as warnings.
- HTML source validation covering extension, declared MIME type, file size, encoding
  detection, and a bound on element nesting depth.
- `--json-lines` (`ConversionOptions.json_lines`) writes the JSON artifact for DOCX, PDF, and
  HTML sources as newline-delimited JSON to `<stem>.jsonl`. Records carry the same versioned
  schema as the nested document: one `document` record, every block in source order with its
  enclosing `section_path`, then `asset`, `annotation`, and `warning` records.
- Google Analytics (gtag.js) on the documentation site, injected into both Vite entry
  points so it covers every generated locale page and the Swagger API reference.
- Simplified Chinese documentation site locale under `/zh-CN/<topic>/`, using mainland
  Chinese terminology, with localized metadata, hreflang and Open Graph alternates,
  sitemap entries, and a language dropdown entry.
- Simplified Chinese `README.zh-CN.md` and `docker/README.zh-CN.md` translations, linked
  from the existing English, Traditional Chinese, and Japanese READMEs.
- Japanese documentation site locale under `/ja/<topic>/`, with localized metadata, hreflang
  and Open Graph alternates, and sitemap entries.
- Japanese `README.ja.md` and `docker/README.ja.md` translations, linked from the existing
  English and Traditional Chinese READMEs.

### Changed

- Markdown and HTML writers now keep image targets referenced by URL instead of dropping
  them to alt text.
- Replaced the documentation navigation bar's two-way language toggle with a language
  dropdown covering English, Traditional Chinese, and Japanese.
- Pinned generated `docs/**/*.html` to LF in `.gitattributes`, so a Windows checkout
  cannot rewrite the inline analytics block to CRLF and invalidate its byte-exact
  Content-Security-Policy hash.

### Fixed

- HTML sources written with CRLF or lone CR line endings now normalize to LF while decoding,
  as HTML parser preprocessing requires. Preformatted text previously kept its carriage
  returns, so the same document extracted differently depending on the platform that wrote it
  and a stray CR reached the Markdown, HTML, YAML, and JSON artifacts.

### Security

- Widened the documentation site's Content-Security-Policy to admit Google Analytics:
  `googletagmanager.com` in `script-src` with a `sha256` hash for the inline config block
  instead of `unsafe-inline`, plus the analytics endpoints in `connect-src` and `img-src`.

## [0.7.0] - 2026-08-25

### Added

- Microsoft Word COM support for high-fidelity DOCX-to-HTML conversion.
- PDF layout analysis that infers headings and ordered or unordered lists for semantic
  artifacts.
- Expanded bilingual documentation, search metadata, sitemap, and mobile navigation.

### Fixed

- Preserve DOCX numbered paragraphs as list items during semantic extraction.
- Render source-numbered items as ordered lists in Markdown output.

## [0.6.0] - 2026-08-19

### Added

- Versioned hierarchical YAML and JSON semantic artifacts with shared deterministic content,
  source-order IDs, document metadata controls, and explicit page provenance.
- Cross-format reverse locators with source/content fingerprints, OOXML element and table-cell
  paths for DOCX, and one-based page anchors for PDF.
- TTY-aware conversion progress for single and batch CLI commands, isolated on stderr with
  explicit `--progress` and `--no-progress` overrides.

## [0.5.1] - 2026-08-18

### Fixed

- Use absolute GitHub and documentation URLs in the package README so links work on PyPI.

## [0.5.0] - 2026-08-18

### Added

- DOCX semantic extraction for content controls, custom heading styles, Word numbering,
  Traditional Chinese numbering formats, text boxes, and nested list depth.
- Markdown and HTML nested-list serialization with continuation paragraphs.

### Changed

- Markdown output now normalizes Word list levels and generated tables for markdownlint.
- Runtime container builds apply available Debian security updates before installing
  profile packages.

### Fixed

- Restore content omitted from DOCX content controls and avoid duplicate compatibility
  representations from text boxes.
- Preserve numbering in table cells and restart child numbering across related Word
  numbering instances.

## [0.4.0] - 2026-08-14

### Added

- Initial package, tooling, governance, and bilingual documentation baseline.
- Engine-neutral conversion contracts, engine policy, protocol, and fake engine.
- PDF existence, parseability, encryption, and page-count validation.
- Isolated LibreOffice probing and DOCX-to-PDF conversion with bounded subprocess execution,
  stable error mapping, output validation, and cleanup.
- Generated CJK LibreOffice integration coverage and a dedicated Linux workflow.
- Isolated Microsoft Word COM activation and conversion with explicit revision/comment
  display modes, bounded worker execution, stable errors, and deterministic COM cleanup.
- Mock COM lifecycle coverage plus a controlled Windows Word integration workflow.
- Shared cross-platform process runner for bounded engine subprocess execution.
- Public single and batch conversion service with policy-driven engine probing, strict-mode
  enforcement, automatic fallback diagnostics, staged validation, and safe overwrite.
- End-to-end public API coverage producing the same result contract through Word and
  LibreOffice.
