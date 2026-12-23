# OpenQuote Format (OQF)

**An open, machine-readable format for configurable product price lists** — windows, doors, roller shutters, pergolas, blinds, gates and any product whose price depends on dimensions and options.

One JSON package describes the products, their options and the rules between them, the price grids and formulas, eco-contributions, performances and certifications, translations and country rules. Any software can read it, compute the same price to the cent, and prove it with test cases. The package can also carry its own printed price list.

**Website: [openquoteformat.org](https://openquoteformat.org/)** · [en français](https://openquoteformat.org/fr/)

> Status: the current version is **0.4**, a working draft, with optional modules for printing, supplier order forms and the documents of a dealer. The format may still change before 1.0.

## Repositories

| Repository | What it is | Licence |
|---|---|---|
| [spec](https://github.com/openquoteformat/spec) | The specification, JSON schemas, examples, product profiles and conformance suite | CC BY 4.0 (text), CC0 (schemas, examples, tests) |
| [tools](https://github.com/openquoteformat/tools) | Reference reader, validator and `oqf` command line, printing, supplier order forms, viewers | AGPL-3.0 or commercial |
| [agent-kit](https://github.com/openquoteformat/agent-kit) | Kit for AI agents that convert existing price lists into OQF | AGPL-3.0 or commercial |
| [render-3d](https://github.com/openquoteformat/render-3d) | Procedural 3D preview and embeddable viewer plugin driven by a configured item | AGPL-3.0 or commercial |

## Where to start

- See it at work: [examples and 3D viewer](https://openquoteformat.org/viewer/), [printed price lists](https://openquoteformat.org/print/gallery/)
- Read the specification: [openquoteformat.org/specification](https://openquoteformat.org/specification/)
- Read the overview: [spec/guides/overview.md](https://github.com/openquoteformat/spec/blob/main/guides/overview.md)
- Give the format to an AI: [spec/guides/ai-brief.md](https://github.com/openquoteformat/spec/blob/main/guides/ai-brief.md)
- Validate a price list: `oqf validate <package>` ([tools](https://github.com/openquoteformat/tools))

## Implementing the format

Anyone may implement OpenQuote Format — readers, writers, converters, open or closed source — free of charge (see [spec/PATENTS.md](https://github.com/openquoteformat/spec/blob/main/PATENTS.md)). The name "OpenQuote Format" and the "OQF" conformance label describe compatibility, not endorsement.

Contact: openquoteformat@gmail.com
