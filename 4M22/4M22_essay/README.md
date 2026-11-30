# 4M22 climate mitigation essay

This directory contains the working outline and essay for the proposal on
supermarket refrigeration. The outline and essay are separate LaTeX documents
and can be built independently.

## Files

- `outline.tex` — tutorial-ready bullet-point outline and research checklist.
- `essay.tex` — essay entry point; imports the section files in `sections/`.
- `preamble.tex` — shared single-column formatting and bibliography setup.
- `sections/` — draft prompts organized around the assessment criteria.
- `references.bib` — BibLaTeX database, grouped by the course's source
  categories: academic papers, government data, and other sources.
- `Makefile` — separate `essay` and `outline` build targets.

## Build

Install a LaTeX distribution with `latexmk`, `pdflatex`, and `biber`, then run:

```sh
make essay
make outline
make
```

The PDFs are written to `build/essay.pdf` and `build/outline.pdf`.
`make clean` removes generated LaTeX build files.

## Citations and bibliography

The bibliography contains only sources cited in that document. Add entries to
`references.bib`, then cite their keys in the relevant section. For example:

```tex
\textcite{foster2023} analyse refrigeration emissions in the UK food industry.
The government conversion factors provide the emissions factors
\parencite{desnz2025conversionfactors}.
```

The citation keys (`foster2023`, `desnz2025conversionfactors`) must match the
keys before the opening braces in `references.bib`. The bibliography sections
are grouped by each entry's `keywords` field (`academic`, `government`, or
`other`). Build with `make essay` (or `make outline`): `latexmk` runs the
required Biber and LaTeX passes. Running `pdflatex` just once will not update
the bibliography.

## Before submission

- Replace all drafting prompts and verify the essay stays within the 2,000-word
  limit. The course counts words in tables and appendices, but excludes
  reference citations.
- Check that every source is real, appropriate to its category, linked, and
  traceable to the evidence it supports. The course asks for peer-reviewed
  high-quality academic papers, government data, and other sources to be
  separated in the bibliography.
- Verify journal quartiles before treating a paper as a qualifying academic
  source. Use peer-reviewed papers for primary evidence and analyse government
  data yourself.
- Rebuild both documents after editing; citations require the Biber pass run
  by `latexmk`.

The poster's headline estimate is a starting hypothesis, not a validated essay
result. In particular, reconcile the different electricity-emissions baselines
shown on the poster and rebuild the abatement calculation from a clearly
defined baseline without double counting.
