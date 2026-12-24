> **Archived experiment (2026-12-23).** This repository was a sandbox
> for bibliography format experiments (BibTeX, Hayagriva, Pandoc, Hugo)
> with sample data only. The canonical bibliography of Dylan Kinnett's
> published and performed works lives in the writing repository, at
> `assets/data/biblio/bibliography.bib`, with its guide in
> `assets/data/biblio/AGENTS.md`. Nothing here needs merging into it.

biblio
================================================================================

This project is very much a **work in progress**.

goals:
  - manage bibliographic data / citations in a citation manager
  - learn to cite "unusual" sources like performance art, digital media, etc.
  - efficient workflow for publishing to the web, using citation manger data

I've experimeted toward these goals variously. My current solution seems to be:
  - manage a `.bib` file using JabRef
  - convert the .bib file to YAML (or export to [.cff](https://citation-file-format.github.io/))
  - hugo CMS can parse the data into web content

Along the way, I experimented with Jekyll, Zotero, and even Notion.

## Project Files

- [TODO.md](TODO.md) : current and open tasks
- [CHANGELOG.md](CHANGELOG.md) : major developments
