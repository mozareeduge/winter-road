# Changelog

## Unreleased — 2026-12-24

Bilingual English/Persian edition and final English statement revision (explicit owner authorization).

- Revised the final sentence of the English statement to: <em>Winter Road</em> is a Digital Haiga Space.
- Added a quiet `English | فارسی` language switch for the nine haiku and the statement, with Persian stored alongside English in `POEMS` and a separate Persian statement element. English remains the default and is unchanged.
- Embedded a subsetted Parastoo WOFF2 font as a data URI so Persian shaping works offline with no external dependency.
- Updated `STATEMENT_FRAGMENTS` in `tests/verify_release.py` and recomputed `tests/fixtures/body.sha256`.

## 1.0.1 — 2026-07-18

Metadata and archive-alignment release.

- Added canonical and social metadata for the live work.
- Added `sitemap.xml` and `robots.txt`.
- Linked the canonical portfolio entry from the repository documentation.
- Aligned public repository and citation surfaces with the Mozare / Mohammad Zare identity distinction.
- Added a body-integrity fixture so future metadata edits cannot alter the poem or interaction unnoticed.
- No poem text, spatial profile, timing, visibility threshold, statement, or interaction behavior changed.

## 1.0.0 — 2026-07-14

Initial public release.

- Nine-haiku born-digital haiga space, self-contained in `index.html`.
- GitHub Pages deployment at https://mozareeduge.github.io/winter-road/
- Public source archive with citation, rights, and release invariant check.
