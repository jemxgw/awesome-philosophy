# Paper Learning Process

This repository studies papers with one reproducible loop. The first worked example is in [`frontier-ai-and-ai-logic-philosophy/papers/01-a-mathematical-framework-for-transformer-circuits/`](./frontier-ai-and-ai-logic-philosophy/papers/01-a-mathematical-framework-for-transformer-circuits/).

## Goal

For each paper, collect the primary text and any related speech, then produce:

1. A source sheet
2. Lecture notes with concrete examples and diagrams
3. A further reading that interprets the paper together with the speech
4. A LaTeX slide deck compiled to PDF

The same folder layout and file names are reused for every later paper.

## Folder layout

```text
<pipeline>/
  README.md
  templates/paper-study/
    README.md
    sources.md
    lecture-notes.md
    slides/slides.tex
    slides/Makefile
  papers/<nn>-<slug>/
    README.md
    sources.md
    lecture-notes.md
    slides/slides.tex
    slides/slides.pdf
    slides/Makefile
```

`<pipeline>` is either `language-philosophy-and-deontic-logic` or `frontier-ai-and-ai-logic-philosophy`.

## Steps

1. Copy `templates/paper-study/` to `papers/<nn>-<slug>/`.
2. Fill `sources.md` with the paper, related speech, translation or transcript, and any official figures.
3. Read the paper once for the claim, then again for the mechanism.
4. Write `lecture-notes.md`:
   - state the problem and the main claim
   - explain the mechanism with at least one concrete example
   - include diagrams of the computation, not only prose
   - list limits and what the paper does not show
5. Watch or read the related speech and its translation.
6. Add a section that re-reads the paper through the speech: where they agree, where the speech simplifies, and what the paper makes precise.
7. Turn the notes into `slides/slides.tex`. Keep one idea per slide. Reuse the same diagrams.
8. Compile the slides to PDF.
9. Update the pipeline README and the root README with a link to the new paper folder.

## Compile

Tectonic is enough:

```bash
cd <pipeline>/papers/<nn>-<slug>/slides
make
```

The Makefile runs `tectonic slides.tex` and writes `slides.pdf`.

## Quality checks

- Every factual claim about the paper can be traced to `sources.md`.
- The related speech is identified accurately. If it is thematically related rather than a walkthrough of the paper, say so.
- Examples are specific: tokens, names, or a short quoted fragment, not only abstract formulas.
- Diagrams match the notes and the slides.
- The PDF opens and contains the same section order as the notes.
- No copyrighted paper or article is pasted in full. Link to the source and quote only short fragments needed for study.

## Worked example

Paper 01 follows this process for *A Mathematical Framework for Transformer Circuits*, with Geoffrey Hinton's 2026 Vienna Godel Lecture as the related speech.
