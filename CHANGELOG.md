# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.0.1] - 2027-01-01

### Fixed

- `link_check.py` expected the wrong anchor for many headings and then called good links broken
  (LK003). Checked against GitHub's own pages for the READMEs of 180 well-known projects: of 3,392
  headings, 1.0.0 had 248 wrong, this version has none. The causes:
  - text in backticks was removed from a heading instead of kept;
  - `:heart:` was removed, GitHub keeps the word;
  - accents, vowel signs (Hindi and others) and the invisible characters that emoji leave behind
    were removed;
  - headings written in HTML and headings inside a quote were not seen;
  - the alt text of an image in a heading was added, GitHub leaves it out.
- It no longer accepts anchors that do not exist on GitHub (118 in the same READMEs).
- Links to `#readme` and to ids with GitHub's `user-content-` prefix are understood.
- `snippet_check.py` reported paths that a reader makes, not the project (SN014): virtual
  environments, build output, folders cloned earlier in the document, and stand-in names such as
  `your-project`. In the READMEs of 100 well-known projects 15 of 16 such findings are gone.
- `cli_drift.py` gave many false alarms on large command-line tools. On eight of them, findings
  marked high went from 18 to 2 and medium from 212 to 75. It now reads click options that are
  shared between commands, typer commands registered in another file, nested commands, and
  programs that take a plain argument (`find user123` is not a missing command `user123`). It no
  longer reads `CHANGES` files as current docs, or expects a program to read `HTTPS_PROXY` itself.
  A flag on a page that never mentions the program is now a low finding.
- JSON properties to paste into a file, JSON5 and TOML templates with `{{ }}` are no longer called
  invalid.

### Changed

- A link to `##` is reported as a placeholder (LK008), the same as `#`.

## [1.0.0] - 2026-11-13

### Added

- Five skills: `doctruth-links`, `doctruth-cli`, `doctruth-snippets`, `doctruth-audit` and
  `doctruth-writer`.
- Two read-only agents: `docs-auditor` and `newcomer-simulator`.
- Helper scripts (standard library only, Python 3.9 or newer): `link_check.py` (relative links,
  case, images, anchors with GitHub slug rules, placeholders, orphaned docs, opt-in `--online`
  check with an SSRF guard), `cli_drift.py` (flags, commands and environment variables in docs
  versus argparse, click, typer, Go flag and cobra, commander, and environment reads) and
  `snippet_check.py` (static checks of Python, JSON, YAML, TOML, JS/TS and shell fences, imports of
  the project's own modules, stale versions, missing files in commands, stale function names).
- Findings carry their section and a `first_run` flag so the audit can rank broken install and quick
  start instructions first.
- A fictional sample project under `examples/sample-project/` with deliberately drifted docs, and
  generated reports under `examples/output/` that the test suite checks byte for byte.
- CI on Linux, Windows and macOS with Python 3.9, 3.12 and 3.13.
